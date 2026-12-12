# Jeysel Pacheco Bastos

**Analista de Requisitos Sênior & Dados · Especificação Verificável para IA** · Santa Catarina, Brasil

Mais de 20 anos de carreira contínua em engenharia de requisitos, software e dados, com atuação em sistemas críticos, integrações e modelagem de dados. Transformo regras de negócio complexas e ambiguidade operacional em especificações verificáveis, modelos de dados confiáveis e fluxos com agentes de IA operando sob limites controlados em produção.

Da descoberta no contexto real de negócio à entrega auditável em produção — conectando Engenharia de Requisitos, Spec-Driven Development (SDD), Engenharia de Dados e execução assistida por agentes.

---

## Como atuo na era da IA

Gosto de trabalhar perto de quem vive o problema, no estilo forward-deployed. Nos meus projetos, públicos e privados, levanto a necessidade, escrevo histórias e especificações (SDD) e conduzo agentes de IA, em fluxo assistido, na implementação até a produção.

- **Discovery & Regras de Negócio** — imersão no domínio, sistemas legados, integrações e restrições regulatórias para eliminar ambiguidade antes de escrever código.
- **Especificação Verificável** — requisitos estruturados (EARS/BDD, SDD), critérios de aceite testáveis e escopo fechado legível por humanos e agentes.
- **Engenharia de Dados & Integrações** — modelagem dimensional (Star Schema), SQL, dbt, pipelines ELT reprodutíveis e APIs resilientes com preservação de histórico.
- **Execução Assistida com Guardas** — agentes operando sob privilégio mínimo, falha fechada, separação entre execução e validação e suítes automatizadas antes de publicar.

---

## Stack

**Requisitos, Produto & IA** — Engenharia de Requisitos (IREB) · Discovery · EARS / BDD · Spec-Driven Development (SDD) · Guardrails & Validação de Agentes · Claude Code / API

**Engenharia & Modelagem de Dados** — dbt · SQL Avançado · Modelagem Dimensional (Star Schema, SCD 1/2/3) · Data Quality

**Pipelines & Ingestão** — ELT Moderno · Docker

**Cloud & Infraestrutura** — AWS (S3 · CloudFront · Secrets Manager · IAM) · GCP (BigQuery) · Kubernetes (k3s) · CI/CD

**Aplicações & Visualização** — Python · FastAPI · Django · PostgreSQL · TypeScript · ECharts

**Formação & estudo · pós em Engenharia de Dados** — Databricks · Airbyte · Terraform

**Go** — em estudo; projetos implementados por agentes sob minha especificação

---

## Projetos & Cases em destaque

### [Agente com Limites Verificados](https://jeysel.dev/cases/agente-com-limites-verificados) · *Método & Arquitetura de Agentes*
Fluxo assistido de especificação e implementação com agentes de IA sob contenção estrita — privilégio mínimo, proxy de rede controlado, falha fechada, separação entre agente executor e agente validador e suíte automatizada de contenção e mutação antes de qualquer publicação.

`SDD` `AI Agents` `Guardrails` `Testes Automatizados`

[ver case técnico →](https://jeysel.dev/cases/agente-com-limites-verificados)

### [Especificação para Dois Leitores](https://jeysel.dev/cases/especificacao-dois-leitores) · *Engenharia de Requisitos para IA*
Estruturação de especificações que funcionam simultaneamente como contrato de negócio claro para stakeholders humanos e instrução inequívoca, testável e sem falsos positivos para agentes de IA.

`Engenharia de Requisitos` `EARS` `BDD` `SDD`

[ver case técnico →](https://jeysel.dev/cases/especificacao-dois-leitores)

### [Compras Públicas SC](https://github.com/jeysel/compras-publicas-sc)
Pipeline end-to-end de Analytics Engineering sobre contratos públicos do Estado de SC — modelagem `staging → intermediate → marts` com dbt (testes de dados, `sqlfluff`, linhagem publicada), PostgreSQL e dashboard próprio (TypeScript + ECharts), com API e ingestão em Go 1.26 pela eficiência: binário compilado estático, imagem distroless com menor superfície de ataque e menor uso de recursos. Medido em 12/12/2026, antes → depois da migração da API: imagem 261,4 MB → 19,4 MB descomprimida (publicada no GHCR); memória ociosa 46,4 MiB → 3,7 MiB (local, 30 s após subir, 1 CPU, limite de 512 MiB).

80 mil+ contratos públicos desde 2016 · R$ 52 bi+ auditados · números atualizados no [dashboard](https://contratos-sc.jeysel.dev) · deploy GitOps em k3s + Argo CD

[![contratos públicos SC](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcontratos-sc.jeysel.dev%2Fapi%2Fv1%2Fkpis-resumo&query=%24.total_contratos&label=contratos%20p%C3%BAblicos%20SC&color=1F4E79&cacheSeconds=21600)](https://contratos-sc.jeysel.dev)

`dbt` `SQL` `PostgreSQL` `Go` `Star Schema` `Data Quality`

[ver dashboard →](https://contratos-sc.jeysel.dev)

### [Weather Analytics](https://github.com/jeysel/weather-analytics)
Pipeline de Analytics Engineering sobre dados meteorológicos da Open-Meteo para os 295 municípios de SC (série diária desde janeiro/2021 e horária desde janeiro/2024), modelados em dbt + BigQuery com marts particionados e pré-agregados (`GROUPING SETS`, poda de partição), com API e ingestão em Go 1.26 pela eficiência: binário compilado estático, imagem distroless com menor superfície de ataque e menor uso de recursos. Medido em 12/12/2026, antes → depois da migração da API: imagem 242,4 MB → 31,8 MB descomprimida (publicada no GHCR); memória ociosa 60 MiB → 8,6 MiB (local, 30 s após subir, 1 CPU).

`dbt` `BigQuery` `SQL` `Go` `ECharts` `Kubernetes`

[ver dashboard →](https://weather.jeysel.dev/)

### [Aluguel Pinheira](https://aluguelpinheira.com.br)
Portal de aluguel de temporada em produção (Praia da Pinheira/SC) com pipeline próprio de dados climáticos — scraper coletando balneabilidade oficial (IMA/SC) e previsão meteorológica (CIRAM/EPAGRI), com série histórica desde 2000. Gera boletins semanais e retrospectivas sazonais com narrativa via Claude API a partir dos dados computados e checagem automatizada antes de publicar.

`Django` `PostgreSQL` `AWS` `Claude API` `Web Scraping`

[aluguelpinheira.com.br →](https://aluguelpinheira.com.br)

---

## Outros projetos

- **[Desafio Indicium](https://github.com/jeysel/desafio_indicium)** — projeto final da certificação Analytics Engineer pela Indicium.ai (dbt Cloud, Databricks, Star Schema, staging → intermediate → marts, testes de qualidade).
- **[Data Warehouse Dimensional](https://github.com/jeysel/data-warehouse)** — Star Schema, SCD Tipo 2/3, ETL automatizado via Stored Procedures, PostgreSQL + Docker.

---

## Formação & certificações

- Certified Scrum Product Owner® (CSPO®) — Scrum Alliance (2026)
- Certificação Analytics Engineer — Indicium AI (2026)
- Certified Professional for Requirements Engineering (CPRE-FL) — IREB (2016)
- Pós-Graduação em Engenharia de Dados (424h) — Faculdade Facint / Data Science Academy (2024–2025)
- Pós-Graduação em Gerenciamento de Projetos — Senac SC / PMI (2010–2011)
- Curso Superior em Tecnologia da Informação — Senac SC (2007–2009)
- Técnico em Programação e Desenvolvimento de Sistemas — Senac SC (2002–2003)

---

## Domínio de negócio

Mais de 20 anos em engenharia de requisitos, software e dados, com atuação em sistemas críticos e ambientes regulados nos setores:
- Cartões de crédito e meios de pagamento
- Previdência privada e integrações financeiras (Pisys · PIX)
- Gestão fiscal e orçamento público (SEFAZ-SC / SIGEF · PPA · LDO · LOA)
- Compras e licitações públicas (TJSC · Betha Sistemas · Softplan · Lei 8.666/93 e 10.520/2002)
- Integração com Tribunais de Contas (TCE-SC)

---

## Contato

Vamos conversar?

- Portfólio e cases completos: [jeysel.dev](https://jeysel.dev)
- LinkedIn: [linkedin.com/in/jeyselpachecobastos](https://www.linkedin.com/in/jeyselpachecobastos/)
