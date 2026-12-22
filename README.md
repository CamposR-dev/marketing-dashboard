# Cross-channel marketing dashboard

An executive summary of marketing performance across Programmatic, Paid Search, Paid Social and Organic. It recreates a reference screenshot. All data is fictional.

**[Open the live dashboard in Data Studio](https://datastudio.google.com/reporting/8d425b43-cca8-429f-9bed-262badccf09d/page/JZuFG?hl=en)** (formerly Looker Studio)

## What it includes

- Eight KPI cards with sparklines and the change against the previous period
- Performance tables by channel, data source and campaign
- A chart of monthly spend by channel for 2023
- Filters for data source, channel, campaign, ad set and dates

## How to use it

- Click a table row to filter the whole page, and click it again to clear.
- To see cost per conversion, hover over **Data Source Performance**, open the optional metrics icon and select **CPA**.

## Main finding

In Q1 2023, paid spend rose 0.9% but paid conversions fell 2.5%. LinkedIn is part of the reason: it launched at $174 per conversion and took 26% of Paid Social spend for 8% of its conversions.

## How the data was made

Each channel gets a monthly budget, split by campaign, ad set and day. Spend becomes impressions through CPM, impressions become clicks through CTR, and clicks become conversions through conversion rate. Weekends are quieter, values vary at random, and several campaigns launch mid-period. A fixed seed makes the data repeatable.

## Files

| File | Contents |
| --- | --- |
| `marketing_dummy_data.csv` | The data behind the dashboard: 28,510 rows by day and ad set, 2022 to 2023 |
| `index.html` | A web version of the dashboard, including the data generator. Open it in a browser; there is nothing to install |

## Built with

Data Studio, HTML and plain JavaScript, with the help of Claude.
