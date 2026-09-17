# Análise do Mercado Global de Videogames

## Visão geral

Este projeto apresenta uma análise do mercado global de videogames para identificar fatores associados ao desempenho comercial dos jogos e apoiar o planejamento de futuras campanhas.

O estudo considera a evolução dos lançamentos, o ciclo de vida das plataformas, o desempenho dos gêneros, as preferências regionais, as avaliações de usuários e especialistas e a classificação indicativa dos jogos.

## Objetivos

- Analisar a evolução dos lançamentos ao longo dos anos.
- Identificar as plataformas com maior desempenho comercial.
- Avaliar o ciclo de vida das principais plataformas.
- Investigar a relação entre avaliações e vendas.
- Comparar o desempenho dos diferentes gêneros.
- Identificar preferências regionais.
- Avaliar o impacto das classificações indicativas.
- Testar diferenças entre avaliações médias.
- Elaborar recomendações para campanhas futuras.

## Dados analisados

O conjunto de dados contém informações históricas sobre jogos comercializados em diferentes mercados:

| Variável | Descrição |
|---|---|
| `Name` | Nome do jogo |
| `Platform` | Plataforma de lançamento |
| `Year_of_Release` | Ano de lançamento |
| `Genre` | Gênero |
| `NA_sales` | Vendas na América do Norte |
| `EU_sales` | Vendas na Europa |
| `JP_sales` | Vendas no Japão |
| `Other_sales` | Vendas em outras regiões |
| `Critic_Score` | Avaliação dos especialistas |
| `User_Score` | Avaliação dos usuários |
| `Rating` | Classificação indicativa ESRB |

A base original possuía **16.715 registros**. Após a remoção das observações sem nome, gênero ou ano de lançamento, a análise foi realizada com **16.444 registros**.

## Metodologia

O projeto foi desenvolvido nas seguintes etapas:

1. compreensão e inspeção inicial dos dados;
2. padronização das colunas e conversão dos tipos;
3. tratamento dos valores ausentes;
4. cálculo das vendas globais;
5. análise da evolução dos lançamentos;
6. comparação do desempenho das plataformas;
7. análise dos gêneros e das avaliações;
8. construção dos perfis regionais;
9. realização de testes estatísticos;
10. elaboração de recomendações de negócio.

Os valores `tbd` encontrados nas avaliações dos usuários foram convertidos em valores ausentes. As avaliações e classificações indicativas ausentes foram preservadas para evitar preenchimentos artificiais.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Registros analisados | 16.444 |
| Período principal | 2013–2016 |
| Plataforma líder no período | PS4 |
| Vendas do PS4 no período | 314,14 milhões |
| Gênero com maior venda global | Ação |
| Vendas globais do gênero Ação | 1.716,52 milhões |
| Correlação entre crítica e vendas no PS4 | 0,41 |
| Classificação indicativa líder | E — Everyone |
| Xbox One × PC | Diferença significativa |
| Ação × Esportes | Diferença não significativa |

## Desempenho das plataformas

As plataformas apresentaram ciclos de crescimento, pico de vendas e posterior declínio, geralmente com duração aproximada de **8 a 10 anos**.

Para representar o cenário mais recente disponível na base, foi selecionado o período entre **2013 e 2016**.

Nesse intervalo, as plataformas com maiores vendas globais foram:

1. **PS4** — 314,14 milhões;
2. **PS3** — 181,43 milhões;
3. **Xbox One** — 159,32 milhões;
4. **Nintendo 3DS** — 143,25 milhões;
5. **Xbox 360** — 136,80 milhões.

O PS4 apresentou o maior volume de vendas no período. Xbox One e Nintendo 3DS também demonstraram participação relevante, enquanto plataformas mais antigas apresentaram redução de desempenho.

## Avaliações e gêneros

Na análise dos jogos de PS4, a correlação entre as avaliações dos especialistas e as vendas globais foi de aproximadamente **0,41**.

O resultado representa uma relação positiva moderada: jogos mais bem avaliados pela crítica apresentaram tendência de vendas maiores, embora a avaliação não explique isoladamente o desempenho comercial.

Os gêneros com maiores vendas globais acumuladas foram:

1. **Ação** — 1.716,52 milhões;
2. **Esportes** — 1.309,67 milhões;
3. **Tiro** — 1.041,36 milhões;
4. **RPG** — 931,08 milhões;
5. **Plataforma** — 825,55 milhões.

O elevado volume de vendas do gênero ação indica forte alcance comercial, mas o resultado também deve ser interpretado considerando a quantidade de títulos disponíveis.

## Perfil regional

As preferências por plataformas e gêneros variaram entre os mercados:

| Região | Plataforma líder | Gênero líder |
|---|---|---|
| América do Norte | Xbox 360 | Ação |
| Europa | PlayStation 2 | Ação |
| Japão | Nintendo DS | RPG |
| Outras regiões | PlayStation 2 | Ação |

O Japão apresentou um perfil distinto, com maior preferência por jogos de RPG. América do Norte, Europa e demais regiões demonstraram maior participação dos jogos de ação.

A classificação **E (Everyone)** liderou as vendas em todas as regiões, indicando maior alcance comercial para jogos destinados a públicos amplos.

## Testes estatísticos

Foram realizados testes t para amostras independentes, considerando um nível de significância de **5%**.

### Xbox One e PC

O teste comparou as avaliações médias dos usuários das duas plataformas.

- Valor-p: aproximadamente **0,000013**.
- Decisão: rejeitar a hipótese de igualdade das médias.

O resultado indica evidência estatística de diferença entre as avaliações médias dos usuários de Xbox One e PC.

### Ação e Esportes

O teste comparou as avaliações médias dos usuários dos dois gêneros.

- Valor-p: aproximadamente **0,074**.
- Decisão: não rejeitar a hipótese de igualdade das médias.

Não há evidência estatística suficiente para afirmar que as avaliações médias sejam diferentes entre os gêneros ação e esportes.

## Recomendação de negócio

A recomendação é priorizar plataformas com desempenho relevante no período mais recente, considerando especialmente **PS4, Xbox One e Nintendo 3DS**.

Campanhas de maior alcance podem concentrar esforços nos gêneros ação, esportes e tiro. Para o mercado japonês, recomenda-se atenção específica aos jogos de RPG.

As avaliações dos especialistas podem ser utilizadas como indicador complementar de potencial comercial, mas não devem ser analisadas isoladamente.

A definição de uma campanha deve combinar:

- estágio do ciclo de vida da plataforma;
- gênero do jogo;
- região de atuação;
- classificação indicativa;
- avaliações de usuários e especialistas;
- desempenho recente de vendas.

## Limitações

- Os dados estão disponíveis somente até 2016.
- Existem valores ausentes nas avaliações e classificações indicativas.
- A base apresenta unidades vendidas, mas não contém receita ou rentabilidade.
- Correlação não representa necessariamente uma relação de causa e efeito.
- Os resultados estatísticos dependem das amostras disponíveis.
- O desempenho histórico não garante o sucesso de lançamentos futuros.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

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

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/denise-analytics/game-sales-analysis.git
```

2. Acesse a pasta:

```bash
cd game-sales-analysis
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Entre na pasta do notebook:

```bash
cd notebooks
```

5. Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

Abra `game_sales_analysis.ipynb` e execute as células na ordem apresentada.

## Notebook

A análise completa, incluindo preparação dos dados, visualizações, perfis regionais, testes estatísticos e recomendações, está disponível em:

[`notebooks/game_sales_analysis.ipynb`](notebooks/game_sales_analysis.ipynb)

## Autora

**Denise Duarte**  
Analista de Dados Júnior | Python | SQL | Excel | Power BI