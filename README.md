# Projeto Olist

## Visão Geral

O Projeto Olist é uma iniciativa de desenvolvimento de uma plataforma de análise de dados para e-commerce utilizando a base pública da Olist.

O objetivo é evoluir gradualmente de uma análise exploratória de dados para uma solução mais completa, incorporando modelagem analítica, automação de processos, visualização de indicadores e, futuramente, uma aplicação para consulta e monitoramento de métricas de negócio.

O projeto foi estruturado em fases para permitir entregas incrementais e facilitar a evolução contínua da solução.

---

## Objetivos

- Compreender e modelar os dados da Olist.
- Desenvolver habilidades em análise de dados e Business Intelligence.
- Construir uma camada analítica voltada para tomada de decisão.
- Criar dashboards e indicadores de negócio.
- Evoluir para uma aplicação de consulta e visualização de métricas.

---

## Métricas de Negócio (Planejadas)

- GMV (Gross Merchandise Volume)
- Receita por pedido
- Ticket médio
- Prazo médio de entrega
- Taxa de atraso
- Taxa de cancelamento
- Avaliação média dos pedidos
- Retenção de clientes

---

## Perguntas de Negócio

- Como as vendas evoluem ao longo do tempo?
- Quais categorias geram maior faturamento?
- Quais estados possuem maior volume de pedidos?
- Qual o prazo médio de entrega?
- Quais vendedores apresentam melhor desempenho?
- Existe relação entre atraso na entrega e avaliação do cliente?

---

## Dataset

Base pública da Olist contendo informações sobre:

- Clientes
- Pedidos
- Produtos
- Vendedores
- Pagamentos
- Avaliações
- Geolocalização

Fonte:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

---

## Roadmap do Projeto

### Fase 1 — Entendimento dos Dados

**Objetivo:** compreender a estrutura do dataset e seus relacionamentos.

**Status:** 🚧 Em andamento (Fase 1)

**Entregáveis:**

- [x] Configuração do ambiente
- [x] Importação dos datasets
- [x] Identificação de chaves
- [x] Mapeamento de relacionamentos
- [x] Dicionário de dados
- [x] Análise de qualidade dos dados

---

### Fase 2 — Análise Exploratória (EDA)

**Objetivo:** identificar padrões, tendências e oportunidades de análise.

**Entregáveis:**

- [ ] Estatísticas descritivas
- [ ] Tratamento de valores ausentes
- [ ] Distribuições de variáveis
- [ ] Análise temporal de vendas
- [ ] Análise geográfica
- [ ] Análise de clientes
- [ ] Análise de vendedores
- [ ] Principais insights

---

### Fase 3 — Camada Analítica

**Objetivo:** transformar os dados em um modelo preparado para consumo analítico.

**Entregáveis:**

- [ ] Modelo dimensional
- [ ] Tabela fato
- [ ] Tabelas dimensão
- [ ] Métricas de negócio
- [ ] Indicadores padronizados

---

### Fase 4 — Dashboard

**Objetivo:** disponibilizar os indicadores de forma visual e intuitiva.

**Entregáveis:**

- [ ] Dashboard executivo
- [ ] Dashboard comercial
- [ ] Dashboard logístico
- [ ] Painel de acompanhamento de KPIs

**Tecnologias previstas:**

- Power BI
- Streamlit

---

### Fase 5 — Plataforma Olist (opcional/projeto futuro)

**Objetivo:** disponibilizar os resultados através de uma aplicação própria.

**Entregáveis previstos:**

- [ ] Integração com banco de dados
- [ ] API para consultas
- [ ] Interface web
- [ ] Sistema de relatórios
- [ ] Painel interativo de indicadores

---

## Estrutura do Projeto

```text
Projeto_Olist/
│
├── data/
├── docs/
    └── dicionario_docs.md
├── images/
├── notebooks/
│   └── 01_entendimento_dados.ipynb
├── outputs/
├── sql/
├── src/
    └── carregar_dados.py
    └── metricas.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Tecnologias

### Atualmente

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Git
- GitHub

### Futuramente

- PostgreSQL
- Power BI
- Streamlit
- FastAPI

---

## Status Atual

**Fase atual:** Transição para Fase 2 — Análise Exploratória (EDA)

**Concluído:**
- Configuração do ambiente
- Entendimento da estrutura dos dados
- Identificação das chaves
- Mapeamento dos relacionamentos
- Dicionário de dados
- Avaliação da qualidade dos dados

**Próximo marco:**
➡️ Implementar a Análise Exploratória e responder às primeiras perguntas de negócio.

---

## Aprendizados

Este projeto também funciona como um registro da evolução técnica ao longo do aprendizado em:

- Análise de Dados
- SQL
- Modelagem de Dados
- Business Intelligence
- Engenharia de Dados
- Desenvolvimento de Aplicações de Dados

---

## Autor

Desenvolvido por **Lara de Oliveira Ferreira**.
