# marketing_compaign_dashboard
# Marketing Campaign Dashboard — Bank Telemarketing

A single-screen Tableau dashboard analysing 45,211 outbound telemarketing contacts from a Portuguese retail bank (May 2008 – Nov 2010), built to answer one question: where should the next campaign's effort go?

## Data

- Source: UCI Machine Learning Repository, Bank Marketing dataset (Moro, Cortez and Rita, 2014).
- Size: 45,211 contacts, 21 original fields, 23 columns after cleaning.
- Cleaning: corrected data types, standardised categories, added a sortable month field, an attempt bucket, and two helper columns.

Note on scope: this is a direct-marketing dataset of phone contacts, so the metrics are contacts and conversion rate. There is no spend, impression or click data in it, so no ROI, CPA or CTR is reported.

## What the dashboard shows

KPI cards: 45,211 contacts · 5,289 conversions · 11.7% conversion rate · best channel cellular at 14.9% · warm-lead lift 5.5x

Views: contacts by month against conversion rate, conversion rate by channel, conversion rate by number of attempts, outcome of the previous campaign, and conversion by job, age band and education.

## Key findings

1. Attribution is the biggest lever. 28.8% of contacts (13,020) have no channel recorded and convert at 4.1%, against 14.9% on cellular. At the cellular rate those contacts would have produced roughly 1,400 more conversions, about 27% more.
2. Effort past the third attempt is wasted. First-contact calls convert at 14.6%. Calls beyond the third attempt make up 21.3% of all activity and convert at 7.4%.
3. Re-contact previous buyers first. Customers with a successful previous campaign convert at 64.7% on 1,511 contacts and produce 18.5% of all conversions, while 81.7% of the base has no previous outcome on record.
4. Shift volume into the strong months. March, September, October and December convert at 46.8% but carry only 4.4% of contacts. May alone carries 30.4% of contacts at 6.7%.

## Tools

Tableau Public for the dashboard, Python and pandas for the cleaning.

## Files

- Marketing_Dashboard.twbx — the packaged workbook, with the data extract inside
- Bank_Marketing_Clean.xlsx — cleaned data

## Limitations

- These are recorded outcomes of past campaigns, not a controlled experiment, so the findings are associations rather than proven causes.
- "Unknown" channel is a recording gap, not a real channel.
- Job and age segments overlap, so a contact can appear in more than one segment view.
