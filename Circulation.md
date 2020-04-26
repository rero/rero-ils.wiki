# State chart

The circulation module follows 2 state charts: Item state chart and Loan state chart. See below.

## Item state chart

- [[PDF format|https://github.com/rero/rero-ils/blob/master/doc/circulation_statechart/circulation_item_statechart.pdf]]
- [[the sources (graffle)|https://github.com/rero/rero-ils/blob/master/doc/circulation_statechart/circulation_item_statechart.graffle]]

## Loan state chart

- [[PDF format|https://github.com/rero/rero-ils/blob/master/doc/circulation_statechart/circulation_loan_statechart.pdf]]
- [[the sources (graffle)|https://github.com/rero/rero-ils/blob/master/doc/circulation_statechart/circulation_loan_statechart.graffle]]

# Implementation

It is implemented:

- into the `Class Item()` of `reroils-data/reroils_data/items/api.py` for the back end.
- into the `item.ts` file of the `reroils-circulation-ui` module for the front end.

# Data

You can generate a schema of circulation policies as explained here: https://forge.o9.re/ODT/rero-ils-graphs/src/branch/master/by_json

It looks like:

![](https://framapic.org/QxE6G5vjmHMa/xWmXbcftw2EM)