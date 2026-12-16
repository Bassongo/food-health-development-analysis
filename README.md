# Food, Health and Development Across the World (2022)

Multivariate analysis of 143 countries and 37 indicators, quantifying how the composition of a
country's food supply relates to its level of development and the health of its population.

## Overview

Two public datasets are joined on the ISO country code: health and development indicators from
the World Bank, and food supply quantities from the FAO. The analysis is descriptive: it
measures associations on cross-sectional data and claims no causal relationship.

**Key finding:** a single dimension, the level of development, accounts for **43.8 %** of what
separates the 143 countries, and diet loads on it as strongly as health does (**RV coefficient
of 0.70**). A second dimension, independent of income, separates dietary styles: rice,
vegetables and fish on one side, alcohol, millet, sorghum and animal fats on the other.

![Three country profiles on the world map](figures/carte_trois_profils.png)

Clustering splits the 143 countries into three dietary profiles. The colour comes neither from
the region nor from the income group: it comes from the classification built on the 37
variables.

## Key Results

### Structure of the data

| Result | Value |
|---|---|
| Variance carried by axis 1 (normed PCA) | 43.8 % |
| Variance carried by the first two axes | 50.6 % |
| RV coefficient, health block vs food block | 0.70 |
| Group coordinates on axis 1 (health / food) | 0.950 / 0.946 |
| Food share of the contribution to axis 2 | 56.8 % |

### Three country profiles

| Profile | Countries | Diet | Health and income |
|---|---|---|---|
| Cereal-based | 37 | Cereals, roots and tubers | Highest mortality, highest fertility |
| Transition | 63 | Mixed, rising sugars and oils | Intermediate on every indicator |
| Animal-based | 43 | Meat, milk, eggs | Highest life expectancy, highest GDP per capita |

| Association | Cramér's V |
|---|---|
| Profile vs World Bank income group | 0.75 |
| Profile vs world region | 0.70 |

The typology follows the income gradient without reducing to it: countries whose diet
contradicts their income level, Mongolia and Sri Lanka first among them, are identified by name.

![Correlation circle of the first factorial plane](figures/cercle_correlations.png)

On the first axis, life expectancy and GDP per capita stand against fertility and infant
mortality, and the food variables line up along the same divide. Both families of measurements
load on a single axis, which is the central result of the work.

![Average profile of the three clusters](figures/profils_classes.png)

## Method

| Step | Method | Why |
|---|---|---|
| Exploratory analysis | Univariate and bivariate statistics, correlation matrix | 666 variable pairs: too many to read one by one |
| Dimension reduction | Normed PCA on the 37 quantitative variables | Heterogeneous units, strong redundancy |
| Balancing two blocks | Multiple Factor Analysis, 17 vs 20 variables | Measure the agreement between health and diet rather than let the larger block dominate |
| Typology | Hierarchical clustering (Ward) on the MFA coordinates, consolidated by k-means | Move from a position on two axes to a group membership |
| Validation | Correspondence Analysis of profile by region, Cramér's V | Test whether the clusters are continents in disguise |

Three robustness checks back the results: calories against shares of the ration, log transform
of the most skewed variables, and removal of the seven countries farthest from the origin. In
all three cases the correlation between positions before and after exceeds 0.997.

## Dataset

| | |
|---|---|
| Units | 143 countries, year 2022 |
| Variables | 41 columns: 2 identifiers, 2 contextual categorical variables, 17 health and development indicators, 20 food supply items |
| Sources | World Bank, *World Development Indicators*. FAO, *Food Balances* |
| Source licence | Creative Commons Attribution 4.0 |
| Join key | ISO 3166-1 alpha-3 country code |

Full labels, units and primary sources for all 41 columns are in `data/data_dictionary.md`.

Two caveats carried through the reports. FAO balances measure availability at the distribution
stage, not consumption: household losses and waste are not deducted. And two indicators out of
seventeen are not from 2022 for lack of publication: premature mortality from non-communicable
disease is from 2021, anaemia in women from 2019.

## Tech Stack

- **Analysis:** R, FactoMineR, factoextra
- **Data handling:** dplyr, tidyr
- **Graphics:** ggplot2, ggrepel, corrplot, maps
- **Reporting:** Quarto, knitr, kableExtra, LaTeX
- **Versioning:** Git, feature branches and merge requests

## Quick Start

```
git clone https://github.com/Bassongo/food-health-development-analysis.git
cd food-health-development-analysis
```

```r
install.packages(c("dplyr", "tidyr", "ggplot2", "FactoMineR", "factoextra",
                   "ggrepel", "knitr", "kableExtra", "maps", "corrplot"))
```

```
quarto render                             # both reports
quarto render reports/final_report.qmd    # a single report
```

PDF files are written to `deliverables/`. Requirements: R, Quarto, a full LaTeX distribution,
and the Inter font (free, Google Fonts). Without Inter installed, the final report fails to
compile: it is the only dependency not held in the repository.

Three things are handled by the repository itself. `_quarto.yml` runs R code from the project
root, which makes the path `data/countries_2022.csv` valid everywhere. `.Rprofile` forces a
UTF-8 locale, without which accented characters come out as `<U+00E9>` in the PDF, and fixes the
random seed, so two successive renders produce exactly the same output.

## Project Structure

```
├── data/
│   ├── countries_2022.csv        working dataset, 143 rows and 41 columns
│   └── data_dictionary.md        label, unit and source of the 41 columns
├── reports/
│   ├── final_report.qmd          submitted report, source
│   ├── technical_report.qmd      technical report, source with the code
│   └── resources/                title page assets
├── deliverables/
│   ├── final_report.pdf          submitted report, 17 pages
│   └── technical_report.pdf      technical report, 36 pages
├── figures/                      the three figures shown in this README
├── archive/
│   └── project_proposal.pdf      project proposal, September 2026
├── _quarto.yml
└── .Rprofile
```

Both reports rest on the same data and the same computations. The submitted report presents the
results for a non-specialist reader, with every technical term defined and repeated in a
glossary. The technical report shows the code, the contribution tables, the test values and the
robustness checks. **Both reports are written in French**, as the academic deliverable required.

## Limitations & Future Work

- The 143 countries retained are those holding all 37 indicators: the selection mostly drops
  low-income countries, down to 14 against 50 high-income ones.
- Values are national averages. No conclusion about individuals can be drawn from them, which
  would be an ecological fallacy.
- Neighbouring countries share climate, crops and history: their situations are not independent
  observations, which none of the methods used accounts for.
- Next steps: follow the same countries over fifteen to twenty years to separate trajectories
  from positions, go below the national level where household surveys exist, and explain the
  second dietary dimension by crossing it with climate, religion or arable land.

## Team

Academic project, Data Analysis and Visualisation, MSc SEP, University of Reims
Champagne-Ardenne, 2026. Supervisor: Philippe Regnault.

| Name | Role |
|---|---|
| Humberta Ornella Abalo | Data Analyst |
| Marc Mare | Data Analyst |
| Aissata Soumare | Data Analyst |

Work was split across individual branches and merged into `main` through merge requests. The
breakdown of contributions is visible in the history.

## Author

Marc Mare, [GitHub](https://github.com/Bassongo). ENSAE Dakar, MSc SEP, University of Reims (2026).

## License

MIT License for the code, see [LICENSE](LICENSE). Reports, figures and the dataset are released
under Creative Commons Attribution 4.0, in line with the two public sources they derive from.
The University of Reims logos in `reports/resources/` remain the property of their holders.
