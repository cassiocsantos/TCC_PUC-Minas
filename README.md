# Predição de Vendas e Análise de Sentimentos em E-commerce (TCC - PUC Minas)

Trabalho de Conclusão de Curso apresentado à pós-graduação em **Ciência de Dados e Big Data** da **PUC Minas** (2021).

📺 **[Assista à apresentação completa do projeto no YouTube (5 min)](https://www.youtube.com/watch?v=gn3DSnNkcNg)**

---

## 🎯 Contexto e Problema de Negócio
No comércio eletrônico, prever a demanda futura e compreender a satisfação real dos clientes são fatores críticos para tomada de decisão comercial, logística e de atendimento. 

Utilizando a base pública de dados reais do e-commerce brasileiro disponibilizada pela **Olist** (Kaggle), este estudo teve como objetivos:
1. **Previsão de Vendas (Séries Temporais):** Modelar e comparar diferentes abordagens estatísticas e de *Deep Learning* para prever o volume de vendas.
2. **Análise de Sentimentos (NLP):** Extrair percepções e padrões das avaliações textuais dos clientes sobre produtos e entregas.

---

## 🛠️ Arquitetura e Ferramentas Utilizadas
* **Python (Google Colab):** Limpeza, tratamento de *outliers*, análise exploratória (EDA) e modelagem preditiva.
* **Modelos de Séries Temporais Avaliados:** ARIMA, Auto ARIMA, Suavização Exponencial Simples e Redes Neurais Recorrentes (LSTM).
* **KNIME Analytics Platform:** Pipeline visual de processamento de linguagem natural (NLP) para classificação de sentimentos e geração de nuvem de palavras.

### Fluxo de Análise de Sentimentos (KNIME)
![Workflow KNIME](KNIME%20workflow.svg)

---

## 📊 Principais Resultados e Visualizações
* **Avaliação Comparativa de Modelos:** Os modelos foram comparados utilizando métricas de erro e análise de resíduos para identificar a abordagem mais aderente ao comportamento histórico de vendas do marketplace.
* **Percepção dos Clientes:** A análise textual permitiu identificar os principais termos associados à satisfação e insatisfação dos compradores.

### Nuvem de Palavras das Avaliações
![Nuvem de Sentimentos](Cloud%20Sentimentos.png)

---

## 📁 Estrutura do Repositório
* `TCC.ipynb` — Notebook completo com exploração de dados, tratamento e modelagem de séries temporais em Python.
* `KNIME workflow.svg` — Diagrama do fluxo de processamento de texto e análise de sentimentos.
* `Cloud Sentimentos.png` — Visualização dos termos mais relevantes extraídos das avaliações.
* `olist_*_dataset.csv` — Bases de dados públicas utilizadas (pedidos, clientes, produtos e avaliações).
(Nota: depois q
