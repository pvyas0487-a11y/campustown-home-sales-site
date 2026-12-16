# College-Town Home Sales Explorer

An interactive report exploring recorded home sales around university campuses. The site combines ten data-driven questions with filters that let visitors examine sales by city, campus area, year, bedroom count, price, distance, and home features.

## Live site

[Open the College-Town Home Sales Explorer](https://pvyas0487-a11y.github.io/campustown-home-sales-site/)

## What the site answers

- City median sale prices and the difference between each city's mean and median.
- How applying the valid-price scope changes mean-price city rankings.
- Median price changes, days on market, and annual property-tax burden by campus area.
- City-level prices by bedroom count and days on market by price range.
- Monthly sales for a selected city and year.
- Median distance to campus for a selected campus, budget, and minimum bedroom count.

Visitors can also compare campus areas, select one or more cities on the map, sort and scroll through matching sales, and share their filter settings in the page URL.

## Data and methods

The site reads `data/college_town_home_sales.csv` and computes report results in the browser. Price-scoped questions use prices from $10,000 through $5,000,000 inclusive; questions that explicitly use all rows retain them. Days on market is contract date minus list date and requires both dates. Blank feature values are treated as unknown. City is city and state together, and `listing_id` identifies each sale, so repeated street addresses remain separate records.

The map plots each city at its median recorded latitude and longitude over simplified state boundaries. The source and citation are described in the site's Data and methods section.

## Tools

The analysis and site were developed with OpenAI Codex. The site uses HTML, CSS, and JavaScript and is published with GitHub Actions and GitHub Pages. No charting framework is required; charts are rendered from the CSV data in the page.

## Dataset citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
