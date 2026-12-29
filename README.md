# 💳 Detecção de Fraudes em Transações de Cartão de Crédito

## 📌 Sobre o projeto

Este projeto tem como objetivo desenvolver e avaliar modelos de Machine Learning capazes de identificar transações fraudulentas em operações com cartões de crédito.

O desafio consiste em detectar transações fraudulentas em uma base de dados altamente desbalanceada, na qual as operações legítimas representam a grande maioria dos registros.

Nesse cenário, a acurácia isoladamente não é suficiente para avaliar o desempenho dos modelos, sendo necessário utilizar métricas específicas para problemas de classificação desbalanceada.

## 🎯 Objetivos

- Explorar e compreender os dados de transações financeiras.
- Identificar o desbalanceamento entre transações legítimas e fraudulentas.
- Aplicar técnicas de balanceamento de classes.
- Treinar modelos de Machine Learning para classificação.
- Comparar o desempenho dos modelos utilizando diferentes métricas.
- Avaliar os resultados considerando os custos dos erros de classificação.


## 📊 Base de dados

Foi utilizada a base de dados **Credit Card Fraud Detection**, disponibilizada publicamente pelo TensorFlow.

- **Fonte:** [Credit Card Fraud Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
- **Variável-alvo:** `Class`
- **Classe 0:** Transações legítimas.
- **Classe 1:** Transações fraudulentas.

A base apresenta um problema de classificação binária com forte desbalanceamento entre as classes, tornando o desafio especialmente interessante para a aplicação de técnicas de Machine Learning.

## 🛠️ Tecnologias e bibliotecas

As principais ferramentas utilizadas no desenvolvimento deste projeto foram:

- **Python:** linguagem de programação.
- **Pandas:** manipulação e análise de dados.
- **NumPy:** operações numéricas.
- **Matplotlib:** visualização de dados.
- **Seaborn:** visualização estatística.
- **Scikit-learn:** treinamento e avaliação dos modelos de Machine Learning.
- **Imbalanced-learn:** aplicação de técnicas de balanceamento, incluindo SMOTE.
- **Jupyter Notebook:** ambiente de desenvolvimento e documentação dos experimentos.

## ⚙️ Etapas do desenvolvimento

### 1. Importação e exploração dos dados
- Carregamento da base de dados.
- Inspeção das primeiras observações.
- Análise das dimensões e tipos das variáveis.
- Verificação de valores ausentes.
- Análise da distribuição da variável-alvo.

### 2. Análise do desbalanceamento
- Identificação da distribuição das classes.
- Comparação entre transações legítimas e fraudulentas.
- Avaliação dos impactos do desbalanceamento na classificação.

### 3. Pré-processamento e balanceamento
- Preparação dos dados para treinamento.
- Aplicação de Undersampling.
- Aplicação de SMOTE.
- Comparação das estratégias de balanceamento.

### 4. Treinamento dos modelos
- Separação dos dados para treinamento e teste.
- Treinamento dos modelos de classificação.
- Comparação dos resultados obtidos.

### 5. Avaliação dos modelos
- Análise de Precision, Recall e F1-score.
- Avaliação de ROC-AUC e Average Precision.
- Análise das matrizes de confusão.
- Comparação dos custos hipotéticos dos erros de classificação.

## ⚖️ Tratamento do desbalanceamento

Como a base apresenta uma quantidade muito maior de transações legítimas do que fraudulentas, foram utilizadas duas técnicas para investigar o impacto do balanceamento no desempenho dos modelos.

### Undersampling

Técnica que reduz a quantidade de registros da classe majoritária, buscando equilibrar a distribuição entre as classes.

### SMOTE (Synthetic Minority Over-sampling Technique)

Técnica que gera novas observações sintéticas da classe minoritária, aumentando sua representatividade no conjunto de treinamento.

### Estratégias comparadas

- Dados originais, sem balanceamento.
- Dados com Undersampling.
- Dados com SMOTE.

A comparação permite avaliar como diferentes estratégias de balanceamento influenciam a identificação de transações fraudulentas.

## 📈 Métricas de avaliação

Para avaliar o desempenho dos modelos, foram utilizadas métricas adequadas a problemas de classificação desbalanceada.

- **Precision:** mede a proporção de previsões positivas que realmente são fraudes.
- **Recall:** mede a capacidade do modelo de identificar as transações fraudulentas existentes.
- **F1-score:** representa a média harmônica entre Precision e Recall.
- **ROC-AUC:** avalia a capacidade do modelo de distinguir as classes em diferentes limiares de classificação.
- **Average Precision:** resume o desempenho da curva Precision-Recall.
- **Custo hipotético:** permite analisar o impacto financeiro estimado dos erros de classificação.


## 📊 Resultados

Durante os experimentos, foram avaliadas diferentes estratégias de balanceamento e configurações de modelos de Machine Learning.

Os resultados foram analisados por meio de métricas de classificação, considerando especialmente a capacidade de identificar transações fraudulentas.

### Resultados gerais

| Métrica | Resultado |
|---|---:|
| ROC-AUC | 0.9802 |
| Average Precision | 0.8432 |

Os resultados demonstram a importância de utilizar métricas complementares para avaliar modelos em bases de dados desbalanceadas.

A comparação entre os modelos também considera Precision, Recall, F1-score e custo hipotético.

## 💡 Conclusão

O desenvolvimento deste projeto permitiu explorar os desafios da detecção de fraudes em transações financeiras utilizando técnicas de Machine Learning.

A análise evidenciou a importância do tratamento do desbalanceamento das classes e da escolha adequada das métricas de avaliação.

A comparação entre diferentes estratégias de balanceamento possibilitou compreender como essas abordagens podem influenciar o desempenho dos modelos de classificação.

Além disso, o projeto contribuiu para aprofundar conhecimentos em Python, análise de dados, pré-processamento e avaliação de modelos preditivos.

---

## 👩‍💻 Autora

**Vitória Caroline**

Estudante de Análise de Dados e Machine Learning, desenvolvendo projetos práticos para aprimorar conhecimentos em programação, estatística e ciência de dados.

### 🎓 Sobre o desenvolvimento

Este projeto foi desenvolvido como atividade prática do curso **Dados com Python**, oferecido pela [DIO (Digital Innovation One)](https://www.dio.me/), no módulo **Automação e Visualização de Dados com Python**.

**Orientação:** Dra. Isadora Garcia Ferrão.

O projeto faz parte da minha jornada de aprendizado e construção de portfólio na área de tecnologia e dados.

---

## 📊 Visualização dos resultados

O projeto também apresenta visualizações gráficas para facilitar a interpretação dos dados e a análise do desempenho dos modelos de Machine Learning.

Entre os resultados apresentados no notebook estão:

- Distribuição das transações legítimas e fraudulentas.
- Comparação das estratégias de balanceamento.
- Avaliação do desempenho dos modelos.
- Matrizes de confusão.
- Métricas de classificação e análise dos resultados.

Para visualizar todos os gráficos, dashboards e experimentos, acesse o notebook completo:

[📓 Acessar notebook — Detecção de Fraudes](/DeteccaodeFraudes%20(2).ipynb)
