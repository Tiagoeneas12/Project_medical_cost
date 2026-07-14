# 🏥 Medical Insurance Cost Prediction — Regressão Linear

Este repositório contém um projeto de **Machine Learning (Regressão)** aplicado a um dataset de custos médicos individuais de seguro de saúde.

O objetivo é prever o custo médico (**charges**) de um beneficiário com base em variáveis como idade, sexo, IMC, número de filhos, hábito de fumar e região.

Este projeto foi desenvolvido com foco educacional, visando praticar **análise exploratória de dados, pipelines de pré-processamento, modelagem de regressão, otimização de hiperparâmetros e avaliação/diagnóstico de modelos**.

---

## 🎯 Objetivo do projeto

* Explorar e analisar o dataset de custos médicos (EDA)
* Identificar os principais fatores associados ao custo do seguro (ex: tabagismo, IMC, idade)
* Realizar pré-processamento de variáveis categóricas e numéricas
* Construir pipelines de Machine Learning com `scikit-learn`
* Treinar e comparar modelos de regressão lineares (com e sem regularização)
* Otimizar hiperparâmetros via `GridSearchCV`
* Avaliar performance com métricas apropriadas (MAE, RMSE, R²)
* Diagnosticar resíduos para identificar limitações do modelo e definir próximos passos

---

## 📁 Organização do projeto

```
├── dados/                 <- Dataset utilizado no projeto
│
├── notebooks/              <- Notebooks de exploração e modelagem
│   ├── 01-eda.ipynb        <- Análise exploratória dos dados
│   ├── 02-model.ipynb      <- Pré-processamento, modelagem e avaliação
│   │
│   └── src/                <- Código auxiliar do projeto
│       ├── __init__.py
│       ├── config.py       <- Configurações gerais do projeto (paths, parâmetros)
│       ├── graficos.py     <- Funções de visualização e comparação de modelos
│       ├── models.py       <- Funções de treino, validação cruzada e grid search
│       └── auxiliares.py   <- Funções auxiliares (ex: extração de coeficientes)
│
├── modelos/                <- Modelos treinados e serializados (.pkl / joblib)
├── relatorios/              <- Relatórios e outputs analíticos
│   └── imagens/             <- Gráficos e visualizações geradas
│
├── .gitignore
├── LICENSE
├── environment.yml          <- Ambiente reprodutível (conda)
├── README.md
```

---

## 📚 Dataset

O dataset contém 1338 registros de beneficiários de plano de saúde, com as seguintes colunas:

| Coluna     | Descrição                                              |
|------------|----------------------------------------------------------|
| `age`      | Idade do beneficiário                                    |
| `sex`      | Sexo (`male` / `female`)                                  |
| `bmi`      | Índice de massa corporal (IMC)                            |
| `children` | Número de filhos/dependentes cobertos pelo plano          |
| `smoker`   | Se a pessoa é fumante (`yes` / `no`)                       |
| `region`   | Região de residência nos EUA                               |
| `charges`  | Custo médico individual cobrado pelo plano (**variável-alvo**) |

---

## ⚙️ Configuração do ambiente

Clone o repositório:

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repositorio>
cd <nome-do-repositorio>
```

Crie o ambiente:

```bash
conda env create -f environment.yml
conda activate machine_learning
```

Execute os notebooks na pasta:

```
notebooks/
```

---

## 🧠 Estrutura do pipeline

O projeto segue uma abordagem modular com separação clara de responsabilidades:

* **config.py** → centraliza caminhos e configurações do projeto (dados originais, dados limpos, modelo final)
* **graficos.py** → funções para visualização, comparação de métricas entre modelos e diagnóstico de resíduos
* **models.py** → funções de treino/validação cruzada e busca de hiperparâmetros (`grid_search_cv_regressor`)
* **auxiliares.py** → funções auxiliares, como extração e organização de coeficientes do modelo

Essa organização facilita **reuso, manutenção e escalabilidade do projeto**.

---

## 📊 Etapas do projeto

1. Análise exploratória dos dados (EDA)
2. Identificação e remoção de duplicatas
3. Tratamento de variáveis categóricas e numéricas (`ColumnTransformer`)
4. Transformação da variável-alvo para reduzir assimetria (`PowerTransformer`)
5. Otimização de hiperparâmetros do `ElasticNet` via `GridSearchCV`
6. Comparação com baseline (`DummyRegressor`) e outros modelos lineares (`LinearRegression`, `Ridge`, `Lasso`)
7. Interpretação dos coeficientes do modelo
8. Diagnóstico de resíduos
9. Exportação do modelo final treinado

---

## 📈 Modelos utilizados

* Dummy Regressor (baseline)
* Linear Regression
* Ridge
* Lasso
* ElasticNet (otimizado via `GridSearchCV`)

> Próximos passos incluem a avaliação de modelos não-lineares (ex: `RandomForestRegressor`, `GradientBoostingRegressor`, `XGBoost`, `LightGBM`) para capturar interações não-lineares entre variáveis, como identificado no diagnóstico de resíduos.

---

## 📏 Métricas de avaliação

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score
* Tempo de treino (s)

---

## 🔎 Principais insights

* **Tabagismo (`smoker`) é o fator mais determinante** no custo médico — fumantes pagam de 2 a 4 vezes mais que não fumantes em praticamente todos os recortes analisados.
* `charges` é fortemente assimétrica à direita, o que motivou o uso de `PowerTransformer` (Yeo-Johnson) na variável-alvo.
* Os modelos lineares (com ou sem regularização) atingem R² ≈ 0,70–0,75, superando claramente o baseline, mas o diagnóstico de resíduos indica um **padrão sistemático de erro**, sugerindo interações não-lineares não capturadas (ex: `smoker × age`, `smoker × bmi`).

---

## 🧠 Objetivo educacional

Este projeto foi desenvolvido para praticar:

* Machine Learning supervisionado (regressão)
* Pipelines com `scikit-learn` (`ColumnTransformer`, `TransformedTargetRegressor`)
* Pré-processamento e transformação de variáveis
* Otimização de hiperparâmetros com `GridSearchCV`
* Diagnóstico de modelos (análise de resíduos)
* Organização modular de projetos em Python

---

## 📄 Licença

Projeto de uso educacional e livre para estudo. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.