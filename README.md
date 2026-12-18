# 🏆 Desafio Técnico - Observabilidade B3

Ambiente containerizado para executar a API de autorização de streaming, realizar a coleta de métricas com **Prometheus**, visualizar indicadores no **Grafana** (**Dashboard RED Principal**) e executar testes de carga com **k6**.

## Arquitetura do Laboratório

* **API (`stream-auth-service`):** serviço em Python que expõe o endpoint de autorização de streaming e o endpoint `/metrics` no formato Prometheus.
* **Prometheus:** coleta (*scrape*) periodicamente as métricas expostas pela API na porta `9090`.
* **Grafana:** consome os dados do Prometheus via *datasource* provisionado automaticamente (`UID: PBFA97CFB590B2093`) e exibe o **Dashboard RED Principal** (*Rate*, *Errors* e *Duration*).
* **k6 (`k6-load-test`):** simula tráfego contínuo na API para alimentar os gráficos de taxa de requisições, erros e latência.

## Pré-requisitos

* **Docker** e **Docker Compose** instalados e em execução.
* **Git** para clonagem e controle de versão.
* Portas locais disponíveis: `5000` (API), `9090` (Prometheus) e `3000` (Grafana).

## Como executar

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd Desafio-Observabilidade-B3
   ```

2. Suba os serviços com build e limpeza de containers órfãos:
   ```bash
   docker compose up -d --build --remove-orphans
   ```

3. Confirme se todos os serviços estão em execução:
   ```bash
   docker compose ps
   ```

4. Execute o teste de carga com o k6 para gerar tráfego e popular as métricas:
   ```bash
   docker compose run --rm k6-load-test
   ```

## Como acessar os serviços e o dashboard

* **API de autorização (teste rápido):**
  `http://localhost:5000/stream/authorize?user_id=usr_99823&movie_id=mov_dune_part2`
* **Métricas brutas da API:**
  `http://localhost:5000/metrics`
* **Prometheus:**
  `http://localhost:9090` (confira em **Status -> Target health** se o alvo da API está `UP`).
* **Grafana (Dashboard RED Principal):**
  1. Acesse `http://localhost:3000` (ou a porta externa configurada no Compose, caso tenha alterado a `3000`).
  2. Faça login com as credenciais padrão (`admin` / `admin`, se solicitadas).
  3. No menu lateral, vá em **Dashboards** e abra o **Dashboard RED Principal**.

## Como encerrar o ambiente

Para parar e remover os containers criados:

```bash
docker compose down
```

## Solução de problemas comuns

* **Porta `3000` ocupada no host:** caso outro serviço local já utilize a porta `3000`, altere o mapeamento de portas do serviço `grafana` no arquivo Compose (por exemplo, `"3001:3000"`) e suba novamente com `docker compose up -d`.
* **Erro de datasource não encontrado no painel:** confirme se o *datasource* do Prometheus no Grafana está ativo e com o mesmo UID (`PBFA97CFB590B2093`) referenciado no `Dashboard_RED_Principal.json` e em `grafana/provisioning/datasources/prometheus.yml`.
* **Gráficos sem dados ao abrir o dashboard:** execute novamente `docker compose run --rm k6-load-test` para gerar requisições e aguarde alguns segundos para a próxima coleta do Prometheus.