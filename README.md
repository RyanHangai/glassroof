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
- `requisitos.md`: perguntas de negócio e KPIs
- `COMO_USAR.md`: passo a passo para reproduzir o ambiente

## Equipe

Ryan Hangai, Ana Luiza Botelho, Arthur Guerra, Michel Domingues e Julio Magno.

Projeto acadêmico, Faculdade Impacta.
