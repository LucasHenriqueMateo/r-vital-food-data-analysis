# Vital Food Data Analysis with R 🍎🥛

Este projeto realiza uma análise abrangente de dados de preços de alimentos essenciais (Ovos, Leite, Pão e Batatas) em cinco países diferentes: Austrália, Japão, Canadá, África do Sul e Suécia. O notebook utiliza a linguagem R para limpar, explorar e prever tendências de preços ao longo de um período de 5 anos (2018-2022).

## 📋 Descrição do Projeto
O notebook `vital-food-data-analysis-with-r.ipynb` examina a evolução dos preços médios mensais de alimentos básicos. O projeto abrange desde a preparação dos dados e conversão de séries temporais até a análise exploratória (EDA) e modelagem preditiva para entender a dinâmica de custos e inflação alimentar.

## 🌍 Contexto
Os dados permitem comparar o custo de vida e o poder de compra em diferentes regiões. As variáveis incluem País, Ano, Mês, Item Alimentar, Preço Médio (moeda local e USD), Disponibilidade e Qualidade.

## 🎯 Objetivo
- Preparar e limpar o dataset para análise de séries temporais.
- Analisar a variação de preços entre diferentes países e produtos.
- Investigar correlações e agrupamentos (clustering) nos dados.
- Realizar previsões (forecasting) de preços futuros para itens selecionados.

## 🚀 Fluxo de Trabalho
1.  **Configuração e Importação**: Carregamento de bibliotecas R essenciais e leitura do arquivo `Food Prices.csv`.
2.  **Preparação de Dados**:
    - Verificação de valores ausentes.
    - Engenharia de atributos: Criação de uma coluna `Date` combinando Ano e Mês para facilitar a análise temporal.
3.  **Análise Exploratória (EDA)**:
    - Visualização de tendências de preços ao longo do tempo com `ggplot2`.
    - Análise de distribuição e estatísticas descritivas.
4.  **Análise Avançada**:
    - **Correlação**: Uso de matrizes de correlação para entender relações entre variáveis.
    - **Clustering**: Aplicação de técnicas de agrupamento para identificar padrões similares entre países ou produtos.
5.  **Previsão (Forecasting)**:
    - Utilização do pacote `forecast` para modelar séries temporais.
    - Avaliação de modelos baseada em métricas como AIC, BIC e RMSE.

## 🛠️ Técnicas e Bibliotecas Utilizadas
- **R**: Linguagem principal.
- **Tidyverse**: Manipulação e visualização de dados (`dplyr`, `tidyr`, `readr`).
- **Lubridate**: Manipulação eficiente de datas.
- **Ggplot2**: Criação de gráficos e visualizações de dados.
- **Forecast**: Modelagem e previsão de séries temporais (ex: ARIMA, ETS).
- **Corrplot**: Visualização de matrizes de correlação.
- **Cluster**: Análise de agrupamento.
- **GridExtra**: Organização de múltiplos gráficos.

## 📈 Principais Resultados
- O modelo de previsão demonstrou um bom ajuste aos dados históricos (baixo AIC/BIC).
- As previsões indicaram uma potencial estabilidade nos preços do pão no futuro imediato, com flutuações mínimas.
- A análise permitiu identificar diferenças regionais significativas nos custos dos alimentos básicos.

## 💻 Como executar o notebook
1.  Certifique-se de ter um ambiente R configurado (RStudio ou Jupyter com Kernel R).
2.  Instale as dependências necessárias:
    ```R
    install.packages(c("tidyverse", "lubridate", "forecast", "corrplot", "gridExtra", "cluster"))
    ```
3.  Carregue o dataset `Food Prices.csv` e execute as células sequencialmente.