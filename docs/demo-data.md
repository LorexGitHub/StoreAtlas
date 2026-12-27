# Demo data

What the reworked `synthetic/generate.py` produces. Decided in [What data does the demo generate?](https://github.com/LorexGitHub/StoreAtlas/issues/67). Not built yet.

## Companies

Both are fictional, sell in euros and use the same store numbers and receipt numbers, so that isolation between organizations is tested.

- **Main:** a home-and-living chain with 12 stores in German cities across several federal states, about 8 categories and about 60 products per POS source.
- **Small:** a stationery shop with 2 stores, using format A.

## POS formats

| Format | File | Differences | Main stores |
|---|---|---|---|
| A | CSV, `;`, Windows-1252, German dates and decimal commas | every optional field, including discount, VAT rate, till, line number and a currency column | 6 |
| B | CSV, `,`, UTF-8, ISO dates | returns in a separate column, no discount or VAT rate | 4 |
| C | `.xlsx`, German column names | no till, line number or category | 2 |

Format C has no category, so its products stay "Uncategorised" until assigned.

## Period and volume

- 26 complete weeks, Monday 2026-03-02 to Sunday 2026-08-30. Fixed dates.
- About 80 receipts per store per opening day, 2.5 lines per receipt, Monday to Saturday.
- About 375,000 lines for the main company, one file per POS source per week.
- The files are not committed. The generator is seeded and recreates them.

## Planted problems, latest week (24 to 30 August)

| Main store | What happens | Expected |
|---|---|---|
| 1 | revenue 35% down | sales alert: revenue |
| 2 | return rate 12% against a usual 3% | sales alert: returns |
| 3 | no receipts on two opening days | data gap, no revenue alert |
| 4 | 8% of its rows broken | data gap |
| 5 | revenue 40% up | unusual rise, not on the attention list |

The other main stores and both small stores are not on the attention list.

## Traps and history

- A public holiday in only one federal state and a planned one-week closure: no alert.
- One store 15% down: no alert.
- One store 30% down for one week in June, then recovered.
- One category falls about 3% a week over the last 10 weeks in all stores. No alert covers this; it is a question for the assistant.
- One week of the format C file is absent in July: a data gap for both its stores.

## Broken rows

About 0.5% of lines in ordinary weeks, rotating through: missing receipt number, unreadable date, missing product, unreadable amount, amount above quantity x unit price - discount, repeated line number (where the format has line numbers), and a currency other than euro (format A). Each has a known count. At most 2% of receipts become incomplete. Returns and discounts are valid rows.

## Demo imports

In a separate `demo_imports/` folder, outside the history, to upload live:

1. An exact copy of an earlier file: refused.
2. A correction with one changed amount and one receipt with fewer lines: warning.
3. A file with an unknown store number: assign or skip.
4. A file without a mapped column: the import stops.
5. The week 31 August to 6 September: clears one alert and raises a new one.

## Committed result set

All 26 weeks of gold totals, dimensions and rejected rows for both companies, compressed. Target under 2 MB (not measured). A script exports it from a real Databricks run; it is never computed locally.

## Known answers

The generator writes a committed answer file from its own clean data, not from the pipeline: expected sales alerts and data gaps, rejected counts, weekly revenue per store, and what each demo import changes. The result set and the answer file describe the state before any demo import. Alert tests and assistant evaluation read it.
