# Processing Decisions — TweetLingDiv `v1`

This document records the methodological choices, data-cleaning steps, harmonizations, and known issues in the `v1` dataset creation pipeline supporting the Zenodo release ([doi:10.5281/zenodo.19332457](https://zenodo.org/records/19332457)).

For table schemas and variable definitions, see [data_dictionary.md](data_dictionary.md).

---

## 1. Source Data & API Extraction

**Scripts**:
The following scripts are associated with pulling data from the UNT API: `dataset_creation/extract_data/setup_countries_and_langs.py`, `utils.py`, `extraction.py`, `dataset_creation/compile_tweet_data/compile_country_data.R`

1. **UNT Endpoint**:
   - Tweet counts are derived from the **UNT Geotagged Tweet Archive** (Feng et al., 2023) via the tweet-location endpoint (`https://sigspatial.yunhefeng.me/api/query_tweet_location.php`).
2. **Country and Languages**:
   - The available country codes (245) and language tags (72) were first parsed from the UNT web interface HTML dropdown lists and saved in `data/raw/countries.txt` and `data/raw/languages.txt`. These were then transformed into .csv by `setup_countries_and_langs.py` for further processing.
3. **Time span**:
   - Queries cover 10 full calendar years (`2012` through `2021`), requesting `from_date = YYYY-01-01` to `to_date = YYYY-12-31` for each country–language–year combination.
4. **Unique Tweet Counting**:
   - Each API response returns a JSON list of tweet IDs. Counts are computed as `len(set(ids))` to deduplicate any repeated IDs within a response.
5. **Sequential Requests & Retry Policy**:
   - Because the UNT API throttles when more than ~4 concurrent requests are issued, extraction is run sequentially per country (`export_one_country()`), resuming across runs by checking which `<CC>_n_tweets.csv` files already exist in `data/country_data/`.
6. **Zero-Count Filtering**:
   - Raw per-country files in `data/country_data/` record `0` for unobserved combinations. During compilation (`compile_country_data.R`), rows with `n_tweets == 0` are removed so that the final fact table only stores observed language occurrences.

---

## 2. Language Harmonization and Glottolog Enrichment

**Scripts**: `compile_country_data.R`, `dataset_creation/database_processing/fetch_glottolog.R`, `process_glottolog.R`, `dataset_creation/compile_tweet_data/add_language_meta_data.R`

### 2.1 Merging Legacy Twitter Language Codes
Twitter's language identification historically emitted deprecated ISO 639-1 codes alongside newer codes for Indonesian and Hebrew. In `compile_country_data.R`:
- `in` is recoded to `id` (**Indonesian**).
- `he` is recoded to `iw` (**Hebrew**).
- Where both codes co-occurred (in and `id` or `he` and `iw`) in the same country-year, their `n_tweets` counts were summed.
- Correspondingly, `he` and `in` are dropped in `add_language_meta_data.R`, reducing the 72 raw UNT language tags to **70 harmonized languages**.

### 2.2 Mapping Twitter Language Codes to ISO 639-3
Glottolog and ASJP are indexed by **ISO 639-3** and **Glottocodes** whereas Twitter uses ISO 639-1 two-letter codes (plus three-letter `ckb` and `chr`). A manual semicolon-delimited lookup table (`data/processed/language_data.csv`, columns `ISO6391;ISO6393;language_name`) bridges the two code systems.

Where a Twitter two-letter tag corresponds to an ISO 639-3 macrolanguage or has multiple Glottolog/ASJP candidates, a single representative individual language code was chosen as a proxy:

| Twitter `language_code` | Assigned `ISO6393` | `language_name` | Note |
| :--- | :--- | :--- | :--- |
| `zh` | `cmn` | Chinese | Mapped to Mandarin Chinese (`cmn`). |
| `ar` | `arb` | Arabic | Mapped to Standard Arabic (`arb`). |
| `fa` | `pes` | Persian | Mapped to Iranian Persian (`pes`). |
| `et` | `ekk` | Estonian | Mapped to Standard Estonian (`ekk`). |
| `iu` | `ike` | Inuktitut | Mapped to Eastern Canadian Inuktitut (`ike`). |
| `ne` | `npi` | Nepali | Mapped to individual language code `npi`. |
| `or` | `gax` | Oromo | Mapped to Borana-Arsi-Guji Oromo (`gax`); see [Known `v1` Data Notes](#6-known-v100-data-notes). |

### 2.3 Glottolog v5.2.1 Processing
- **Source Version**: Glottolog CLDF **v5.2.1** ([Zenodo record 15640174](https://zenodo.org/records/15640174)), fetched via `rcldf`.
- **Isolate Classification**: Languages marked `Is_Isolate == TRUE` in Glottolog are assigned `classification = "Isolate<glottocode>"` (e.g., `Isolatebasq1248` for Basque).
- **Top-Level Family**: Derived by taking the first Glottocode segment of `classification` and joining back to Glottolog's language names. Because isolates lack classifications, we prefix the glottocode of the langoid with `"Isolate"`, e.g., Basque (`basq1248`) receives the classification `Isolatebasq1248`. The language name is then assigned to the family. e.g.: `family = "Basque"`.
- **Aggregated Endangerment Status (AES) Overrides**:
  - Pushto (`pus`) had a missing (`NA`) AES value in Glottolog and was set to `1` (not endangered).
  - Croatian (`hrv`), Bosnian (`bos`), Serbian (`srp`), and Polish (`pol`) were manually set to `1` (not endangered) to reflect their status national/official languages.

---

## 3. Geographic Harmonization

**Script**: `dataset_creation/compile_tweet_data/add_country_meta_data.R`

1. **Namibia (`"NA"`) Preservation**:
   - Because `"NA"` is parsed as missing by default CSV readers, `add_country_meta_data.R` explicitly restores `is.na(country_code)` to `"NA"`.
2. **External Geography Source**:
   - Country names, ISO alpha-3 codes, continents, World Bank regions (`region_wb`), and income groups (`income_grp`) are sourced from Natural Earth via `rnaturalearth::ne_countries(scale = "large")`.
   - Where Natural Earth contains multiple polygons/entries sharing the same `iso_a2_eh` and `iso_a3_eh`, the first entry (`first()`) is retained, making sure that the primary political entity, e.g., France is retained.
3. **Territory-to-Sovereign Consolidation (245 → 236 entities)**:
   - Nine territories present in UNT are not represented as standalone entries under their ISO alpha-2 codes in Natural Earth `ne_countries(scale = "large")`. They were removed from `country_data.csv` and their tweet counts were merged (summed per country–year–language) into their respective parent sovereign states:

| Merged Territory Code(s) | Territory Name | Target Parent Code | Parent Country |
| :--- | :--- | :--- | :--- |
| `RE`, `YT`, `GP`, `GF`, `MQ` | Réunion, Mayotte, Guadeloupe, French Guiana, Martinique | `FR` | France |
| `CX`, `CC` | Christmas Island, Cocos (Keeling) Islands | `AU` | Australia |
| `BQ` | Caribbean Netherlands (Bonaire, Sint Eustatius and Saba) | `NL` | Netherlands |
| `BV` | Bouvet Island | `NO` | Norway |

4. **Continent Reassignment (`"Seven seas (open ocean)"`)**:
   - Natural Earth assigns several island and sub-Antarctic territories to `"Seven seas (open ocean)"`. These were reassigned to standard geographic continents:
     - **Africa**: `SH` (Saint Helena), `MU` (Mauritius), `SC` (Seychelles)
     - **Asia**: `MV` (Maldives), `IO` (British Indian Ocean Territory)
     - **South America**: `GS` (South Georgia and the South Sandwich Islands)
     - **Antarctica**: `TF` (French Southern Territories), `HM` (Heard Island and McDonald Islands)

---

## 4. ASJP Lexical Similarity Pipeline

**Scripts**: `dataset_creation/database_processing/fetch_asjp.R`, `asjp_processing.R`, `dataset_creation/diversity_measures/asjp_get_similarity.R`, `generate_similarities.R`

1. **Source Version**: ASJP **v21** ([Zenodo record 16736409](https://zenodo.org/records/16736409)), fetched via `rcldf`.
2. **40-Item Swadesh List**:
   - Lexical data are filtered to the standard ASJP 40-concept Swadesh list (`I`, `THOU`, `WE`, `ONE`, `TWO`, `PERSON`, `FISH`, `DOG`, `LOUSE`, `TREE`, `LEAF`, `SKIN`, `BLOOD`, `BONE`, `HORN (ANATOMY)`, `EAR`, `EYE`, `NOSE`, `TOOTH`, `TONGUE`, `KNEE`, `HAND`, `BREAST`, `LIVER`, `DRINK`, `SEE`, `HEAR`, `DIE`, `COME`, `SUN`, `STAR`, `WATER`, `STONE`, `FIRE`, `PATH`, `MOUNTAIN`, `NIGHT`, `FULL`, `NEW`, `NAME`).
   - Where an ASJP doculect lists multiple synonyms for a single concept (e.g., Swedish *en*/*ett*), the **first** listed form is retained (`values_fn = ~first(.x)`).
3. **Upstream Error Fix & ISO Harmonization**:
   - **Jamtlandic bug fix**: ASJP v21 misassigned `ISO639P3code = "swe"` to `JAMTLANDIC`; this entry was corrected to `jmk` (`Jamtlandic`) so it would not conflict with Standard Swedish (`swe`).
   - **Missing ISO matches**: Three Twitter `ISO6393` codes did not directly match ASJP's ISO codes and were mapped manually:
     - `LATVIAN` (`lvs` in ASJP) → `lav`
     - Serbo-Croatian (`hbs` in ASJP) → `srp`
     - `KANDAHAR_PASHTO` → `pus` (chosen over Peshawar Pashto due to higher 40-word list completeness: 35/40 concepts, 87.5%)
4. **Doculect / Variety Selection**:
   - When an ISO 639-3 code has multiple doculects in ASJP, selecting purely by word-list completeness would pick a non-standard dialect for at least four languages identified by us. Standard varieties were therefore selected explicitly:
     - `tur` → `TURKISH`
     - `cmn` → `MANDARIN`
     - `arb` → `STANDARD_ARABIC_2`
     - `nld` → `DUTCH`
   - For all remaining ISO codes with multiple doculects, the doculect with the highest 40-word completeness is kept, breaking ties by taking the first row (`slice_max(completeness, n = 1)` then `slice_head(n = 1)`).
   - Across the final 70 languages, **58** have 100% completeness (40/40 concepts), and **12** have partial coverage ranging from 72.5% (29/40, `SINHALA`) to 97.5% (39/40).
5. **ASJP Symbol Cleaning**:
   - Before computing string distances, ASJP diacritic and phoneme-combination markers are stripped via regex in `asjp_processing.R`:
     - `*` (nasalization) removed
     - `"` (glottalization) removed
     - `..$` (three-character co-articulation marker) removed
     - `.~` (two-character co-articulation marker) removed
6. **Pairwise Lexical Similarity Metric**:
   - For each concept $k$ present in both languages $L_i$ and $L_j$, normalized Levenshtein distance is computed as:
     $$\text{LDN}_k(w_{ik}, w_{jk}) = \frac{\text{Levenshtein}(w_{ik}, w_{jk})}{\max(|w_{ik}|, |w_{jk}|)}$$
   - Pairwise similarity is defined as $Z_{ij} = 1 - \overline{\text{LDN}}(L_i, L_j)$, averaging over all shared non-missing concepts (`na.rm = TRUE`). See Petroni & Serva (2010), and Essfors (2025) for details
  

---

## 5. Diversity Computation

**Script**: `dataset_creation/diversity_measures/generate_diversity_measures.R`

1. **Leinster–Cobbold Framework**:
   - Diversity is computed per `(country_code, year)` at three orders of sensitivity to rare vs. abundant languages: $q = 0$ (richness-oriented), $q = 1$ (Shannon-like), and $q = 2$ (Simpson-like, emphasizing dominant languages).
   - Both **naive** measures (identity similarity matrix: `richness`, `exp_shannon`, `inv_simpson`) and **lexical similarity-sensitive** measures (`div_q_0`, `div_q_1`, `div_q_2`, using the ASJP matrix $Z$) are exported.
2. **No Minimum Tweet Threshold**:
   - All country-years with `tot_tweets >= 1` are included in `diversity_measures.csv` without applying a sample-size cutoff. Downstream analyses that require stable diversity estimates should filter on `tot_tweets` as appropriate for their research question.

---

## 6. Known `v1` issues

The following issues are documented as-is in `v1` and will hopefully be adressed in `v1.1`:

1. **`or` → `gax` mapping**: In `data/processed/language_data.csv` and `data/final_dataset/language_data.csv`, Twitter tag `or` is mapped to `gax` (Borana-Arsi-Guji Oromo). This is an error and `or` should denote Odia/Oriya (`ori`). Users analyzing `or` should be aware of this mapping in `v1`.
2. **Uyghur (`ug` / `uig`) `aes = 6`**: `language_data.csv` records `aes = 6` (`extinct`) for Uyghur (`uigh1240`), inherited verbatim from Glottolog v5.2.1 (`Comment: Uyghur (uig-uig) = 9 (Dormant)`).
3. **Capitalization of `"latvian"`**: `language_name` for `lv` (`lav`) is stored in lowercase (`"latvian"`) in `language_data.csv`.
5. **Macroarea of `"English"`**: English is assigned to a macroarea composition in Glottolog as a results of its pluricentricity. This could be problematic in downstream analysis with a macroarea focus.
4. **Language identification**: Since we do not have access to the content of the tweets, all language labels rely on the language identification algorithm of twitter. Due to its limitations, some quite implausible language distributions are found, e.g., Estonian is widely used in Albania, which can be assumed to be due to an error in the language identification.

## Supporting References

1. Petroni, Filippo and Serva, Maurizio. “Measures of lexical distance between languages”. In: Physica A: Statistical Mechanics and its Applications 389, no. 11 (June 2010), pp. 2280–2283. ISSN: 0378-4371. DOI: 10.1016/j.physa.2010.02.004.
2. Essfors, H. (2025). Global linguistic diversity-adapting the leinster-cobbold framework from ecology for humanities research. Anthology of Computers and the Humanities, 3, 637-653.