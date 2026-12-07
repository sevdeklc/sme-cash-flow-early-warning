# SME Cash Flow Early Warning

Small businesses often run short of cash in the middle of the month even when they are profitable. Payroll, rent and loan installments cluster at the start of the month, while sales revenue arrives day by day. This project takes one algorithm from a paper sketch to a working automation: it scans a business's next 30 days one day at a time and finds the day the account goes negative, **before** it happens.

![Cash shortfall early warning flowchart](01-algorithm/cash-shortfall-early-warning.png)

> All businesses and data in this repository are fictional (synthetically generated). They do not belong to any real business, person or account.

## Repository structure

| Folder | Contents |
|---|---|
| [`data/`](data) | 25 fictional businesses, 6 months of account transactions, scheduled payments and receipts for December |
| [`01-algorithm/`](01-algorithm) | Flowchart (`.drawio`) and pseudocode: version 1 → trace table → version 2 |
| [`01-python/`](01-python) | Python implementation (Google Colab notebook) |
| [`01-automation/`](01-automation) | Low-code version in n8n: a daily check that sends an email when needed |

## Dataset

| Table | Rows | Columns |
|---|---|---|
| `businesses.csv` | 25 | `business_id, business_name, sector, city, overdraft_limit, balance_2026_11_30` |
| `transactions.csv` | 5,652 | June–November 2026 · `transaction_id, business_id, date, description, amount, transaction_type` |
| `scheduled_transactions.csv` | 387 | December 2026 · known payments (payroll, rent, loan installments, social security, VAT, suppliers) and expected receipts |

- `amount` is signed: inflows are positive, outflows negative.
- `transaction_type` values: `pos_sale, incoming_transfer, payroll, rent, loan_installment, supplier_payment, utility_bill, tax_social_security`.
- The businesses are set in Turkey, so business names and the `description` field are in Turkish, written the way they appear on a real Turkish bank statement (e.g. `POS SATIS UY:472080 01.06`, `MAAS ODEMESI ARALIK`).
- The businesses fall into three groups: card-based retail (café, bakery, hair salon…), invoice-based B2B (printing, architecture, logistics…), and a mix of both.

## Results (example business: Köşe Kahve)

- Version 1, which only checks the month end: **+96,723 TRY, no problem.**
- Version 2, which checks every day: **−30,984 TRY on 5 December**, when payroll and rent fall on the same day. The dip stays within the 50,000 TRY overdraft limit, so the result is a **warning**.
- Across all 25 businesses: 3 critical, 10 warning, 12 ok.

## How to run

**Python:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sevdeklc/sme-cash-flow-early-warning/blob/main/01-python/cash_shortfall_early_warning.ipynb). The notebook downloads the data files from this repository.

**n8n:** Follow [`01-automation/n8n-setup.md`](01-automation/n8n-setup.md), or import the workflow JSON via *Import from File*.

## Tools

draw.io · Python (Google Colab) · n8n (Docker)
