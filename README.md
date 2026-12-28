# Veículos elétricos: perfil, tendências de mercado e previsão do valor de revenda

Projeto do **Checkpoint Cientista de Dados — Nível 2 (Alura)**. Uma análise completa de uma base com 3.000 veículos elétricos, da exploração estatística à modelagem preditiva do valor de revenda.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Davi-Goivinho/checkpoint_cientista_dados_nivel_2/blob/main/analise_veiculos_eletricos.ipynb)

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

O notebook está organizado em quatro partes, mais uma conclusão:

| Parte | Conteúdo |
|---|---|
| **1. Exploração estatística e comparação de grupos** | qualidade dos dados, estatísticas descritivas, distribuições, correlações, ANOVA/Kruskal-Wallis, Tukey, ANCOVA, teste t de Welch/Mann-Whitney, qui-quadrado/V de Cramér, correção para testes múltiplos (FDR) |
| **2. Tendências de Mercado** | agregações anuais (médias, somas e proporções), gráficos de evolução, testes de tendência, projeções por regressão linear com intervalos de confiança e de predição, *backtest* |
| **3. Modelagem preditiva** | pré-processamento em *pipeline* (One-Hot Encoding + padronização), 8 algoritmos de regressão comparados a um *baseline*, ajuste de hiperparâmetros, *ensembles* (Voting e Stacking), avaliação no teste, importância das variáveis (permutação, coeficientes, dependência parcial) |
| **4. Recomendações para o Negócio** | como usar os resultados nas decisões de precificação, aquisição de estoque e custos |
| **5. Conclusão** | respostas às três perguntas do projeto e principal limitação |

## Dados

- **Fonte:** [Electric Vehicle Analytics Dataset — Kaggle](https://www.kaggle.com/datasets/khushikyad001/electric-vehicle-analytics-dataset)
- **Arquivo:** `data/electric_vehicle_analytics.csv` (incluído no repositório)
- **Tamanho:** 3.000 veículos, 25 colunas, sem valores nulos nem duplicatas
- **Variável-alvo:** `Resale_Value_USD` (valor estimado de revenda em US$)

O dicionário completo das variáveis está no início do notebook.

## Como executar

### Opção 1: Google Colab

1. Clique no botão **Open in Colab** no topo deste README.
2. Rode **Ambiente de execução → Executar tudo**. Os dados são lidos direto deste repositório, sem upload.

Todas as bibliotecas já vêm instaladas no Colab.

### Opção 2: Jupyter Notebook local

Requisitos: **Python 3.8 ou superior**.

```bash
git clone https://github.com/Davi-Goivinho/checkpoint_cientista_dados_nivel_2.git
cd checkpoint_cientista_dados_nivel_2

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook analise_veiculos_eletricos.ipynb
```

A execução completa leva cerca de 4 minutos, a maior parte no ajuste de hiperparâmetros e nos *ensembles*. Os gráficos são salvos automaticamente em `figures/`. O notebook já está no repositório com os resultados, então dá para ler a análise completa sem executar nada.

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
- Base completa e balanceada: sem nulos, duplicatas ou valores fora de faixa, com marcas, regiões, tipos e usos em proporções iguais.
- **A capacidade da bateria é o grande fator do valor de revenda** (r = 0,92). A idade do veículo vem em seguida.
- Marca, modelo, região, tipo de veículo e tipo de uso **não alteram significativamente** o valor de revenda nem os custos (ANOVA, Kruskal-Wallis, ANCOVA e correção FDR). Marcas premium não retêm mais valor.
- Algumas colunas são derivadas de outras (CO₂ evitado ∝ quilometragem; custo mensal de recarga = quilometragem total × consumo × tarifa ÷ 12).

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
| Baseline (média) | −0,002 | US$ 5.542 | US$ 4.625 |

- A tabela mostra os principais modelos; a comparação completa está no notebook.
- Dois fatores explicam quase todo o preço: **+US$ 204 por kWh de bateria** e **−US$ 491 por ano de idade** (coeficientes da regressão linear). Uma regressão só com essas duas variáveis iguala o modelo completo.
- *Ensembles* não superaram o modelo linear, porque a relação nos dados é linear e cerca de 10% da variação é ruído.

**Recomendações para o Negócio** (detalhadas no notebook): usar o modelo como ferramenta de precificação, priorizar baterias de maior capacidade no estoque, considerar a depreciação de ~US$ 490/ano, não pagar prêmio por marca, validar o custo de recarga antes de usá-lo em orçamentos de frota e investir em dados reais de saúde da bateria.

## Galeria

| | |
|---|---|
| ![Correlação com a revenda](figures/05_correlacao_com_revenda.png) | ![Revenda por categoria](figures/07_revenda_por_categoria.png) |
| ![Evolução dos indicadores](figures/13_evolucao_indicadores.png) | ![Comparação de modelos](figures/18_comparacao_modelos.png) |
| ![Importância das variáveis](figures/20_importancia_permutacao.png) | ![Diagnóstico do modelo](figures/19_diagnostico_modelo_final.png) |

## Limitações

- A base parece **sintética**: há combinações incoerentes (a F-150 Lightning, uma picape de 2022, aparece como hatch e com ano 2015), relações esperadas no mundo real, como desgaste da bateria com o uso ou depreciação pela quilometragem, não aparecem, e várias colunas são derivadas de outras. As conclusões valem para esta base e não devem ser extrapoladas sem validação com dados reais.
- O **custo de recarga** provavelmente está superestimado: a coluna trata a quilometragem total do veículo como se fosse de um único ano. Isso afeta também o custo anual de propriedade.
- `Year` é o ano de fabricação, e todos os valores foram medidos num único momento. As "tendências" comparam **safras** de veículos, não a evolução do mercado ao longo do tempo.
- As projeções usam só 10 pontos anuais e supõem que a tendência linear continua.
