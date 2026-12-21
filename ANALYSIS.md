# AI Beyond Adoption · Analysis notes

[Open the dashboard](https://public.tableau.com/app/profile/priya.mihir.kachhia/viz/AI_Beyond_Adoption/AIBeyondAdoption)

## Why compare intensity and automation?

A large country can account for a high share of all Claude activity while ranking lower on usage relative to population. In October 2026, the United States accounted for 17.34% of usage and had an index of 3.25×. Singapore accounted for 0.64% and had an index of 5.85×. The index makes it possible to compare intensity across countries of different sizes.

## Preparing the data
The analysis uses [claude_global_usage_2024_2026.csv](Data/claude_global_usage_2024_2026.csv), a country-by-month dataset prepared from the [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex).

- Retain country records and match each month to the global automation rate from the global record. Exclude global records from country counts.
- Convert percentage fields to decimal shares and keep the usage index as a multiple.
- Check that each ISO3 country code and month occurs once. The table has 3,553 records across 127 countries and territories over 31 months. Only 86 have all 31 months. Treat missing months as unavailable.
- Use October 2026 for the snapshot views and all available months for the trend chart. The snapshot contains 118 geographies.

## Reproducing the results

| Measure | Calculation |
| --- | --- |
| Global automation | Use the source’s October global value of 0.5084. Averaging the repeated global field returns this same value. |
| Global augmentation | Subtract 0.5084 from 1 to get 49.16%. |
| Gap in percentage points | Multiply the country automation share minus the global share by 100. Namibia’s gap is (0.5823 − 0.5084) × 100 = +7.39. |
| Spearman’s ρ | Rank each October series in ascending order with average ranks for ties. Calculate the Pearson correlation of the paired ranks, giving each geography equal weight. |

Run the following validation using Python and pandas from the repository root directory.

```python
import pandas as pd

data = pd.read_csv("Data/claude_global_usage_2024_2026.csv")
assert not data.duplicated(["ISO3", "Month"]).any()
october = data.loc[data["Month"] == "2026-10-01"]
pair = october[["Usage Index", "Automation"]].dropna()
assert len(pair) == 118
ranks = pair.rank(method="average")
print(round(ranks.iloc[:, 0].corr(ranks.iloc[:, 1]), 6))  # -0.524111
print(pair.groupby(october["Usage Group"])["Automation"].median() * 100)
```

## Reading the pattern

The median automation rate was **50.07% above population parity** and **52.68% below parity**, a difference of 2.61 percentage points. The US is a useful exception to the overall pattern. Its usage index and automation rate both exceeded their respective benchmarks.

The correlation compares geographies in one month. It cannot tell us how an individual’s behavior changes over time. Coverage varies by month, and rankings for countries with little recorded activity warrant caution. Namibia, for example, accounted for 0.02% of October usage.
