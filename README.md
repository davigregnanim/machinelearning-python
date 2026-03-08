# Previsão de Score de Crédito com Machine Learning

Este projeto utiliza Machine Learning em Python para prever o score de crédito de clientes com base em dados financeiros.

A aplicação utiliza algoritmos da biblioteca scikit-learn para treinar modelos capazes de identificar padrões nos dados e prever o score de novos clientes.

## Tecnologias utilizadas

- Python
- Pandas
- Scikit-learn

## Modelos de Machine Learning

Foram testados dois modelos:

- Random Forest
- K-Nearest Neighbors (KNN)

Após o treinamento e teste dos modelos, o Random Forest apresentou melhor desempenho.

## Como funciona

1. O projeto lê uma base de dados de clientes (`clientes.csv`).
2. As variáveis categóricas são convertidas em números utilizando LabelEncoder.
3. Os dados são divididos em:
   - dados de treino
   - dados de teste
4. Os modelos são treinados utilizando os dados de treino.
5. O desempenho é avaliado com accuracy_score.
6. O melhor modelo é utilizado para prever o score de novos clientes (`novos_clientes.csv`).
