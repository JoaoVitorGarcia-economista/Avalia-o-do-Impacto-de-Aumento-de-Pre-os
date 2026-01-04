Problema de negócio

A empresa realizou um reajuste de preços em um de seus produtos e precisava avaliar se essa decisão resultou em aumento de faturamento ou em queda no volume de vendas.

Sem uma análise estruturada, não era possível responder de forma objetiva se o aumento de preços foi financeiramente vantajoso nem compreender o impacto do reajuste sobre o comportamento de compra dos clientes.

Objetivo do projeto

O objetivo deste projeto foi analisar o impacto do aumento de preços sobre a quantidade vendida e a receita total, comparando os períodos anterior e posterior ao reajuste.

A análise busca apoiar decisões estratégicas relacionadas à política de preços e ao entendimento da elasticidade da demanda.

Base de dados

Foi construída uma base de dados relacional utilizando SQLite, contendo registros de vendas simuladas.

Cada registro representa um dia de venda e possui:

Data da venda
Produto
Quantidade vendida
Preço unitário

Os dados foram estruturados para representar dois períodos distintos: antes e depois do reajuste de preços.

Metodologia e resolução

A análise foi realizada em Python, utilizando SQL e a biblioteca pandas, seguindo as etapas abaixo:

Criação e armazenamento dos dados em um banco SQLite

Os dados de vendas foram simulados e armazenados em uma base SQLite, permitindo consultas estruturadas e integração com Python.

Carregamento e tratamento dos dados

Os dados foram extraídos do banco, tratados e preparados para análise, incluindo conversão de datas e cálculo da receita por venda.

Definição dos períodos de análise

Foi definida uma data de reajuste de preços, permitindo a separação dos dados em dois grupos:

Antes do reajuste
Depois do reajuste

Consolidação das métricas

Foram calculadas, para cada período:

Quantidade total vendida
Receita total
Preço médio praticado

Cálculo das variações percentuais

As métricas dos períodos foram comparadas, permitindo calcular a variação percentual da quantidade vendida e da receita após o aumento de preços.

Visualização dos resultados

Foi construído um gráfico de linha para visualizar a evolução da receita ao longo do tempo e identificar o impacto do reajuste.

Resultados e insights

A análise permitiu observar:

Redução no volume de vendas após o aumento de preços, indicando sensibilidade da demanda
Variação positiva da receita total, sugerindo que o aumento de preços compensou a queda no volume vendido
Evidências de elasticidade-preço moderada, permitindo aumento de faturamento mesmo com redução de quantidade

Esses resultados fornecem base objetiva para decisões futuras relacionadas à estratégia de precificação.

Conclusão

O projeto demonstrou como a análise de dados pode ser utilizada para avaliar decisões de precificação de forma objetiva.

A integração entre SQL e Python permitiu comparar períodos distintos e transformar dados de vendas em informações relevantes para a tomada de decisão comercial.

Ferramentas utilizadas

Python
pandas
matplotlib
SQLite
SQL
Jupyter Notebook / VS Code