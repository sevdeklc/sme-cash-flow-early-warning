# Cash shortfall early warning: pseudocode

**Problem:** A small business can be profitable on paper and still run out of cash in the middle of the month. Payroll, rent and loan installments cluster at the start of the month, while sales revenue arrives day by day. Owners often find out on the day a payment bounces. The goal is to see **in advance** whether the account will go negative in the next 30 days.

| | |
|---|---|
| **Input** | Current balance · overdraft limit · scheduled payments and receipts · POS sales from the last 8 weeks |
| **Process** | Forecast the end-of-day balance for each of the next 30 days |
| **Output** | If needed, a warning ("you will go into overdraft") or a critical alert ("payments cannot be covered") |

Example business: **Köşe Kahve** (fictional café). Balance on 30 Nov 2026: 124,000 TRY. Overdraft limit: 50,000 TRY.

## Version 1

```
daily_pos = average daily POS sales over the last 8 weeks
month_end_balance = balance + 30 × daily_pos + sum of scheduled transactions

if month_end_balance < 0:
    send "cash shortfall" warning
```

For Köşe Kahve: 124,000 + 30 × 10,957 − 356,000 = **96,723 TRY**. The result is positive, so version 1 reports no problem.

## Trace table: stepping through the first days of December

| Day | POS forecast | Scheduled | End-of-day balance |
|---|---|---|---|
| Tue 1 Dec | +9,297 | | 133,297 |
| Wed 2 Dec | +10,341 | | 143,637 |
| Thu 3 Dec | +9,163 | −54,000 (supplier + annual coffee bean order) | 98,800 |
| Fri 4 Dec | +9,560 | | 108,360 |
| **Sat 5 Dec** | +13,656 | **−153,000 (payroll + rent)** | **−30,984** ❌ |
| Sun 6 Dec | +14,541 | | −16,442 |
| … | | | |
| Wed 9 Dec | +10,341 | | 4,339 |
| **Thu 10 Dec** | +9,163 | **−34,000 (loan installment + supplier)** | **−20,498** ❌ |
| … | | | |
| Wed 30 Dec | +10,341 | | 94,446 ✅ |

The month ends positive, but the account drops to −31k on **5 December** and to −20k on **10 December**. Version 1 never saw these two days. The trace table exposed four gaps:

1. **Days in between are ignored.** Checking only the month end is not enough: the shortfall opens and closes inside the month. The balance has to be checked every day.
2. **A single average hides the weekly pattern.** The café sells about 45% more on weekends than on weekdays. To find which day gets tight, the forecast has to be per **day of the week**.
3. **A negative balance does not always mean "payments fail".** The business has a 50,000 TRY overdraft. At −31k payments still go through but overdraft interest accrues; the real danger is breaching the limit. So two levels are needed: **warning** (goes negative) and **critical** (limit is not enough).
4. **No answer to "when?"** A warning is only useful if it says when the account first goes negative, so the owner has time to act.

## Version 2 (final)

```
pos_forecast[weekday] = average POS sales on that weekday over the last 8 weeks

min_balance = balance
min_balance_date = none
first_negative_date = none

for each of the next 30 days:
    balance = balance + pos_forecast[weekday of the day]
    for each scheduled transaction on that day:
        balance = balance + amount            # payments are negative, receipts positive

    if balance < min_balance:
        min_balance = balance
        min_balance_date = day
    if balance < 0 AND first_negative_date is none:
        first_negative_date = day

if min_balance < −overdraft_limit:
    CRITICAL: "payments cannot be covered on min_balance_date"
else if min_balance < 0:
    WARNING: "account goes into overdraft on first_negative_date"
else:
    OK
```

Result for Köşe Kahve: **WARNING.** First negative day is 5 December; minimum balance is −30,984 TRY (62% of the overdraft limit).

## Deliberate simplifications

Things this version intentionally leaves out:

- **POS settlement delay:** Card sales usually settle on the next business day, not the same day.
- **Weekend payments:** Payments that fall on a weekend are actually processed on the next business day.
- **Seasonality:** December sales may differ from the last 8 weeks' average because of New Year's demand.
- **Late receivables:** Scheduled incoming payments are assumed to arrive on time.

Flowchart: [`cash-shortfall-early-warning.drawio`](cash-shortfall-early-warning.drawio) (opens in draw.io).
