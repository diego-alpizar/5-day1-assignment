# Melbourne House Prices: Data Cleaning and EDA

**Team:** Breno Sader, Diego Alpizar, Sindhuja Davuluri, Soumyajyoti Datta

**Course:** AI Methods I - Day 1: Data cleaning and EDA (IAAC MaAI 2026/27)

## Use case

This analysis explores historical Melbourne property sales to help prospective buyers and local planners compare prices across suburbs and property types. It asks how prices vary by location and property characteristics, and whether distance to the CBD is associated with price in the same way for houses and units. The results are descriptive and do not estimate current market value or causal effects.

## Dataset

| Field | Details |
|---|---|
| Name | Melbourne Housing Market (full dataset) |
| Source | [Kaggle: anthonypino/Melbourne Housing Market](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market) |
| Origin | Historical Melbourne property sale/listing records scraped from publicly available Domain.com.au results |
| Observation | One recorded residential property sale/listing record |
| Raw size | 34,857 rows x 21 columns |
| Cleaned output | 12,078 rows x 28 columns |
| Period | February 2016 to March 2018 |
| Licence | Kaggle lists the dataset as CC BY-NC-SA 4.0. This licence applies to the dataset and adaptations. Repository code is MIT licensed; see [LICENSE](LICENSE). |

The notebook downloads the raw dataset from Kaggle through KaggleHub when the local raw CSV is absent. It commits only the small cleaned output at `data/melbourne_house_prices_clean.csv`; raw data is not committed. KaggleHub may require Kaggle credentials, depending on access settings.

## Repository structure

```text
.
|-- data/
|   `-- melbourne_house_prices_clean.csv  # cleaned dataset for reuse
|-- figures/                              # exported EDA plots
|-- notebook/
|   `-- data_cleaning_and_EDA.ipynb        # executed cleaning and EDA notebook
|-- .gitignore
|-- LICENSE
|-- README.md
`-- requirements.txt
```

## How to run

Use Python 3.11 from the repository root:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook notebook/data_cleaning_and_EDA.ipynb
```

Run all cells from top to bottom. The notebook prints the direct Kaggle source link, downloads the raw CSV if needed, writes the cleaned CSV to `data/`, and exports plots to `figures/`.

## Data quality summary

| Check | Finding | Action |
|---|---|---|
| Duplicates | 1 exact duplicate in 34,857 source rows | Removed before cleaning |
| Missing Price | 7,610 source rows | Removed; price is the EDA target |
| Missing YearBuilt | 15,163 of the 27,247 rows remaining after Price removal | Rows without a build year removed; this substantially reduces the priced sample |
| BuildingArea | 60.58% missing | Dropped rather than imputed from Landsize, which measures a different thing |
| Car | 196 missing values after row filtering | Filled with the median (2 spaces) |
| Landsize | 1,463 missing values in the cleaned output | Left missing; not inferred from BuildingArea |
| Types and labels | Date stored as text; Postcode is an identifier; coordinate names misspelled | Parsed dates as day/month/year, treated Postcode as text, renamed coordinates |
| Implausible values and outliers | 6 records outside stated plausibility rules; extreme Landsize values | Removed the 6 records and capped selected feature outliers by the IQR rule |

The result contains 12,078 rows and 28 columns. It has no missing Price, YearBuilt, or Car values, but retains missing Landsize. Excluding sales with missing YearBuilt may bias the final sample toward records with more complete property histories; capping extremes compresses the upper tail.

## Key findings

- **Prices differ substantially by suburb.** Among suburbs with at least 20 recorded sales, median sale prices range from AUD 410,000 in Melton to AUD 2,375,000 in Canterbury. These are unadjusted comparisons and partly reflect differences in property mix.

  ![Sale price distributions in the most and least expensive suburbs](figures/10_bivariate_price_by_suburb.png)

- **Room count is more closely associated with price than land size in the filtered comparison.** Spearman rho is 0.51 for rooms and 0.16 for positive land sizes up to 1,250 square metres. Location and property type may contribute to both patterns.

  ![Sale price compared with land size and number of rooms](figures/12_bivariate_price_vs_land_and_rooms.png)

- **The distance-price association differs by property type.** Spearman rho is -0.52 for houses, -0.02 for units, and -0.13 for townhouses. Distance is associated with lower house prices in this sample, while units show almost no monotonic association. This is descriptive, not an isolated distance effect.

  ![Median sale price by distance to the Melbourne CBD for houses and units](figures/18_bivariate_distance_by_type.png)

- **The cleaned sample is incomplete by construction.** More than half of the source rows lack Price or YearBuilt, so the analysis represents a smaller, selected subset of recorded sales.

  ![Missing-value percentages in the source columns](figures/01_missing_values.png)

## Limitations

The dataset is historical and is not a current market benchmark. Scraping coverage and missingness may be non-random. Dropping records without YearBuilt and capping extreme land sizes alter the population represented. Prices are not inflation-adjusted. Distance correlations are unadjusted associations; suburb, property size, and sale date may confound them. The analysis does not quantify uncertainty.

## AI usage disclosure

| Prompt | Disclosure |
|---|---|
| Tools | ChatGPT/Codex agent, which edited files and ran notebook code |
| Why | To address the recorded cleanup feedback, improve reproducibility, document the analysis, and compare distance relationships by property type |
| Where | README text, the Kaggle import cell, duplicate handling, the distance analysis and figure, and notebook organization |
| How | The agent reviewed the submission checklist and feedback, edited the files, and executed the notebook. |

**Lessons learned:** Notebook outputs can become stale when source cells change. Re-run the full notebook after edits and compare displayed results with the saved dataset.

## Licence

Repository code and documentation are licensed under the MIT License in [LICENSE](LICENSE). The dataset and adaptations remain subject to Kaggle's CC BY-NC-SA 4.0 terms.
