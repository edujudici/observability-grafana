# Logs com Grafana Cloud

Este Compose é independente da aplicação. Ele executa somente o Grafana Alloy, coleta os logs stdout/stderr dos contêineres Docker do host e os envia ao Loki no Grafana Cloud. Não é necessário alterar o Compose nem instrumentar a API: ela já escreve logs JSON pelo `log/slog` em stdout.

## Configuração

No Grafana Cloud, obtenha a URL de escrita do Loki, o Instance ID e uma API key com permissão de escrita de logs. Copie o arquivo de exemplo e preencha os valores:

```bash
cd observability
cp .env.example .env
```

`GRAFANA_CLOUD_LOKI_URL` deve ser a URL completa de push fornecida para Loki, terminando em `/loki/api/v1/push`. `GRAFANA_CLOUD_INSTANCE_ID` é o usuário/Instance ID e `GRAFANA_CLOUD_API_KEY` é a senha/token.

Suba o coletor:

```bash
docker compose up -d
docker compose logs -f alloy
```

No Grafana Cloud, abra **Explore → Loki**. Exemplo de consulta:

```logql
{service_name=~".*seller.*"}
```

O Alloy descobre os contêineres ativos do host. Os labels `service_name`, `compose_project` e `compose_service` permitem filtrar por contêiner, projeto e serviço. O pipeline extrai o campo `level` das linhas JSON da aplicação.

## Reutilizar em outros repositórios

Copie esta pasta `observability` para outro projeto e configure as mesmas três variáveis. O coletor lê logs do daemon Docker inteiro, então acompanha os contêineres de outros projetos desse host. Se desejar limitar a coleta, adicione regras de filtro em `alloy/config.alloy`.

## Persistência e segurança

O volume `alloy_data` guarda posições de leitura para o coletor retomar após reinicializações. Os logs ficam no Grafana Cloud, sujeitos à retenção configurada na sua stack Cloud.

O Alloy acessa `/var/run/docker.sock` para descobrir contêineres e ler seus logs. Embora o socket esteja montado como somente leitura, a API do Docker concede capacidades amplas sobre o daemon; use em um host confiável. A porta de interface do Alloy não é publicada.

Esta configuração encaminha logs Docker. Definir variáveis `OTEL_*` na API, por si só, não instrumenta o binário Go. Para exportar traces e métricas via OTLP, a aplicação precisa usar SDK ou auto-instrumentação OpenTelemetry, e o Alloy precisa receber esse tráfego por uma rede compartilhada. O endpoint OTLP do Grafana Cloud é diferente da URL de push do Loki usada aqui.
