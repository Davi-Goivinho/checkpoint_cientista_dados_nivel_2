# Veículos elétricos: perfil, tendências de mercado e previsão do valor de revenda

Projeto do **Checkpoint Cientista de Dados — Nível 2 (Alura)**. Uma análise completa de uma base com 3.000 veículos elétricos, da exploração estatística à modelagem preditiva do valor de revenda.

![Projeções de mercado](figures/17_projecoes.png)

## Objetivo

Ajudar uma empresa do setor de veículos elétricos a:

1. **Entender o perfil dos veículos**: distribuições, diferenças entre marcas, regiões, tipos de veículo e de uso, e associações entre as variáveis (com testes estatísticos).
2. **Acompanhar as tendências de mercado**: evolução anual de valor de revenda, custos e economia de CO₂, com projeções para 2025–2027.
3. **Prever o valor de revenda** (`Resale_Value_USD`) a partir das características do veículo e identificar o que mais pesa no preço.

## Estrutura do repositório

```
.
├── analise_veiculos_eletricos.ipynb   # notebook principal (análises, gráficos e conclusões)
├── data/
│   └── electric_vehicle_analytics.csv # base de dados (3.000 veículos x 25 colunas)
├── figures/                           # gráficos gerados pelo notebook (PNG)
├── requirements.txt                   # bibliotecas necessárias
└── README.md
```

O notebook está organizado em quatro partes:

| Parte | Conteúdo |
|---|---|
| **1. Exploração estatística e comparação de grupos** | qualidade dos dados, estatísticas descritivas, distribuições, correlações, ANOVA/Kruskal-Wallis, Tukey, ANCOVA, teste t de Welch/Mann-Whitney, qui-quadrado/V de Cramér, correção para testes múltiplos (FDR) |
| **2. Tendências de Mercado** | agregações anuais (médias, somas e proporções), gráficos de evolução, testes de tendência, projeções por regressão linear com intervalos de confiança e de predição, *backtest* |
| **3. Modelagem preditiva** | pré-processamento em *pipeline* (One-Hot Encoding + padronização), 9 algoritmos de regressão, ajuste de hiperparâmetros, *ensembles* (Voting e Stacking), avaliação no teste, importância das variáveis (permutação, coeficientes, dependência parcial) |
| **4. Recomendações para o Negócio** | como usar os resultados nas decisões de precificação, aquisição de estoque e custos |

## Dados

- **Fonte:** [Electric Vehicle Analytics Dataset — Kaggle](https://www.kaggle.com/datasets/khushikyad001/electric-vehicle-analytics-dataset)
- **Arquivo:** `data/electric_vehicle_analytics.csv` (incluído no repositório)
- **Tamanho:** 3.000 veículos, 25 colunas, sem valores nulos nem duplicatas
- **Variável-alvo:** `Resale_Value_USD` (valor estimado de revenda em US$)

O dicionário completo das variáveis está no início do notebook.

## Como executar

### Opção 1: Google Colab

1. Abra o [Google Colab](https://colab.research.google.com/) e vá em **Arquivo → Abrir notebook → GitHub**. Cole a URL deste repositório e escolha `analise_veiculos_eletricos.ipynb`.
2. Rode **Ambiente de execução → Executar tudo**.
3. Quando o notebook pedir, faça o upload do arquivo `electric_vehicle_analytics.csv`. Outra opção é clonar o repositório numa célula:
   ```python
   !git clone https://github.com/<seu-usuario>/<nome-do-repositorio>.git
   %cd <nome-do-repositorio>
   ```

Todas as bibliotecas já vêm instaladas no Colab.

### Opção 2: Jupyter Notebook local

Requisitos: **Python 3.8 ou superior**.

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repositorio>.git
cd <nome-do-repositorio>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook analise_veiculos_eletricos.ipynb
```

A execução completa leva cerca de 4 minutos, a maior parte no ajuste de hiperparâmetros e nos *ensembles*. Os gráficos são salvos automaticamente em `figures/`.

## Bibliotecas

| Biblioteca | Uso |
|---|---|
| `pandas`, `numpy` | manipulação e agregação dos dados |
| `matplotlib`, `seaborn` | visualizações |
| `scipy` | testes estatísticos (ANOVA, Kruskal-Wallis, t de Welch, Mann-Whitney, qui-quadrado, correlações) |
| `statsmodels` | Tukey HSD, ANCOVA, regressão OLS com intervalos de confiança/predição, correção FDR |
| `scikit-learn` | pré-processamento, modelos de regressão, validação cruzada, *ensembles*, importância por permutação |

## Principais resultados

**Exploração estatística**
- Base limpa e balanceada: sem nulos, duplicatas ou valores impossíveis, com marcas, regiões, tipos e usos em proporções iguais.
- **A capacidade da bateria é o grande fator do valor de revenda** (r = 0,92). A idade do veículo vem em seguida.
- Marca, modelo, região, tipo de veículo e tipo de uso **não alteram significativamente** o valor de revenda nem os custos (ANOVA, Kruskal-Wallis, ANCOVA e correção FDR). Marcas premium não retêm mais valor.
- Algumas colunas são derivadas de outras (CO₂ evitado ∝ quilometragem; custo de recarga = quilometragem × consumo × tarifa).

**Tendências de Mercado**
- O valor de revenda médio sobe **≈ US$ 483 por ano de fabricação (+2,2% ao ano)**, de US$ 20,0 mil (2015) para US$ 24,5 mil (2024). Na prática, é a curva de depreciação dos veículos.
- Custos de manutenção, seguro e recarga, CO₂ evitado e tecnologia (bateria, autonomia, potência) são **estáveis** entre as safras.
- Projeção do valor de revenda: **US$ 24,9 mil (2025), US$ 25,4 mil (2026) e US$ 25,9 mil (2027)**. O *backtest* teve erro de 2,3%.

**Modelagem preditiva**

| Modelo | R² (teste) | RMSE (teste) | MAE (teste) |
|---|---|---|---|
| **Lasso (escolhido)** | **0,902** | **US$ 1.737** | **US$ 1.508** |
| Stacking (Ridge, RF, GB, KNN) | 0,900 | US$ 1.750 | US$ 1.518 |
| Gradient Boosting (ajustado) | 0,899 | US$ 1.761 | US$ 1.518 |
| Random Forest (ajustado) | 0,895 | US$ 1.791 | US$ 1.530 |
| Baseline (média) | 0,000 | US$ 5.542 | US$ 4.625 |

- Dois fatores explicam quase todo o preço: **+US$ 204 por kWh de bateria** e **−US$ 491 por ano de idade**.
- *Ensembles* não superaram o modelo linear, porque a relação nos dados é linear e cerca de 10% da variação é ruído.

**Recomendações para o Negócio** (detalhadas no notebook): usar o modelo como ferramenta de precificação, priorizar baterias de maior capacidade no estoque, considerar a depreciação de ~US$ 490/ano, não pagar prêmio por marca, focar a redução de custos de frota na tarifa de energia e investir em dados reais de saúde da bateria.

## Galeria

| | |
|---|---|
| ![Correlação com a revenda](figures/05_correlacao_com_revenda.png) | ![Revenda por categoria](figures/07_revenda_por_categoria.png) |
| ![Evolução dos indicadores](figures/13_evolucao_indicadores.png) | ![Comparação de modelos](figures/18_comparacao_modelos.png) |
| ![Importância das variáveis](figures/20_importancia_permutacao.png) | ![Diagnóstico do modelo](figures/19_diagnostico_modelo_final.png) |

## Limitações

- A base parece **sintética**: relações esperadas no mundo real, como desgaste da bateria com o uso ou depreciação pela quilometragem, não aparecem, e várias colunas são derivadas de outras. As conclusões valem para esta base e não devem ser extrapoladas sem validação com dados reais.
- `Year` é o ano de fabricação, e todos os valores foram medidos num único momento. As "tendências" comparam **safras** de veículos, não a evolução do mercado ao longo do tempo.
- As projeções usam só 10 pontos anuais e supõem que a tendência linear continua.
