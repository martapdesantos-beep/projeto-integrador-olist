# Impacto dos Atrasos nas Entregas sobre a Satisfação dos Clientes (OLIST)

Projeto Integrador IV: Ciência de Dados Aplicada a Situações de Mercado (SENAC) — 1ª Entrega.

## Problema

Os atrasos nas entregas afetam a satisfação dos clientes? Este projeto analisa a relação entre o atraso em relação às datas estimadas de entrega e a nota de avaliação (`review_score`) dos pedidos na base da OLIST, além de identificar categorias, regiões e períodos sazonais que concentram os principais gargalos logísticos.

## Dados

Conjunto de dados públicos sobre o comércio eletrônico brasileiro da OLIST (2016–2018), disponível no [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

**Tabelas utilizadas:**
- `olist_orders_dataset`
- `olist_customers_dataset`
- `olist_order_items_dataset`
- `olist_products_dataset`
- `olist_order_reviews_dataset`

## Principais Resultados

- **96.478** pedidos concluídos com status `delivered`, formando uma base robusta para cruzar desempenho logístico e satisfação.
- **Categorias com maior volume de atrasos:** `cama_mesa_banho` (689) e `beleza_saude` (649).
- **Concentração geográfica:** a região Sudeste reúne o maior volume absoluto de atrasos (**4.048** pedidos).
- **Sazonalidade:** picos expressivos de atraso registrados em **novembro de 2017** e **março de 2018**.
- **Impacto na avaliação:** a média de `review_score` cai de **4,29** (no prazo) para **3,29** (até 3 dias de atraso), **2,11** (até 7 dias) e **1,68** (até 15 dias).

## Tecnologias e Ferramentas

- **Python:** utilizado com as bibliotecas `pandas`, `numpy` e `matplotlib` (integração com o Kaggle via `kagglehub`).
- **Google Colab:** [Acessar Notebook da Análise Exploratória](https://colab.research.google.com/drive/16Ny-rM393Qv4Bi6jvlj06Y47oI0C0BC6?usp=sharing)
- **GitHub:** controle de versão e armazenamento dos códigos-fonte.

## Equipe

- Ian Inagaki Santos
- Kathleen de Oliveira Maia
- Luiz Felipe da Silva Leite
- Marta Pereira Santos
