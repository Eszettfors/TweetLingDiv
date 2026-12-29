# Data Dictionary — TweetLingDiv `v1`

This document describes the **TweetLingDiv** dataset (`v1`), published on Zenodo ([doi:10.5281/zenodo.19332457](https://zenodo.org/records/19332457)) and stored locally in `data/final_dataset/`.

For the methodological details and the harmonization decisions conducted to yield the final dataset, see [processing_decisions.md](processing_decisions.md).

---

## 1. Dataset Overview

- **Scope**: 8,118,398 geotagged tweets in **70 languages** across **236 countries/territories**, and **10  years (2012–2021)**.
- **Primary Source**: UNT Geotagged Tweet Archive (Feng et al., 2023), enriched with linguistic metadata from **Glottolog v5.2.1**, geographic/economic metadata from **Natural Earth** (`rnaturalearth`, `scale = "large"`), and lexical similarity from **ASJP v21**.
- **Format**: Four UTF-8 comma-separated (`.csv`) tables with header rows and one, which can be merged by joining on primary keys.
- **Namibia**: Note, the two-letter country ISO-code of Namibia is `NA`, meaning that it is read as a missing value. To avoid this, adjust the function used for reading the data to parse `NA` as a literal string, or modify the table after reading. 

---

## 2. Final Dataset Files 
The final dataset is found in (`data/final_dataset/`) which corresponds to the data published on zenodo. It consists of four tables described in the following:


### 2.1 `n_tweets_country_year_language.csv`

Primary data table containing annual tweet counts per country and language including only non-zero country–year–language combinations.

- **Dimensions**: 26,601 rows × 5 columns
- **Composite primary key**: `(country_code, year, language_code)`
- **Missing values**: None (note `"NA"` in `country_code` is Namibia)

| Column | Type | Unique | Range / Values | Description |
| :--- | :--- | ---: | :--- | :--- |
| `country_code` | string | 236 | ISO 3166-1 alpha-2 | Country/territory code based on tweet location. Foreign key to `country_data.csv`. |
| `year` | integer | 10 | `2012`–`2021` | Calendar year (`YYYY-01-01` through `YYYY-12-31`). |
| `language_code` | string | 70 | Harmonized Twitter ISO 639-1 tag (plus `ckb`, `chr`) | Language identifier from Twitter/UNT. Foreign key to `language_data.csv`. |
| `n_tweets` | integer | 1,189 | `1`–`608,118` (sum: `8,118,398`) | Number of unique geotagged tweet IDs in that country, year, and language. |
| `ISO6393` | string | 70 | ISO 639-3 three-letter code | Harmonized ISO 639-3 language code. Foreign key to `language_data.csv`. |

---

### 2.2 `country_data.csv`

Geographic, regional, and World Bank income metadata for all 236 countries and territories in the dataset, sourced from Natural Earth (`ne_countries(scale = "large")`).

- **Dimensions**: 236 rows × 6 columns
- **Primary key**: `country_code`
- **Missing values**: None (note `"NA"` in `country_code` is Namibia)

| Column | Type | Unique | Range / Values | Description |
| :--- | :--- | ---: | :--- | :--- |
| `country_code` | string | 236 | ISO 3166-1 alpha-2 | Primary key (harmonized `iso_a2_eh` from Natural Earth). |
| `country_code_a3` | string | 236 | ISO 3166-1 alpha-3 (e.g., `NAM`, `EST`, `SWE`) | Three-letter country code (harmonized `iso_a3_eh` from Natural Earth). |
| `country_name` | string | 236 | e.g. `Estonia`, `Brazil` | Country or territory display name from Natural Earth (`name`). |
| `continent` | string | 7 | `Africa` (55), `Asia` (52), `Europe` (51), `North America` (39), `Oceania` (22), `South America` (14), `Antarctica` (3) | Continent from Natural Earth, with `"Seven seas (open ocean)"` territories reassigned to geographic continents (see [processing_decisions.md](processing_decisions.md#3-geographic-harmonization)). |
| `region_wb` | string | 8 | `Europe & Central Asia` (61), `Sub-Saharan Africa` (51), `Latin America & Caribbean` (46), `East Asia & Pacific` (42), `Middle East & North Africa` (22), `South Asia` (8), `North America` (4), `Antarctica` (2) | World Bank geographic region from Natural Earth. |
| `income_grp` | string | 5 | `1. High income: OECD` (36), `2. High income: nonOECD` (45), `3. Upper middle income` (58), `4. Lower middle income` (56), `5. Low income` (41) | World Bank income group classification from Natural Earth. |

---

### 3.3 `language_data.csv`

Linguistic, geographic, genealogical, and endangerment metadata for all 70 languages in the dataset, sourced from Glottolog v5.2.1.

- **Dimensions**: 70 rows × 10 columns
- **Primary key**: `language_code` (1-to-1 unique correspondence with `ISO6393` and `glottocode`)
- **Missing values**: None

| Column | Type | Unique | Range / Values | Description |
| :--- | :--- | ---: | :--- | :--- |
| `language_code` | string | 70 | e.g., `en`, `sv` | Primary key; harmonized Twitter language code (`in` merged into `id`; `he` merged into `iw`). |
| `language_name` | string | 70 | e.g., `English`, `Swedish` | Human-readable language name. |
| `ISO6393` | string | 70 | Three-letter ISO 639-3 code | Harmonized ISO 639-3 code used to make the dataset interoperable with e.g., Census data. |
| `macroarea` | string | 5 | `Eurasia` (62), `North America` (3), `Africa` (2), `Papunesia` (2), `Africa;Eurasia;South America` (1, English) | Glottolog macroarea assignments. |
| `glottocode` | string | 70 | 8-character Glottolog ID (e.g., `basq1248`) | Glottolog v5.2.1 language identifier to enhance interoperability. |
| `latitude` | float | 68 | `-7.33458` to `64.7628` | Representative language latitude in decimal degrees (WGS84) from Glottolog. |
| `longitude` | float | 70 | `-83.163` to `135.0` | Representative language longitude in decimal degrees (WGS84) from Glottolog. |
| `aes` | integer | 4 | `1`, `2`, `3`, `6` (see scale below) | Aggregated Endangerment Status (AES) from Glottolog v5.2.1, with manual overrides documented in [processing_decisions.md](processing_decisions.md#2-language-harmonization-and-glottolog-enrichment). |
| `classification` | string | 64 | Slash-delimited Glottocode lineage, or `Isolate<glottocode>` | Genealogical classification path in Glottolog (e.g., `aust1305/khme1253`). |
| `family` | string | 15 | `Indo-European` (42), `Afro-Asiatic` (4), `Dravidian` (4), `Sino-Tibetan` (3), `Uralic` (3), `Austroasiatic` (2), `Austronesian` (2), `Tai-Kadai` (2), `Turkic` (2), `Basque` (1), `Eskimo-Aleut` (1), `Iroquoian` (1), `Japonic` (1), `Kartvelian` (1), `Koreanic` (1) | Top-level language family name derived from the root Glottocode of `classification` (`Basque` assigned explicitly for isolate `eus`). |

#### Glottolog AES Scale Reference

| `aes` | Glottolog Label | Equivalent Scales | Count in `v1` |
| :---: | :--- | :--- | :---: |
| `1` | not endangered | EGIDS ≤ 6a; UNESCO/ElCat: safe | 57 |
| `2` | threatened | EGIDS 6b; UNESCO/ElCat: vulnerable | 10 |
| `3` | shifting | EGIDS 7; UNESCO/ElCat: definitely endangered | 2 (`chr`, `sd`) |
| `4` | moribund | EGIDS 8a; UNESCO/ElCat: severely endangered | 0 |
| `5` | nearly extinct | EGIDS 8b; UNESCO/ElCat: critically endangered | 0 |
| `6` | extinct | EGIDS ≥ 9; UNESCO/ElCat: extinct | 1 (`ug` — inherited from Glottolog v5.2.1; see [processing_decisions.md](processing_decisions.md#6-known-v100-data-notes)) |

---

### 2.4 `diversity_measures.csv`

Country-year naive and similarity-sensitive (lexical) linguistic diversity indices calculated under the Leinster–Cobbold (2012) framework. Naive diversity corresponds to the effective number of equally abundant languages; diversity corresponds to the effective number of equally abundant and completely dissimilar languages. Only country-years with at least one tweet are included.

- **Dimensions**: 1,829 rows × 9 columns
- **Composite primary key**: `(country_code, year)`
- **Missing values**: None (note `"NA"` in `country_code` is Namibia)

| Column | Type | Unique | Range | Description |
| :--- | :--- | ---: | :--- | :--- |
| `country_code` | string | 236 | ISO 3166-1 alpha-2 | Foreign key to `country_data.csv`. |
| `year` | integer | 10 | `2012`–`2021` | Calendar year. |
| `tot_tweets` | integer | 900 | `1`–`641,547` (sum: `8,118,398`) | Total number of tweets observed in that country-year. |
| `richness` | integer | 52 | `1`–`52` | Naive diversity at $q = 0$: number of distinct languages observed. |
| `exp_shannon` | float | 1,495 | `1.0000`–`15.4652` | Naive diversity at $q = 1$: exponential of Shannon entropy, $\exp\left(-\sum_i p_i \ln p_i\right)$. |
| `inv_simpson` | float | 1,476 | `1.0000`–`10.3301` | Naive diversity at $q = 2$: inverse Simpson index, $1 / \sum_i p_i^2$. |
| `div_q_0` | float | 1,632 | `1.0000`–`4.7975` | Similarity-sensitive diversity $^0 D^Z$ using the ASJP lexical similarity matrix $Z$. |
| `div_q_1` | float | 1,632 | `1.0000`–`4.7019` | Similarity-sensitive diversity $^1 D^Z$. |
| `div_q_2` | float | 1,632 | `1.0000`–`4.6137` | Similarity-sensitive diversity $^2 D^Z$. |

#### Mathematical Definitions

Let $\mathbf{p} = (p_1, \dots, p_S)$ be the vector of language tweet proportions in a country-year ($\sum_i p_i = 1$) and $Z$ be the $S \times S$ symmetric lexical similarity matrix subsetted to those languages (with $Z_{ii} = 1$ and $0 \le Z_{ij} \le 1$). The similarity-sensitive diversity of order $q$ (Leinster & Cobbold, 2012) is:

$${}^q D^Z(\mathbf{p}) = \begin{cases} \left(\sum_{i=1}^{S} p_i \, (Z\mathbf{p})_i^{q-1}\right)^{\frac{1}{1-q}} & \text{if } q \neq 1 \\[8pt] \exp\left(-\sum_{i=1}^{S} p_i \ln (Z\mathbf{p})_i\right) & \text{if } q = 1 \end{cases}$$

When $Z = I$ (identity matrix, treating all distinct languages as completely dissimilar), ${}^q D^I(\mathbf{p})$ reduces to the Hill numbers, or naive diveristy: `richness` ($q = 0$), `exp_shannon` ($q = 1$), and `inv_simpson` ($q = 2$).

---

## 4. Supporting & Intermediate Repository Data (`data/`)

In addition to `data/final_dataset/`, this repository includes raw inputs and intermediate tables used during dataset construction:

| Path | Contents | Role in Pipeline |
| :--- | :--- | :--- |
| `data/raw/countries.txt`, `data/raw/languages.txt` | HTML dropdown extracts from the UNT web interface | Inputs to `setup_countries_and_langs.py` (245 countries, 72 raw language tags). |
| `data/raw/glotto_database.rds` | Glottolog v5.2.1 CLDF object fetched from Zenodo | Input to `process_glottolog.R`. |
| `data/raw/asjp_database.rds` | *(Git-ignored)* ASJP v21 CLDF object fetched via `fetch_asjp.R` | Input to `asjp_processing.R`. |
| `data/country_data/<CC>_n_tweets.csv` | 245 per-country raw API extract CSVs (`country`, `year`, `language`, `n_tweets`) | Outputs of `extraction.py`; inputs to `compile_country_data.R` (includes zero counts and pre-merge territories). |
| `data/processed/country_codes.csv`, `language_codes.csv` | Sorted lists of UNT country and language codes | Outputs of `setup_countries_and_langs.py`; inputs to `extraction.py`. |
| `data/processed/country_data.csv`, `language_data.csv` | Working country list and manual semicolon-delimited `ISO6391;ISO6393;language_name` lookup table | Inputs to `add_country_meta_data.R` and `add_language_meta_data.R`. |
| `data/processed/n_tweets_year_country.csv` | Combined non-zero tweet counts after `in`→`id` and `he`→`iw` merging, before territory consolidation | Output of `compile_country_data.R`; input to `add_country_meta_data.R`. |
| `data/processed/glottolog.csv` | Processed Glottolog v5.2.1 language and family table | Output of `process_glottolog.R`; input to `add_language_meta_data.R`. |
| `data/processed/asjp_wide.csv` | Cleaned 40-item Swadesh word lists for the 70 Twitter languages (one doculect per `ISO6393`) | Output of `asjp_processing.R`; input to `asjp_get_similarity.R`. |
