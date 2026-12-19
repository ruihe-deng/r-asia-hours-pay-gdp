# At what income level do Asian economies start working fewer hours?

A Quarto report in R. It looks at 27 Asian economies from 2015 to 2024 and asks two questions:

1. **Main question:** At what level of income do Asian economies start reducing working hours while they keep growing?
2. **Supporting question:** Are the poorer economies catching up with the richer ones in productivity and pay, and are they gaining free time too?

The full report is in [`asia_hours_pay_gdp.pdf`](asia_hours_pay_gdp.pdf).

## Data

| File | What it is | Source |
|---|---|---|
| `API_NY.GDP.PCAP.PP.KD_DS2_en_csv_v2_1629.csv` | GDP per capita (PPP, constant 2021 $) | World Bank WDI |
| `HOW_2EMP_SEX_NB_A-20261106T1356.csv` | Average weekly hours worked | ILOSTAT |
| `GDP_2HRW_NOC_NB_A-20261106T1359.csv` | Output per hour worked | ILOSTAT |
| `LAP_2GDP_NOC_RT_A-20261106T1359.csv` | Labour income share (% of GDP) | ILOSTAT |
| `asia_hours_pay_gdp_2015_2024.csv` | Cleaned and merged dataset (27 economies × 10 years = 270 rows) | Made by the report |

Pay per hour is not in the raw data. We work it out as output per hour × labour income share.

For the richer/poorer split we use the World Bank FY2017 income classification (based on 2015 GNI per capita). The richer group is Brunei, Japan, South Korea and Singapore. The other 23 economies are in the poorer group.

## What's in the report

- **Figure 1:** Change in weekly hours (2015 to 2024) against GDP per capita in 2015, in five income bands
- **Figure 2:** How six focus economies moved (India, China, Thailand, Japan, South Korea, Singapore)
- **Figure 3:** The productivity and pay gap between the poorer and richer groups
- **Figure 4:** Productivity growth vs free-time gain, with bubble size showing pay growth

## Main findings

- Working hours start to fall in the **$10,000 to $20,000** band (GDP per capita in 2015, PPP). Below $5,000 the working week got about 0.9 hours longer. Above $40,000 it got 2.2 hours shorter.
- Sri Lanka, Myanmar and Timor-Leste are left out of the band averages because of crisis, coup and oil-driven swings.
- Poorer economies are catching up in relative terms. The productivity gap fell from 81.0% to 78.6% and the pay gap from 81.0% to 79.4%. But the gap in dollars per hour got bigger.
- Getting richer did not always mean more free time. China had the biggest productivity growth, but South Korea had the biggest drop in hours.

## How to run it

You need R and [Quarto](https://quarto.org/). The report installs these packages if they are missing: `tidyverse`, `ggplot2`, `ggrepel`, `readr`, `svglite`.

```bash
git clone https://github.com/ruihe-deng/r-asia-hours-pay-gdp.git
cd r-asia-hours-pay-gdp
mkdir figures
quarto render asia_hours_pay_gdp.qmd
```

Make the `figures` folder first, because the report saves the plots there.

## Limitations

- We have no direct measure of free time, so we use the fall in weekly working hours instead.
- Some hours data is modelled by the ILO, not surveyed. Japan's hours are fully modelled and India's are modelled before 2020.
- The report shows patterns. It does not explain why some economies cut hours more than others (policy, work culture and job structure are out of scope).
