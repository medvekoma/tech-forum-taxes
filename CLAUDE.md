# Tax Calculation Reporting

Default instructions for calculating and declaring yearly taxes.

## Tax Rates

Rates are stored in `rates.json` at the repo root; a `<year>/rates.json` overrides any subset of keys for that year.

Keys:
- `taxable_income_factor_work` — applied to share acquisitions through the employer, like ESPP
- `taxable_income_factor_sale` — applied to SALE income (always 1.00 unless overridden)
- `szja_rate` — income tax, all transaction types
- `szocho_rate` — social contribution tax, share acquisitions through employer only


## Yearly Report Orchestration

When asked to generate a yearly report for `<year>`, run the following workflow:

### Step 1 – Extract

Read each image in `<year>/.data/input/shares/`. For each distinct transaction record found in the image, create one JSON file in `<year>/.data/output/shares/` following the schema below.

```json
{
  "transaction_type": "ESPP|SALE",
  "transaction_date": "YYYY-MM-DD",
  "shares": 0.0,
  "share_price_cost": null,  // ESPP: purchase price; SALE: cost basis per share; leave null if not applicable
  "share_price_fmv": 0.0,    // ESPP: FMV on purchase date; SALE: execution price per share
  "total_fees": null,        // Optional, if applicable
  "currency": "USD",         // Currency of the transaction, use USD if not specified
  "mnb_rate": null,
  "mnb_rate_date": null
}
```

* **SALE extraction note:** The broker document shows a "Cost Basis (USD)" column — this is a **per-share** value. 
Use it directly as `share_price_cost`. Do not divide by the number of shares. 
The value may exceed the execution price for older grants, resulting in a capital loss.

**Extraction files**
- If an image contains a single transaction: save as `<filename>.json`
- If an image contains multiple transactions: save as `<filename>-1.json`, `<filename>-2.json`, etc. — one file per record, in document order
- Never consolidate records, even if they share the same date and share price

### Step 2 – Augment

For each JSON in `<year>/.data/output/shares/`, call the MNB rate tool with the `transaction_date`. 
Set `mnb_rate` and `mnb_rate_date` in the file. Update the file in place.

All income must be converted to HUF using the official MNB (Magyar Nemzeti Bank) exchange rate on the transaction date.
Always call the tool with the specified date — it handles weekends and holidays internally.

### Step 3 – Calculate

Ensure `scripts/calculate_shares.py` is up to date with the tax rules in this file, then run:

```
python scripts/calculate_shares.py <year>
```

The script reads all JSON files from `<year>/.data/output/shares/` and writes `<year>/.data/output/calculations-shares-<year>.csv`.
The script is the single source of truth for all tax calculations. Keep it in sync with the tax rules in this file whenever rules change.

**Input:** `<year>/.data/output/shares/*.json`
**Output:** `<year>/.data/output/calculations-shares-<year>.csv`

CSV columns should combine the fields in the JSON schema + the derived fields below:

| Derived Field | Formula |
|---|---|
| `cost_basis` | `share_price_cost × shares` (null if `share_price_cost` is null) |
| `gross_proceeds` | `share_price_fmv × shares` |
| `gross_income` | `gross_proceeds − (total_fees or 0) − (cost_basis or 0)` |
| `taxable_income_factor` | see Tax Rates |
| `taxable_income` | `gross_income × taxable_income_factor` |
| `taxable_income_huf` | `round(taxable_income × mnb_rate, 2)` |
| `szja_percentage` | see Tax Rates |
| `szja` | `round(taxable_income_huf × szja_percentage, 2)` — see sale aggregation below |
| `szocho_percentage` | see Tax Rates |
| `szocho` | `round(taxable_income_huf × szocho_percentage, 2)` or null if `szocho_percentage` is not defined |

- All amounts (USD and HUF): round to 2 decimal places in intermediate calculations and in the CSV
- HUF amounts: round to the nearest whole number only in the final report

#### Sale aggregation

Individual SALE rows have `szja = null`. After processing all rows, sum all sale `taxable_income_huf` values. Append a `SALE_SUMMARY` row:

| Field | Value |
|---|---|
| `transaction_type` | `SALE_SUMMARY` |
| `taxable_income_huf` | `sum of all sale taxable_income_huf` (can be negative) |
| `szja_percentage` | `szja_rate` from Tax Rates |
| `szja` | `round(max(0, taxable_income_huf) × szja_percentage, 2)` |
| all other fields | null / empty |

### Step 4 – Reporting

The report must be written in Hungarian. Include tables that contain all intermediary steps so the flow is easy to verify.
Save the files in the output folder as report-<year>.md

**Calculations table:** 
- One column per transaction ordered by date, plus a SALE_SUMMARY column. Rows are all fields from the CSV. 
- Some cells can be empty depending on the transaction type. 
- Include a due_date column for the taxes. ESPP taxes are paid quarterly (table below), sales taxes by 20th of May.
- Translate CSV field names to Hungarian in the row headers.

ESPP quarterly due dates:

| Quarter | Transactions | Due Date |
|---|---|---|
| Q1 | Jan–Mar | April 12 |
| Q2 | Apr–Jun | July 12 |
| Q3 | Jul–Sep | October 12 |
| Q4 | Oct–Dec | January 12 of the following year |

**Tax Summary table:** 
- Add a dedicated table with all the taxes to be paid together with their due date
- End the report with a combined summary table (SZJA by type, SZOCHO, total).

**Tax declaration instructions:** 
Explain which calculated value goes into which tax declaration field.
