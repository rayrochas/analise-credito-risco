# Análise de Crédito e Risco

## Sobre o projeto

Este projeto tem como objetivo realizar uma análise exploratória de dados (EDA) de operações de crédito, buscando identificar padrões e características associados à inadimplência.

O estudo utiliza Python para explorar os dados, investigar possíveis relações entre as variáveis e compreender fatores que podem estar relacionados ao risco de crédito.

## Objetivos

- Explorar e compreender a base de dados de crédito.
- Identificar e tratar valores ausentes e inconsistências.
- Analisar o perfil dos clientes e das operações de crédito.
- Investigar características associadas à inadimplência.
- Preparar os dados para futuras aplicações de Machine Learning.

## Base de dados

Foi utilizado o conjunto de dados `credit_risk_dataset.csv`, disponibilizado no Kaggle.

A base contém 32.581 registros e 12 variáveis, incluindo informações sobre renda, idade, tempo de emprego, finalidade do empréstimo, taxa de juros e histórico de crédito.

A variável `loan_status` representa o resultado da operação:
- `0`: cliente não inadimplente.
- `1`: cliente inadimplente.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Estrutura do projeto

```text
analise-credito-risco/
├── data/
│   └── raw/
├── notebooks/
│   └── 01_analise_exploratoria.ipynb
├── reports/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Aprendizados

O projeto está sendo desenvolvido como parte da construção do meu portfólio em Ciência de Dados, com foco no desenvolvimento de habilidades em análise exploratória, manipulação de dados, identificação de padrões e Machine Learning.

