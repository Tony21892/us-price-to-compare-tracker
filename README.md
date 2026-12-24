# US Price-to-Compare Tracker

An open dataset of **utility default supply rates — the "price to compare"** — for
deregulated US electricity markets: the rate a business pays when it has never
shopped for a supplier, and the benchmark every competitive offer is measured
against.

Maintained by [Energy Deregulator LLC](https://energyderegulator.com), a
commercial energy brokerage. The same data powers the
[price-to-compare pages](https://energyderegulator.com/price-to-compare) on our
website.

## What's inside

| File | Contents |
| --- | --- |
| `data/price-to-compare.csv` | One row per utility: state, utility, price to compare, effective period, official source, verified date |
| `data/price-to-compare.json` | The same data in structured form, including each state's source note |

Coverage: **56 utilities across 13 states**, verified **December 12, 2026**.

## Method

Every rate is taken from the official source named in the data — a state
commission or utility-choice programme (for example Plug In Illinois, the
Pennsylvania PUC's PA Power Switch, and the Connecticut OCC's Energize CT rate
board). Rates are supply-only and exclude delivery charges, which stay with the
utility either way. Where a commission publishes a blended or tiered rate, the
dataset records it exactly as published, with the tiering in the rate text.

Texas, Michigan and Virginia publish no comparable default benchmark; the JSON
file records why, state by state.

## Updates

Rates reset on each utility's own cycle (monthly to semi-annually). This dataset
is refreshed as new periods are published; the `verified_date` column always
says when a row was last checked against its source.

## Using this data

Free to use with attribution. If you cite it, please link to
https://energyderegulator.com/price-to-compare — that page always carries the
current verified figures and explains what the price to compare means for a
business bill.

## About the maintainer

Energy Deregulator LLC is a licensed energy brokerage helping businesses in
deregulated markets compare electricity and natural gas supply contracts
against the utility default. If your business is still on a default rate, a
free bill review is the fastest way to see what the market would charge instead:
https://energyderegulator.com
