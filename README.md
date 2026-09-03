# Jeysel Pacheco Bastos

**Analytics Engineer** · Santa Catarina, Brasil

10+ anos em engenharia de requisitos e modelagem de dados transacionais, aplicados hoje em pipelines ELT, modelagem dimensional com dbt e dashboards reais em produção.

Da descoberta de requisitos à entrega de dashboards confiáveis — a mesma disciplina que apliquei por anos em requisitos de sistemas críticos, hoje construindo pipelines e modelos de dados.

---

## Stack

**Analytics Engineering** — dbt · SQL Avançado · Modelagem Dimensional (Star Schema, SCD 1/2/3) · Data Quality

**Pipelines & Ingestão** — Airbyte · Airflow · ELT Moderno · Lakehouse · Docker

**Cloud & Infraestrutura** — AWS (S3 · CloudFront · Secrets Manager · IAM) · GCP (BigQuery) · Databricks · Terraform · VPS própria (k3s, Docker, deploy, CI/CD, segurança)

**Metodologia** — Spec-Driven Development (SDD) em todos os projetos

**Visualização** — FastAPI + Jinja2 + ECharts (dashboards próprios) · Looker Studio

**Desenvolvimento Web & Infraestrutura** — Django · FastAPI · PostgreSQL · CI/CD · infraestrutura própria versionada

---

## Projetos em destaque

### [Compras Públicas SC](https://github.com/jeysel/compras-publicas-sc)
Pipeline completo sobre 10 anos de contratos públicos do Estado de SC — ingestão, modelagem Star Schema com dbt, PostgreSQL e dashboard próprio (FastAPI + ECharts).

79.637 contratos (2016–2026) · 11.403 fornecedores · 187 órgãos

`dbt` `PostgreSQL` `FastAPI` `Star Schema`

[ver dashboard →](https://contratos-sc.jeysel.dev)

### [Weather Analytics](https://github.com/jeysel-dev/weather-analytics)
Pipeline de dados meteorológicos da API Open-Meteo, com dashboard próprio (FastAPI + ECharts). Série diária desde janeiro/2021 para os 295 municípios de SC — mais de 580 mil registros diários e 6,5 milhões de registros horários.

`dbt` `BigQuery` `FastAPI` `Docker`

[ver dashboard →](https://weather.jeysel.dev/)

### [Aluguel Pinheira](https://aluguelpinheira.com.br)
Portal de aluguel de temporada em produção (Praia da Pinheira/SC) com pipeline próprio de dados climáticos — scraper coletando balneabilidade oficial (IMA/SC) e previsão meteorológica (CIRAM/EPAGRI), com série histórica desde 2000. Gera automaticamente boletins semanais, retrospectivas sazonais com estatísticas agregadas por praia (% de balneabilidade, médias de temperatura) e uma página analítica de sazonalidade com décadas de dados. Narrativa de cada relatório via Claude API a partir dos dados computados, com checagem automatizada antes de publicar.

`Django` `PostgreSQL` `AWS` `Claude API` `Web Scraping`

[aluguelpinheira.com.br →](https://aluguelpinheira.com.br)

### [Desafio Indicium](https://github.com/jeysel/desafio_indicium) · *projeto de certificação*
Projeto final da certificação Analytics Engineer pela Indicium.ai — pipeline ELT completo, modelagem Star Schema com dbt Cloud e Databricks, camadas staging → intermediate → marts, testes de qualidade e documentação técnica. Empresa fictícia (Adventure Works).

`dbt Cloud` `Databricks` `Star Schema` `Data Quality`

---

## Outros projetos

- **[Data Warehouse Dimensional](https://github.com/jeysel/data-warehouse)** — Star Schema, SCD Tipo 2/3, ETL automatizado via Stored Procedures, PostgreSQL + Docker.
- **SSO** — autenticação centralizada própria para o ecossistema de projetos (FastAPI, JWT, TOTP/MFA, Nginx `auth_request`), evitando login duplicado por app.

---

## Formação & certificações

- Certificação Analytics Engineer — Indicium AI (2026)
- Certified Scrum Product Owner® (CSPO®) — Scrum Alliance (fev/2026)
- Certified Professional for Requirements Engineering (CPRE-FL) — IREB
- Pós-Graduação em Engenharia de Dados (424h) — Faculdade Facint / Data Science Academy
- Pós-Graduação em Gerenciamento de Projetos — Senac SC / PMI

---

## Domínio de negócio

Experiência em sistemas de alta complexidade nos setores:
- Previdência privada (BrasilPrev / Pisys)
- Compras e licitações públicas (Lei 8.666/93, 10.520/2002)
- Gestão fiscal e orçamento público (SIGEF/SC · PPA · LDO · LOA)
- Integração com Tribunais de Contas (TCE-SC)
- Cartões de crédito e meios de pagamento (Visa / Caixa Econômica Federal)

---

## Contato

Portfólio: [jeysel.dev](https://jeysel.dev)
LinkedIn: [linkedin.com/in/jeyselpachecobastos](https://www.linkedin.com/in/jeyselpachecobastos/)
E-mail: jeysel@gmail.com