# Jumia Smartphones Analysis

An end-to-end data project on 200 smartphone listings from Jumia Nigeria. I scraped the data with Octoparse, cleaned it in Excel and Power Query, and analysed it in Python to understand pricing, discounts and ratings.

**Tools:** Octoparse · Excel · Power Query · Python (pandas, matplotlib, scipy) · Jupyter Notebook

## Why I built this

I wanted to practise the full data workflow on real, messy data: collecting it, cleaning it, asking questions, and testing my answers with statistics. I picked smartphones because I have worked with phones for years as a repair technician, so I could judge whether the results made sense.

## Questions I asked

1. How are prices distributed, and are most phones budget or premium?
2. Which makers dominate the listings, and do their price ranges differ?
3. Do higher-priced phones get better ratings?
4. Do pricier phones get bigger discounts?
5. Are there outliers or errors that could distort the analysis?

## What I found

- **Prices are heavily skewed.** The median phone costs ₦190,020, but the mean is ₦391,148, because a few premium phones pull it up (skewness 2.94). Medians are the safer measure.
- **Two makers lead the listings.** Samsung (50) and iPhone (35) make up 42.5% of the 200 phones. The iPhone median price (₦830,000) is about 2.6 times the Samsung median (₦322,500), and the difference is statistically real (Mann-Whitney U, p < 0.001).
- **Pricier phones get smaller percentage discounts.** Spearman correlation between price and discount is −0.55.
- **Pricier phones tend to be rated higher** (Spearman 0.49, among the 158 rated phones).
- **21% of phones have no rating.** I left these blank, because 0 is not a valid rating.
- **19 price outliers** sit above ₦874,116, mostly iPhones and high-end Samsungs. I kept them because they are real products.

## Project steps

| Step | What I did | Where |
| --- | --- | --- |
| 1. Scraping | Collected 200 listings (13 columns) from Jumia's smartphones category with Octoparse | `reports/1_web_scraping_report.pdf` |
| 2. Cleaning | Converted text prices and counts to numbers, fixed negative values, removed a corrupted colour column, derived a maker column | Excel and Power Query |
| 3. Analysis | Checked data quality, summarised the data, charted it and tested five hypotheses | `notebooks/jumia_eda_short.ipynb` |
| 4. Reporting | Wrote up the method and findings | `reports/2_eda_report.pdf` |

## Data issues I handled

- Numbers stored as text, with ₦ symbols, commas, brackets and % signs.
- Negative review counts and discounts, caused by brackets and minus signs being read as negatives.
- A brand column that held the model name, so I derived a separate maker column.
- Missing ratings (42 phones) and one missing original price, left blank on purpose.

## Limitations

- The data is one snapshot from one website, so it does not represent the whole Nigerian phone market.
- 186 of the 200 listings carried a Black Friday deal badge when I scraped them, so prices are promotional and may differ from normal prices.
- RAM, storage and colour were not available as clean columns, so I could not test their effect on price.

## What I would do next

- Extract RAM and storage from the titles and test whether price rises with memory.
- Repeat the scrape on another date to compare sale and normal prices.
- Find out why Oppo and Vivo medians are so low.
- Add a visualization step that shows where the best deals are (planned).

## What I learned

- How a web page's repeating structure lets a scraper collect many rows at once.
- Why skewed data needs medians and non-parametric tests, not averages and t-tests.
- That cleaning decisions, such as leaving missing ratings blank, change the results, so they should be recorded.
- How to explain each step of an analysis in plain language.

## About me

I'm Nwachukwu Chinechelum Eucharia, a data analyst trained in Power BI, Power Query, SQL and DAX, with a background in physics and device repair. Connect with me on [LinkedIn](https://www.linkedin.com/in/chinechelum-nwachukwu-8301b9226).

*Data collected from Jumia Nigeria on 21st November, 2026. Product information is public and was used for learning purposes only.*
