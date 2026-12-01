# Game Sales Analysis — Análise de mercado e estratégia comercial

## Visão geral

Este projeto analisa o mercado global de videogames para identificar padrões de desempenho comercial e apoiar o planejamento de campanhas publicitárias da loja online Ice para 2017.

A análise utiliza dados históricos de vendas, plataformas, gêneros, avaliações de usuários e críticos e classificações indicativas ESRB.

## Objetivos

- Identificar tendências de vendas e ciclos de vida das plataformas.
- Identificar plataformas e gêneros com potencial comercial.
- Investigar a relação entre avaliações e vendas.
- Compreender as preferências dos consumidores por região.
- Testar hipóteses estatísticas sobre avaliações de usuários.
- Elaborar recomendações para campanhas publicitárias.

## Principais resultados

A análise comercial considera o período de 2013 a 2016, com 2.233 registros.

| Indicador | Resultado |
|---|---:|
| Plataforma líder em vendas | PS4 |
| Vendas acumuladas do PS4 | US$ 314,14 milhões |
| Gênero líder em vendas | Action |
| Vendas acumuladas de Action | US$ 321,87 milhões |
| Maior média de vendas por gênero | Shooter |
| Média de vendas de Shooter | US$ 1,25 milhão |
| Duração média observada das plataformas analisadas | 7,14 anos |
| Títulos disponíveis em múltiplas plataformas | 473 |

PS4 e Xbox One foram identificados como plataformas com potencial comercial para 2017.

## Materiais do projeto

- [Notebook — análise completa](notebooks/game_sales_analysis.ipynb)
- [Base de dados — vendas de videogames](data/games.csv)

## Dados analisados

O conjunto de dados contém informações históricas sobre lançamentos e vendas de videogames até 2016.

| Variável | Descrição |
|---|---|
| `name` | Nome do jogo |
| `platform` | Plataforma |
| `year_of_release` | Ano de lançamento |
| `genre` | Gênero |
| `na_sales` | Vendas na América do Norte |
| `eu_sales` | Vendas na Europa |
| `jp_sales` | Vendas no Japão |
| `other_sales` | Vendas em outras regiões |
| `critic_score` | Avaliação dos críticos, de 0 a 100 |
| `user_score` | Avaliação dos usuários, de 0 a 10 |
| `rating` | Classificação indicativa ESRB |

Os valores de vendas são expressos em milhões de dólares (USD).

## Metodologia

### 1. Preparação dos dados

- Padronização dos nomes das colunas.
- Conversão dos tipos de dados.
- Verificação de duplicatas e valores ausentes.
- Tratamento das avaliações indefinidas (`tbd`).
- Remoção de registros sem informações essenciais.
- Cálculo das vendas globais.

### 2. Análise exploratória

- Distribuição dos lançamentos por ano.
- Evolução histórica das vendas por plataforma.
- Estimativa da duração das plataformas.
- Seleção do período relevante.
- Comparação das vendas globais por plataforma.
- Análise das avaliações e suas correlações com as vendas.
- Comparação de jogos disponíveis em diferentes plataformas.
- Análise do desempenho comercial por gênero.

### 3. Perfil regional

- Identificação das cinco principais plataformas por região.
- Comparação das participações de mercado.
- Identificação dos cinco principais gêneros.
- Análise das vendas por classificação ESRB.

### 4. Análise estatística

- Formulação das hipóteses nulas e alternativas.
- Cálculo das médias, desvios padrão e variâncias.
- Aplicação do teste t de Welch.
- Interpretação dos resultados com nível de significância de 5%.

## Desempenho comercial

### Plataformas

| Plataforma | Vendas globais (milhões de USD) |
|---|---:|
| PS4 | 314,14 |
| PS3 | 181,43 |
| Xbox One | 159,32 |
| Nintendo 3DS | 143,25 |
| Xbox 360 | 136,80 |

Embora PS3 e Xbox 360 tenham apresentado volumes expressivos de vendas, suas trajetórias de queda reduziram seu potencial comercial para 2017.

Entre as 22 plataformas sem lançamentos registrados em 2016, a duração média observada foi de 7,14 anos e a mediana de 7,50 anos.

### Gêneros

| Gênero | Vendas globais (milhões de USD) |
|---|---:|
| Action | 321,87 |
| Shooter | 232,98 |
| Sports | 150,65 |
| Role-Playing | 145,89 |
| Misc | 62,82 |

Action apresentou o maior volume acumulado de vendas, enquanto Shooter registrou a maior média de vendas por jogo.

## Perfil dos consumidores por região

| Região | Plataforma líder | Participação | Gêneros prioritários |
|---|---|---:|---|
| América do Norte | PS4 | 24,84% | Action, Shooter e Sports |
| Europa | PS4 | 35,97% | Action, Shooter e Sports |
| Japão | Nintendo 3DS | 48,17% | Role-Playing e Action |

Os resultados demonstram diferenças entre os mercados ocidentais e japonês, indicando a importância de estratégias comerciais regionalizadas.

A classificação ESRB M apresentou o maior volume de vendas na América do Norte e na Europa. No Japão, a elevada proporção de jogos sem classificação ESRB limita essa comparação.

## Relação entre avaliações e vendas

A correlação de Pearson foi utilizada para investigar a associação entre avaliações e vendas globais dos jogos de PS4.

| Avaliação | Correlação | Interpretação |
|---|---:|---|
| Críticos | 0,4066 | Associação positiva moderada |
| Usuários | -0,0320 | Associação linear desprezível |

As avaliações dos críticos podem servir como indicador complementar na seleção de jogos, mas não comprovam uma relação de causalidade com as vendas.

## Testes de hipóteses

Foi aplicado o teste t de Welch bilateral, com nível de significância de 5%, sem assumir igualdade entre as variâncias.

### Hipótese 1 — Xbox One e PC

- **H₀:** as avaliações médias dos usuários são iguais.
- **H₁:** as avaliações médias dos usuários são diferentes.

| Indicador | Xbox One | PC |
|---|---:|---:|
| Avaliação média | 6,52 | 6,27 |
| Desvio padrão | 1,38 | 1,74 |
| Variância | 1,91 | 3,04 |

**Valor-p:** 0,147596

**Resultado:** não rejeitamos a hipótese nula. Não há evidências estatísticas suficientes para afirmar que as avaliações médias são diferentes.

### Hipótese 2 — Action e Sports

- **H₀:** as avaliações médias dos usuários são iguais.
- **H₁:** as avaliações médias dos usuários são diferentes.

| Indicador | Action | Sports |
|---|---:|---:|
| Avaliação média | 6,84 | 5,24 |
| Desvio padrão | 1,33 | 1,78 |
| Variância | 1,77 | 3,18 |

**Valor-p:** 1,446004 × 10⁻²⁰

**Resultado:** rejeitamos a hipótese nula. Existe uma diferença estatisticamente significativa entre as avaliações médias dos dois gêneros.

## Recomendações de negócio

- Priorizar PS4 e Xbox One nas campanhas dos mercados ocidentais.
- Direcionar campanhas no Japão ao Nintendo 3DS.
- Priorizar Action, Shooter e Sports na América do Norte e na Europa.
- Considerar Role-Playing e Action nas campanhas destinadas ao Japão.
- Utilizar avaliações dos críticos e classificações indicativas como indicadores complementares.
- Atualizar as estratégias conforme novos dados estiverem disponíveis.

## Limitações da análise

- Os dados de 2016 podem estar incompletos.
- Parte dos registros não possui avaliações ou classificação ESRB.
- A duração observada das plataformas representa uma aproximação do ciclo de vida comercial.
- Um registro com ano inconsistente do Nintendo DS foi desconsiderado exclusivamente no cálculo da duração das plataformas.
- Avaliações de um mesmo título em diferentes plataformas podem apresentar dependência.
- A ausência de informações sobre custos e margens impede conclusões sobre lucratividade e retorno dos investimentos publicitários.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Git e GitHub

## Estrutura do repositório

```text
game-sales-analysis/
├── data/
│   └── games.csv
├── notebooks/
│   └── game_sales_analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Reprodução da análise

1. Clone o repositório:

   ```bash
   git clone https://github.com/denise-analytics/game-sales-analysis.git
   cd game-sales-analysis
   ```

2. Instale as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Abra o arquivo `notebooks/game_sales_analysis.ipynb` no Jupyter Notebook ou no VS Code com suporte a notebooks Python.

4. Reinicie o kernel e execute todas as células na ordem, mantendo a estrutura original das pastas.

## Autoria

Denise Duarte  
[GitHub — denise-analytics](https://github.com/denise-analytics)