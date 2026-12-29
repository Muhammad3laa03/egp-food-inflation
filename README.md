# The Egyptian pound and food prices

How fast does a move in the pound reach food prices in Egypt, and how large is the effect?

*نسخة عربية من هذا الملف: [README-egp-ar.md](README-egp-ar.md)*

I take the Central Bank of Egypt's daily USD/EGP market rate and its monthly urban consumer price index, align them month by month, and compare the year-on-year change in each. Everything below is computed from the two downloaded files, and `egp_food_inflation.ipynb` reproduces every number and both charts.

## Data

| Series | Source | Downloaded | Covers |
| --- | --- | --- | --- |
| USD/EGP, daily weighted-average market rate | [CBE, market exchange rates](https://www.cbe.org.eg/en/markets/foreign-exchange/foreign-exchange-historical-data) | 20 December 2026 | 2 Jan 2014 to 20 Dec 2026, 3,169 rows |
| Urban CPI index, all items and food and non-alcoholic beverages | [CBE monthly CPI workbook](https://www.cbe.org.eg/-/media/project/cbe/listing/time-series/inflation/cpi/cpi--monthly_.xls), CAPMAS figures republished by the CBE | 20 December 2026 | 21 fiscal-year sheets, July 2005 to June 2026 |

Both series come from the same institution, so the definitions match. The raw files are not in the repository; download them into `data/` before running.

## How to run

```
pip install pandas xlrd matplotlib
jupyter notebook egp_food_inflation.ipynb
```

## Cleaning and alignment

- **Base year.** The CPI workbook is split into fiscal years running July to June, and the index changes base in July 2019. A year-on-year change can only be computed inside one base, so I use the seven sheets from 2019-2020 onward and ignore the older ones.
- **Month labels.** The workbook mixes full month names with abbreviations (`March 2025` next to `Sept. 2025`), so month labels are parsed by hand rather than with a fixed date format.
- **Empty column.** One column has no month name and a value of zero: dropped.
- **Non-numeric value.** One value in the index column is text: dropped.
- **Duplicate dates.** Four dates appear twice in the FX file with slightly different rates: the first row for each date is kept.
- **Incomplete month.** The FX file ends on 20 December 2026, so December 2026 is excluded from monthly comparisons.
- **Missing months.** Months with no published CPI are left empty and never carried forward.

Result: 82 monthly index readings, and after the twelve months consumed by the year-on-year step, **70 months of analysis from July 2020 to April 2026**. The CPI index ends in April 2026 while the FX series runs to December 2026, so the analysis stops at the last month both series share.

## What the data says

![USD/EGP and food inflation, year-on-year change](fx_vs_food2.png)

**On a yearly view, the pound and food prices move together.** The correlation between the year-on-year change in USD/EGP and year-on-year food inflation is **0.75 at zero lag, 0.75 at one month and 0.73 at two**. The gap between zero and one month is too small to call a lag, so I do not claim one.

**Month to month, the link is much weaker.** The correlation between the two monthly changes is **0.21**. Most of the 0.75 comes from a shared trend, not from food prices responding to the pound within weeks.

**The base effect breaks the simple story.** Food inflation peaked at **73.6% in September 2023** and fell to **6.6% by March 2025**, while USD/EGP was still up **47% year on year in March 2024**. Prices had already adjusted, so the annual rate fell even though the level stayed high. That is why a single correlation number misleads.

**Latest reading.** Food inflation was **6.7% in April 2026** and headline inflation **14.9%** in the same month, the last month the index covers.

![Tobacco, transport and the pound](tobacco_transport.png)

## What I would check next

- Whether the relationship holds month to month once the two devaluation years are excluded, or whether it is entirely a long-run trend.
- Whether imported food lines (oils, wheat, dairy) respond faster than fresh produce, which is priced more locally.
- Whether the 2024 gap between a weaker pound and falling food inflation closes in 2026, now that the base effect has passed.

## Limits

- The window is July 2020 to April 2026. It contains three devaluations: enough to describe the relationship, not enough to pin down a precise lag.
- Correlation is not causation. Both series are also driven by global commodity prices, subsidies, transport costs and the base effect above.
- The CPI has no separate line for petroleum products, so transport is used as the closest available proxy.
- The CPI index lags the monthly inflation release: it ends in April 2026.

## Source note

Central Bank of Egypt, market exchange rates and the monthly CPI workbook (CAPMAS figures). Both downloaded 20 December 2026.
