## Tabelas com PK

| Tabela | Granularidade | PK |
|---------|--------------|---------|
| orders | 1 linha = 1 pedido | order_id |
| customers | 1 linha = 1 cadastro de cliente | customer_id |
| products | 1 linha = 1 produto | product_id |
| sellers | 1 linha = 1 vendedor | seller_id |
| order_items | 1 linha = 1 item de pedido | order_id + order_item_id |

## Classificação das Tabelas

| Tabela | Granularidade | Tipo |
|---------|--------------|---------|
| customers | 1 linha = 1 cadastro de cliente | Dimensão |
| products | 1 linha = 1 produto | Dimensão |
| sellers | 1 linha = 1 vendedor | Dimensão |
| orders | 1 linha = 1 pedido | Cabeçalho transacional |
| order_items | 1 linha = 1 item vendido por pedido | Fato transacional |
| order_payments | 1 linha = 1 pagamento de pedido | Fato transacional |
| order_reviews | 1 linha = 1 avaliação de pedido | Fato transacional |
| geolocation | 1 linha = 1 ocorrência geográfica associada a um CEP | Dimensão geográfica | 
| category_translation | 1 linha = 1 categoria | Dimensão auxiliar

## Relacionamentos validados 


|Tabela Origem	|Chave Estrangeira	|Tabela Destino |
|---------------|-------------------|---------------|
| orders	| customer_id	| customers |
| order_items	| order_id	| orders |
| order_items	| product_id	| products |
| order_items	| seller_id	| sellers |
| order_reviews	| order_id	| orders |
| order_payments	| order_id	| orders |

## Modelo de Dados

```text
customers
    |
    | customer_id
    v
orders
    |
    | order_id
    v
order_items
   / \
  /   \
 v     v
products sellers

orders
  |
  ├── order_reviews
  |
  └── order_payments
```

## Qualidade dos dados

A análise de qualidade dos dados indicou baixa incidência de valores nulos na maior parte das tabelas.

Os nulos identificados na tabela orders são majoritariamente compatíveis com o fluxo operacional dos pedidos, estando associados a pedidos cancelados, indisponíveis ou ainda em processamento. Foram encontrados apenas 8 pedidos com status "delivered" e ausência da data de entrega ao cliente.

Na tabela order_reviews, a ausência de títulos e comentários é compatível com o comportamento dos usuários, que frequentemente registram apenas a nota da avaliação.

A tabela products apresenta 610 registros com ausência de informações de categoria e descrição do produto, além de 2 registros sem informações de dimensões físicas.

De forma geral, a base apresenta boa qualidade e consistência para análises exploratórias e modelagem analítica.