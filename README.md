# ETL — Historical Data from the Olympics

Pipeline de ETL para limpeza e transformação dos dados olímpicos da [Olympedia (1896–2022)](https://basedosdados.org/dataset/62f8cb83-ac37-48be-874b-b94dd92d3e2b), com saída pronta para uso no **Looker Studio** ou **Power BI**.


## Estrutura do projeto

```
olympics-etl/
│
├── raw/                                              # Arquivos brutos (.gz) — baixados do site "Base dos Dados"
│   ├── world_olympedia_olympics_athlete_bio_csv.gz
│   ├── world_olympedia_olympics_athlete_event_result_csv.gz
│   ├── world_olympedia_olympics_country_csv.gz
│   ├── world_olympedia_olympics_game_csv.gz
│   ├── world_olympedia_olympics_game_medal_tally_csv.gz
│   └── world_olympedia_olympics_result_csv.gz
│
├── output/                                           # CSVs limpos gerados pelo ETL
│   ├── dim_game.csv
│   ├── dim_country.csv
│   ├── dim_athlete.csv
│   ├── fact_athlete_events.csv
│   └── fact_medal_tally.csv
│
├── guia_etl_pandas.ipynb                             # Notebook principal com o ETL
├── guia_etl_python_pandas.pdf                        # Guia de referência em PDF
└── README.md
```


## Arquivos de entrada

| Arquivo                        | Linhas  | Descrição                                                            |
|--------------------------------|---------|----------------------------------------------------------------------|
| `athlete_bio_csv.gz`           | 155.861 | Dados biográficos dos atletas (nome, sexo, nascimento, altura, peso) |
| `athlete_event_result_csv.gz`  | 316.834 | Resultados por atleta e evento (medalha, posição, esporte)           |
| `country_csv.gz`               | 235     | Países e seus códigos NOC                                            |
| `game_csv.gz`                  | 64      | Edições dos Jogos Olímpicos (cidade, datas, país-sede)               |
| `game_medal_tally_csv.gz`      | 1.808   | Quadro de medalhas por país e edição                                 |
| `result_csv.gz`                | 7.394   | Descrições narrativas dos resultados por evento                      |


## 📤 Arquivos de saída

| Arquivo | Linhas | Descrição |
|---------|--------|-----------|
| `dim_game.csv` | ~55 | Dimensão edições — datas, cidade, season, duração |
| `dim_country.csv` | ~235 | Dimensão países — NOC e nome completo |
| `dim_athlete.csv` | ~155k | Dimensão atletas — dados biográficos limpos |
| `fact_athlete_events.csv` | ~316k | Fato principal — atleta × evento × medalha |
| `fact_medal_tally.csv` | ~1.8k | Fato — quadro de medalhas por país e edição |

---

## 🔗 Modelo de dados

```
dim_game        ←── edition_id  ──→  fact_athlete_events
dim_athlete     ←── athlete_id  ──→  fact_athlete_events
dim_country     ←── country_noc ──→  fact_athlete_events

dim_game        ←── edition_id  ──→  fact_medal_tally
dim_country     ←── country_noc ──→  fact_medal_tally
```

A tabela `fact_athlete_events` já inclui as colunas mais usadas em dashboards (`sex`, `age_at_games`, `city`, `season`, `year`, `host_noc`), minimizando a necessidade de joins no BI.

---

## ⚙️ Como executar

### Pré-requisitos

```bash
pip install pandas numpy openpyxl jupyter
```

### Rodar o ETL

1. Coloque os arquivos `.gz` na pasta `raw/`
2. Abra o notebook:

```bash
jupyter notebook guia_etl_pandas.ipynb
```

3. Execute todas as células em ordem (`Kernel → Restart & Run All`)
4. Os CSVs limpos serão gerados em `output/`

---

## 🧹 Transformações aplicadas

### `dim_game`
- Extrai `season` (Summer/Winter) da coluna `edition`
- Converte `start_date` e `end_date` para datetime
- Calcula `duration_days`
- Remove jogos futuros e sem data
- Remove colunas irrelevantes (`country_flag_url`, `competition_date`, `is_held`)

### `dim_country`
- Renomeia `noc` → `country_noc` e `name` → `country_name`
- Normaliza `country_noc` para uppercase sem espaços

### `dim_athlete`
- Preenche `birth_year` a partir de `birth_date` onde possível
- Remove valores impossíveis: `height` fora de 100–250 cm, `weight` fora de 30–300 kg
- Padroniza `sex` para Title Case (`Male` / `Female`)
- Remove colunas de texto longo (`description`, `special_notes`)

### `fact_athlete_events`
- Preenche nulos de `medal` com `"No Medal"`
- Cria flags booleanas: `has_medal`, `is_gold`, `is_silver`, `is_bronze`
- Extrai `season` e `year` da coluna `edition`
- Cria `position_numeric` (número limpo) e `position_label` (texto original)
- Join com `dim_athlete` para trazer `sex`, `birth_year`, `height`, `weight`
- Calcula `age_at_games`, removendo idades fora de 10–80 anos
- Join com `dim_game` para trazer `city` e `host_noc`

### `fact_medal_tally`
- Normaliza `country_noc` para uppercase
- Extrai `season`
- Join com `dim_country` para enriquecer com nome do país


## 🗃️ Fonte dos dados

- **Dataset:** [Historical Data from the Olympics — Base dos Dados](https://basedosdados.org/dataset/62f8cb83-ac37-48be-874b-b94dd92d3e2b)
- **Organização:** [Olympedia](https://www.olympedia.org/)
- **Cobertura temporal:** 1896 – 2022
