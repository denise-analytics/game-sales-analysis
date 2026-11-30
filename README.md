# Game Sales Analysis — Análise de mercado e estratégia comercial

Análise do mercado global de videogames para identificar padrões de desempenho comercial e apoiar o planejamento das campanhas publicitárias da loja online Ice para 2017.

O projeto combina preparação de dados, análise exploratória, visualização de dados, segmentação regional, análise de correlação e testes de hipóteses estatísticas.

## Principais resultados

O período de 2013 a 2016 foi selecionado para a análise comercial, reunindo 2.233 registros.

| Indicador | Resultado |
|---|---|
| Plataforma líder em vendas acumuladas | PS4 — US$ 314,14 milhões |
| Gênero líder em vendas acumuladas | Action — US$ 321,87 milhões |
| Gênero com maior média de vendas por jogo | Shooter — US$ 1,25 milhão |
| Duração mediana observada das plataformas analisadas | 7,50 anos |
| Títulos disponíveis em múltiplas plataformas | 473 |

PS4 e Xbox One foram identificados como as plataformas com maior potencial comercial para 2017, considerando a evolução recente das vendas.

## Materiais do projeto

- [Notebook — análise completa](notebooks/game_sales_analysis.ipynb)
- [Base de dados — vendas de videogames](data/games.csv)

## Dados e preparação

A base contém informações históricas sobre jogos, plataformas, anos de lançamento, gêneros, vendas regionais, avaliações de usuários e críticos e classificação indicativa ESRB.

A preparação dos dados inclui:

- Padronização dos nomes das colunas.
- Conversão dos tipos de dados.
- Verificação de valores ausentes e duplicatas.
- Tratamento das avaliações indefinidas (`tbd`).
- Remoção de registros sem informações essenciais.
- Cálculo das vendas globais em milhões de dólares.
- Seleção do período relevante para a análise comercial.

Um registro com ano de lançamento inconsistente do Nintendo DS foi desconsiderado exclusivamente no cálculo da duração das plataformas.

## Desempenho comercial

A análise histórica permitiu identificar a renovação das gerações de consoles e a importância de considerar tendências recentes, em vez de utilizar exclusivamente as vendas acumuladas.

Entre as 22 plataformas sem lançamentos registrados em 2016, a duração média observada foi de 7,14 anos e a mediana de 7,50 anos.

| Plataforma | Vendas globais no período |
|---|---:|
| PS4 | US$ 314,14 milhões |
| PS3 | US$ 181,43 milhões |
| Xbox One | US$ 159,32 milhões |
| Nintendo 3DS | US$ 143,25 milhões |
| Xbox 360 | US$ 136,80 milhões |

Embora PS3 e Xbox 360 tenham apresentado volumes expressivos, suas trajetórias de queda reduziram seu potencial comercial para 2017.

## Perfil dos consumidores por região

Os resultados demonstram diferenças nas preferências dos mercados ocidentais e japonês.

| Mercado | Plataforma líder | Participação nas vendas | Gêneros prioritários |
|---|---|---:|---|
| América do Norte | PS4 | 24,84% | Action, Shooter e Sports |
| Europa | PS4 | 35,97% | Action, Shooter e Sports |
| Japão | Nintendo 3DS | 48,17% | Role-Playing e Action |

A classificação ESRB M apresentou o maior volume de vendas na América do Norte e na Europa. No Japão, a elevada proporção de vendas de jogos sem classificação ESRB limita essa comparação.

## Relação entre avaliações e vendas

A correlação de Pearson foi utilizada para investigar a associação entre as avaliações e as vendas globais dos jogos de PS4.

| Indicador | Correlação | Interpretação |
|---|---:|---|
| Avaliações da crítica | 0,4066 | Associação positiva moderada |
| Avaliações dos usuários | -0,0320 | Associação linear desprezível |

As avaliações da crítica podem servir como indicador complementar na seleção de jogos, mas a correlação não comprova causalidade.

## Testes de hipóteses

Foi utilizado o teste t de Welch para comparar as médias das avaliações dos usuários, com nível de significância de 5%, sem assumir igualdade entre as variâncias.

| Comparação | Médias | Valor-p | Resultado |
|---|---|---:|---|
| Xbox One vs PC | 6,52 vs 6,27 | 0,147596 | H₀ não rejeitada |
| Action vs Sports | 6,84 vs 5,24 | 1,446004 × 10⁻²⁰ | H₀ rejeitada |

Não foram encontradas evidências estatísticas suficientes para afirmar que as avaliações médias de Xbox One e PC são diferentes.

O gênero Action apresentou avaliação média significativamente superior à de Sports.

## Limitações e recomendações

A interpretação dos resultados considera as seguintes limitações:

- Possível incompletude dos dados de 2016.
- Ausência de avaliações e classificações ESRB em parte dos registros.
- Possível dependência entre avaliações de um mesmo título em diferentes plataformas.
- Duração observada das plataformas como aproximação do ciclo de vida comercial.
- Ausência de informações sobre custos, margens e investimentos publicitários.

Com base nos resultados, recomenda-se:

- Priorizar PS4 e Xbox One nas campanhas dos mercados ocidentais.
- Direcionar campanhas no Japão ao Nintendo 3DS e aos gêneros Role-Playing e Action.
- Considerar o desempenho comercial dos gêneros na seleção dos jogos.
- Utilizar as avaliações da crítica e a classificação indicativa como indicadores complementares.
- Atualizar periodicamente as análises conforme novos dados estiverem disponíveis.

## Arquivos principais

| Caminho | Conteúdo |
|---|---|
| `notebooks/game_sales_analysis.ipynb` | Preparação, análise exploratória, visualizações, testes estatísticos e conclusões |
| `data/games.csv` | Base histórica de vendas de videogames |
| `requirements.txt` | Dependências do projeto |
| `README.md` | Documentação do projeto |
| `.gitignore` | Configuração de arquivos ignorados pelo Git |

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

3. Abra o notebook `notebooks/game_sales_analysis.ipynb` no Jupyter Notebook ou no VS Code com suporte a notebooks Python.

4. Reinicie o kernel e execute todas as células na ordem, mantendo a estrutura original das pastas.

## Tecnologias

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Jupyter Notebook · Git · GitHub

## Autoria

Denise Duarte  
[GitHub — denise-analytics](https://github.com/denise-analytics)