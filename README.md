# AI Beyond Adoption

[Explore the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/priya.mihir.kachhia/viz/AI_Beyond_Adoption/AIBeyondAdoption)

[![AI Beyond Adoption Dashboard](Images/AI_Beyond_Adoption.png)](https://public.tableau.com/app/profile/priya.mihir.kachhia/viz/AI_Beyond_Adoption/AIBeyondAdoption)

**Do people use Claude more for automation in places where Claude usage is more intensive?** In October 2026, the pattern ran in the opposite direction. Across 118 countries and territories, higher usage intensity tended to coincide with a lower share of automated interactions (Spearman’s ρ = −0.52).

## What the dashboard shows

Claude.ai interactions were almost evenly split between **automation (50.84%)** and **augmentation (49.16%)** globally. The mix varied across countries.

| October 2026 | Usage index | Automation rate | Gap from global rate |
| --- | ---: | ---: | ---: |
| Namibia | 0.53× | 58.23% | +7.39 pp |
| India | 0.27× | 53.16% | +2.32 pp |
| United States | 3.25× | 52.02% | +1.18 pp |
| Singapore | 5.85× | 48.46% | −2.38 pp |
| South Korea | 4.06× | 44.33% | −6.51 pp |

The usage index compares each country’s share of Claude usage with its share of the working-age population. A value of 1× means those shares match. Gaps are measured in percentage points (pp).

## Try it in Tableau

1. Select **Singapore** on the map. Its point sits far to the right of the 1× line and below the global automation rate. The global KPIs stay visible for comparison.
2. Use **Select Countries** to compare India and the United States. In October, coursework accounted for 21.0% of usage in India and 12.3% in the United States.
3. Switch **Select Metric** from automation to augmentation to explore monthly changes from April 2024 through October 2026.
4. Scroll to the benchmark chart to compare the five highest and five lowest automation rates against the same global baseline.

## Data and interpretation

The [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex) provides the Claude.ai data. Automation covers tasks delegated to Claude. Augmentation covers collaborative interactions such as refining ideas and checking work.

These results describe Claude.ai interactions. They cannot establish how widely people in a country use AI or whether higher usage causes a change in automation.

[Read the analysis and calculation notes](ANALYSIS.md)

**Priya Mihir Kachhia** · Tableau Public · Python and pandas for data preparation
