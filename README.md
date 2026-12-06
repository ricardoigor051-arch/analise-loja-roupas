# Análise exploratória de vendas de uma loja de roupas

## Autor

Ricardo Igor Brito Rodriguees

## Sobre o projeto

Este projeto apresenta uma análise exploratória de dados utilizando Python, com uma base fictícia contendo 500 registros de vendas de uma loja de roupas ao longo de 12 meses.

O objetivo é compreender o comportamento das vendas, auxiliar no planejamento de estoque e avaliar estratégias promocionais.

## Perguntas investigadas

1. Qual categoria de roupa possui a maior quantidade de unidades vendidas?
2. Qual mês apresenta o maior faturamento?
3. Produtos em promoção vendem, em média, mais unidades do que produtos sem promoção?

## Ferramentas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy
- GitHub

## Metodologia

- Criação da base de dados fictícia.
- Carregamento e verificação da qualidade dos dados.
- Exploração utilizando filtros e agrupamentos.
- Estatística descritiva.
- Construção de gráficos.
- Realização do teste t de Welch.
- Interpretação dos resultados.

## Principais resultados

- Vestido foi a categoria mais vendida, com 291 unidades.
- Dezembro apresentou o maior faturamento: 18.707 reais.
- Novembro apresentou o menor faturamento: 9.466 reais.
- O faturamento médio por venda foi de 346,48 reais.
- Vendas com promoção apresentaram média de 3,14 unidades.
- Vendas sem promoção apresentaram média de 2,94 unidades.

## Teste de hipótese

Foi utilizado o teste t de Welch unilateral, com nível de significância de 5%.

O valor-p encontrado foi de 0,0555. Portanto, não rejeitamos a hipótese nula, pois não existem evidências estatísticas suficientes para afirmar que vendas com promoção apresentam uma média superior de unidades vendidas.

## Limitações

A base de dados é fictícia e foi gerada aleatoriamente. Portanto, os resultados não podem ser generalizados para lojas reais.

## Estrutura do projeto

- dados/base.csv: base de dados original.
- analise_loja_roupas.ipynb: notebook com códigos, gráficos e análises.
- README.md: apresentação do projeto.

## Considerações finais

O projeto foi desenvolvido individualmente e possibilitou compreender como o Python facilita a análise de dados, automatizando cálculos, agrupamentos, visualizações e testes estatísticos.
