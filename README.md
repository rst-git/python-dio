# Detecção de Fraude em Cartões de Crédito 💳🔍

Este repositório contém uma solução de Machine Learning para detecção de transações fraudulentas usando dados históricos de cartões de crédito.

## 1. O Problema e o Desbalanceamento de Classes

O principal desafio deste projeto é o desbalanceamento extremo do conjunto de dados, onde as fraudes representam apenas **0,17%** de todas as transações (492 casos em 284.807).

### Por que o desbalanceamento muda a forma de avaliar?
Se usarmos a métrica tradicional de **Acurácia**, um modelo ingênuo que diz que todas as transações são normais alcançará uma acurácia de **99,83%**. No entanto, ele falhará em capturar qualquer fraude, o que resultaria em perdas financeiras massivas. Por isso, a avaliação deve focar em métricas direcionadas para a classe minoritária (classe 1 - fraude):
* **Recall (Sensibilidade):** A proporção de fraudes reais que conseguimos identificar. É a métrica mais importante nesse contexto, pois o custo de não detectar uma fraude (Falso Negativo) é altíssimo.
* **Precisão:** A proporção de alarmes que de fato eram fraudes. Evita o excesso de alarmes falsos (Falsos Positivos) que causam atrito com o cliente legítimo.
* **F1-Score:** Média harmônica entre as duas, servindo como termômetro geral do modelo.

## 2. Preparação de Dados

Para preparar os dados de forma adequada para os modelos lineares e baseados em árvores, realizamos:
1. **Transformação Logarítmica (`log1p`):** Aplicada sobre a coluna `Amount` para suavizar a distribuição de valores de transações altamente assimétricos.
2. **Padronização (`StandardScaler`):** Aplicada às colunas de tempo (`Time`) e valor transformado (`log_amount`), garantindo média zero e variância unitária.
3. **Divisão Estratificada (`train_test_split` com `stratify=y`):** Garante que tanto o conjunto de treino (80%) quanto o de teste (20%) mantenham exatamente a proporção original de 0,17% de fraudes, evitando viés na validação.

## 3. Comparação entre os Modelos (Resultados na Classe 1)

Utilizamos três abordagens aplicando ponderação de pesos de classe para combater o desbalanceamento:

* **Regressão Logística (`class_weight='balanced'`):** 
  * **Recall:** 92%
  * **Precisão:** 6%
  * **F1-Score:** 11%
  * *Análise:* Excelente capacidade de detecção (92%), mas gera alarmes falsos em excesso devido à baixa precisão.
* **Random Forest (`class_weight='balanced'`):**
  * **Recall:** 73%
  * **Precisão:** 96%
  * **F1-Score:** 83%
  * *Análise:* Extremamente preciso, mas deixa escapar 27% das fraudes reais.
* **XGBoost (otimizado com `scale_pos_weight`):**
  * **Recall:** 83%
  * **Precisão:** 89%
  * **F1-Score:** 86%
  * *Análise:* Apresentou a melhor relação de equilíbrio geral de forma nativa.

## 4. Limiar de Decisão e Insights do SHAP

### Limiar de Decisão Otimizado para 0.3
Buscando aumentar a segurança e capturar o maior número possível de fraudes reais, ajustamos o **limiar de decisão (threshold) da Regressão Logística Tunada para 0.3** (em vez do padrão de 0.5). Isso resultou em:
* **Recall de 92%**
* Uma estabilização melhor do número de falsos positivos em comparação com o baseline inicial balanceado.

### O que o SHAP mostrou
A análise de explicabilidade com o método **SHAP (SHapley Additive exPlanations)** aplicada ao XGBoost revelou que:
* Variáveis latentes específicas (derivadas de PCA do conjunto original), especialmente **V14**, **V10** e **V12**, têm o maior peso na decisão.
* Valores baixos e negativos nessas variáveis indicam um aumento substancial e direto no risco e probabilidade da transação ser marcada como fraude.

## 5. O que Mudamos em Relação ao Trabalho da Expert

* **Validação Segura com Pipelines:** Implementamos pipelines estruturados integrados ao `GridSearchCV`. Isso garantiu que o escalonamento de dados fosse feito estritamente dentro de cada dobra de validação cruzada, eliminando o risco de vazamento de dados (*data leakage*).
* **Explicabilidade Avançada:** Implementamos o modelo preditivo XGBoost e aplicamos a biblioteca SHAP, permitindo uma explicação visual e matemática muito mais transparente e moderna de como as decisões do modelo são tomadas.
