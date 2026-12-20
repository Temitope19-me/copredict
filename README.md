# CoPredict

**Who is at risk for co-occurring mental illness and substance use disorder in the United States?**

CoPredict is a free, public website that turns the National Survey on Drug Use and Health (NSDUH) into plain-language national estimates anyone can use. No account, no software and no tracking.

## What the site shows

- **Explore by group:** how common each condition is among U.S. adults by age, sex, race and ethnicity, rural or urban area, insurance, income, education, military service and arrest in the past year.
- **Treatment gaps:** the share of adults with a condition who received no treatment for it.
- **Profile builder:** the estimated chance of each condition for adults with a chosen set of characteristics.
- **2024 vs 2025:** change between years for the measures SAMHSA kept the same.
- **Live CDC:** the newest national provisional overdose death counts, loaded from the CDC each visit.
- **Click any chart** to see its exact numbers.

Conditions covered: any mental illness, serious mental illness, substance use disorder, opioid use disorder, co-occurring mental illness and substance use disorder, and serious suicidal thoughts, plans and attempts.

## Data and methods

- Source: SAMHSA, National Survey on Drug Use and Health, 2025 public use file (41,588 adults), with the 2024 file for year-to-year comparison.
- Estimates use the survey analysis weight (ANALWT2_C). 95% confidence intervals use Taylor-series linearization with the survey strata (VESTR_C) and replicates (VEREP).
- Estimates based on fewer than 50 respondents, or with a relative standard error above 50%, are not shown.
- Profile estimates come from survey-weighted logistic regression models.

Full details are on the site's Methods & data page.

## Files

- `index.html`: the complete website (one file, all data included).
- `national_estimates_by_group.csv`: every estimate shown on the site.
- `change_2024_2025_comparable_measures.csv`: the 2024 vs 2025 comparison.
- `hero.jpg`: home-page background photo by Tima Miroshnichenko on Pexels (free to use under the Pexels license).

## Accessibility

Built to WCAG 2.1 AA: keyboard and screen-reader friendly, a data table under every chart, readable on phones, no cookies or tracking.

## Companion site

[Bluegrass Beacon](https://bluegrassbeacon.org): overdose, suicide and mental distress across Kentucky's 120 counties.

## Creator

Ruth Temitope Abioye. Free to use with citation.

Live site: https://copredict.org

**Crisis support:** call or text 988 (Suicide & Crisis Lifeline). SAMHSA National Helpline: 1-800-662-4357.
