# GlassRoof: Business Intelligence com dados eleitorais do TSE

Projeto de BI sobre as eleições de 1996 e 2016 em São Paulo, no formato de pesquisa sociológica solicitada pela Faculdade Impacta. Faz parte do Roteiro Integrado (Innovation Lab, BI, T-SQL e Análise Exploratória de Dados) e foi desenvolvido em conjunto pela equipe.

## Objetivo

Responder a 5 perguntas de negócio, acompanhadas por 5 KPIs, em um dashboard no Power BI conectado a um banco SQL Server:

1. Índice de voto por faixa de renda
2. Custo por voto
3. Taxa de sucesso feminina
4. Correlação entre IDH e partido
5. Representatividade racial (PPI)

As perguntas e os KPIs estão detalhados em [`requisitos.md`](requisitos.md).

## Dashboard

O relatório tem uma página por KPI (o KPI 1 tem duas, uma para Vereador e outra para Prefeito). O arquivo está em [`dashboard/glassroof.pbix`](dashboard/glassroof.pbix) e abre no Power BI Desktop.

### KPI 1: Índice de voto por faixa de renda (Vereador)

Índice de voto por quartil de renda e partido, correlação entre renda média do município e índice de voto, e evolução do voto por faixa de renda (1996 vs. 2016). Filtros por partido e ano.

![KPI 1 Vereador](dashboard/img/kpi1-vereador.png)

### KPI 1: Índice de voto por faixa de renda (Prefeito)

Mesma estrutura da página anterior, aplicada à eleição para Prefeito.

![KPI 1 Prefeito](dashboard/img/kpi1-prefeito.png)

### KPI 2: Custo por voto (2016)

Custo médio por voto e custo médio por candidato eleito, por partido, além da dispersão entre gasto total de campanha e votos e entre gasto total e candidatos eleitos. Filtro por partido.

![KPI 2](dashboard/img/kpi2.png)

### KPI 3: Taxa de sucesso feminina

Volume de candidatas e aproveitamento por partido, e dispersão entre candidatas lançadas e taxa de sucesso. Filtros por ano da eleição e cargo.

![KPI 3](dashboard/img/kpi3.png)

### KPI 4: Correlação IDH x partido

IDH médio ponderado do eleitorado por partido, composição de votos por faixa de IDH do município, dispersão entre IDH municipal e taxa de votos do partido, e coeficiente de correlação por partido. Filtros por partido e ano da eleição.

![KPI 4](dashboard/img/kpi4.png)

### KPI 5: Representatividade racial (PPI)

Candidatos e eleitos PPI, participação, representatividade e taxa de sucesso PPI em comparação com os demais candidatos, por partido.

![KPI 5](dashboard/img/kpi5.png)

## Tecnologias

SQL Server (T-SQL), Docker (ambiente local), Power BI (Power Query e DAX).

## Dados

| Tabela de staging          | Conteúdo                                          | Linhas  |
| -------------------------- | ------------------------------------------------- | ------- |
| `Staging_TSE`              | Votação 1996 e 2016                               | 246.128 |
| `Staging_Candidatos`       | Candidatos                                        | 147.402 |
| `Staging_Socio_Municipio`  | IDHM e renda per capita por município             | 645     |
| `Staging_Pop_Faixa_Genero` | População por faixa etária e gênero (1991 e 2010) | 43.860  |
| `Staging_Gastos_2016`      | Gastos eleitorais por partido                     | 34      |

## Modelo de dados

No Power BI, as tabelas de staging se relacionam com `dim_Partido` e `dim_Ano`, e as tabelas com dados municipais se ligam por uma chave de município padronizada (`municipio_chave`). Todas as relações são 1:* com filtro único.

## Estrutura do repositório

- `dados_brutos/`: arquivos originais
- `dados_limpos/`: dados tratados para carga
- `scripts_sql/`: scripts T-SQL (staging e views dos KPIs)
- `dashboard/`: arquivo do Power BI (`glassroof.pbix`) e prints das páginas (`img/`)
- `requisitos.md`: perguntas de negócio e KPIs
- `COMO_USAR.md`: passo a passo para reproduzir o ambiente

## Equipe

Ryan Hangai, Ana Luiza Botelho, Arthur Guerra, Michel Domingues e Julio Magno.

Projeto acadêmico, Faculdade Impacta.
