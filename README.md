# Machine Learning — Modelo Preditivo de Regressão Linear Ponta a Ponta

Pipeline completo de **Aprendizado de Máquina Supervisionado** em Python (`scikit-learn`), cobrindo desde a ingestão, análise exploratória de correlações e visualização distributiva até o treinamento, divisão treino/teste e avaliação estatística de um modelo de **Regressão Linear Múltipla**.

> **Nota de confidencialidade:** a base utilizada neste projeto (`USA_Housing.csv`) é um dataset público/fictício clássico de demonstração para modelagem preditiva. Nenhum dado real ou confidencial de operação foi incluído aqui.

---

## Visão Geral

Em Ciência de Dados aplicada a negócios, construir um modelo preditivo confiável exige muito mais do que chamar `.fit()` e `.predict()`. É preciso compreender a distribuição de cada variável, detectar outliers, verificar multicolinearidade e correlação com a variável-alvo e validar o poder de generalização fora da amostra de treino.

O caderno `16_MACHINE_LEARNING.ipynb` documenta esse fluxo completo de ponta a ponta sobre o problema de **precificação imobiliária (`Price`)**, servindo como molde metodológico direto para problemas quantitativos de negócio como **previsão de demanda, elasticidade de preço e projeção de faturamento**.

---

## Contexto de Negócio

Modelos de regressão são a base da análise preditiva no varejo e no mercado imobiliário: permitem quantificar **quanto cada variável explicativa** (renda média da região, idade do imóvel, número de cômodos, quartos e população) contribui para a formação do preço final — substituindo estimativas empíricas por uma equação estatística auditável.

## O Problema que Resolve

- **Precificação baseada em intuição:** substitui chutes sobre valor de mercado por estimativas fundamentadas em múltiplas variáveis simultâneas.
- **Falta de visibilidade sobre os drivers de valor:** revela quais atributos têm maior correlação positiva com o preço (`Avg_Area_Income`, número de cômodos, população).
- **Risco de overfitting:** separa dados em conjuntos de treino e teste (`train_test_split`) para medir a capacidade real de previsão em dados inéditos.

---

## Arquitetura do Pipeline de ML

```mermaid
flowchart LR
    D["1. Ingestão<br/>USA_Housing.csv"] --> E["2. EDA & Limpeza<br/>info, describe, boxplots e drop Address"]
    E --> C["3. Análise de Correlação<br/>Pairplot, Heatmap e Histograma de Price"]
    C --> S["4. Split Treino / Teste<br/>train_test_split (X, Y)"]
    S --> M["5. Treinamento<br/>LinearRegression (scikit-learn)"]
    M --> V["6. Avaliação<br/>Coeficientes e Métrica R²"]
```

---

## Etapas Implementadas no Notebook (`16_MACHINE_LEARNING.ipynb`)

1. **Configuração & Tratamento dos Dados:**
   - Leitura da base com `Pandas`, inspeção de tipos e estatísticas descritivas (`info()`, `describe()`).
   - Padronização de nomes de colunas (`Avg_Area_Income`, `Avg_Area_House_Age`, `Avg_Area_Number_of_Rooms`, `Avg_Area_Number_of_Bedrooms`, `Area_Population`).
   - Remoção de coluna textual não-numérica (`Address`).
   - Inspeção de outliers em `Avg_Area_Income` e `Price` via boxplots interativos (`Plotly`).
2. **Análise Exploratória & Correlações:**
   - Gráficos de dispersão em grade (`sns.pairplot`) cruzando todas as variáveis explicativas contra `Price`.
   - Ranking de correlação linear (`corr().sort_values(by="Price")`) e mapa de calor (`sns.heatmap`).
   - Distribuição da variável-alvo `Price` (`sns.histplot`).
3. **Modelagem & Avaliação (`scikit-learn`):**
   - Separação de matriz de features `X` e variável-alvo `Y`.
   - Particionamento em treino e teste (`train_test_split`).
   - Ajuste do modelo `LinearRegression`, geração de predições e avaliação de aderência via coeficiente de determinação ($R^2$).

---

## Stack

`Python 3` · `Pandas` · `NumPy` · `Scikit-learn` · `Seaborn` · `Matplotlib` · `Plotly` · `Jupyter / Google Colab`

---

## Como Rodar

```bash
git clone https://github.com/VitorSantos-1/Machine-Learning.git
cd Machine-Learning
pip install pandas numpy scikit-learn seaborn matplotlib plotly jupyter
jupyter notebook 16_MACHINE_LEARNING.ipynb
```

---

## Estrutura do Projeto

```text
Machine-Learning/
├── 16_MACHINE_LEARNING.ipynb   # Notebook completo (EDA, correlações, treino e avaliação R²)
├── .gitattributes
└── README.md
```

---

## Autor

**José Vitor Santos Pinheiro** — Análise de Dados, BI & Ciência de Dados (Varejo, Indústria e Distribuição).  
Contato: vytorsantt@gmail.com
