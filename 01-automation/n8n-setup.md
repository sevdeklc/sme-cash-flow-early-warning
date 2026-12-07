# n8n: Daily cash shortfall check

The low-code version of the algorithm. Every morning the workflow reads the scheduled transactions CSV from GitHub, scans Köşe Kahve's next 30 days, and sends an email if needed.

```
[Schedule: daily 08:30] → [HTTP Request: scheduled transactions CSV] → [Code: 30-day projection] → [Switch: status]
                                                                                                  ├─ critical → [Email: critical alert]
                                                                                                  └─ warning  → [Email: warning]
```

## Prerequisites

- n8n running in Docker (`http://localhost:5678`)
- A Gmail SMTP credential (app password) set up in n8n
- This repo pushed to GitHub as **public** (the HTTP Request node reads the CSV from there)

## 1. Schedule Trigger: "Daily 08:30"

Add **+ → On a schedule**.

- Trigger Interval: **Days**
- Days Between Triggers: `1`
- Trigger at Hour: `8am`, Trigger at Minute: `30`

## 2. HTTP Request: "Fetch scheduled transactions"

- Method: `GET`
- URL: `https://raw.githubusercontent.com/sevdeklc/sme-cash-flow-early-warning/main/data/scheduled_transactions.csv`
- **Options → Add option → Response → Response Format:** `Text`, Put Output in Field: `csv`

Click *Execute step*. The output should contain the file's text in the `csv` field.

## 3. Code: "30-day projection"

Language: JavaScript. Mode: *Run Once for All Items*.

```javascript
// --- Köşe Kahve (data/businesses.csv) ---
const BUSINESS_ID = "1";
const BUSINESS_NAME = "Köşe Kahve";
const TODAY = "2026-11-30";          // last day in the dataset (in production: today's date)
let balance = 124000;                // balance on 2026-11-30
const overdraftLimit = 50000;
// From the last cell of the Python notebook: POS forecast per weekday
const posForecast = [10144, 9297, 10341, 9163, 9560, 13656, 14541];  // Mon ... Sun

// --- Parse the CSV text and keep only this business's scheduled transactions ---
const lines = $input.first().json.csv.trim().split("\n").slice(1);
const scheduled = [];
for (const line of lines) {
  const [scheduledId, businessId, date, description, amount, type] = line.split(",");
  if (businessId === BUSINESS_ID) scheduled.push({ date, description, amount: Number(amount) });
}

// --- Scan the next 30 days, one day at a time ---
let minBalance = balance, minBalanceDate = null, firstNegativeDate = null;
const start = new Date(TODAY + "T00:00:00Z");

for (let i = 1; i <= 30; i++) {
  const day = new Date(start.getTime() + i * 86400000);
  const dayStr = day.toISOString().slice(0, 10);
  const weekday = (day.getUTCDay() + 6) % 7;          // Monday = 0

  balance += posForecast[weekday];
  for (const s of scheduled) {
    if (s.date === dayStr) balance += s.amount;
  }
  if (balance < minBalance) { minBalance = balance; minBalanceDate = dayStr; }
  if (balance < 0 && firstNegativeDate === null) firstNegativeDate = dayStr;
}

let status = "ok";
if (minBalance < -overdraftLimit) status = "critical";
else if (minBalance < 0) status = "warning";

return [{
  json: {
    business: BUSINESS_NAME,
    status,
    minBalance: Math.round(minBalance),
    minBalanceDate,
    firstNegativeDate,
    overdraftLimit,
    overdraftUsagePct: minBalance < 0 ? Math.round(-minBalance / overdraftLimit * 100) : 0,
    monthEndBalance: Math.round(balance),
  },
}];
```

Expected output: `status: "warning"`, `firstNegativeDate: "2026-12-05"`, `minBalance: -30983`, `overdraftUsagePct: 62`. (The notebook shows −30,984; the 1 TRY difference comes from rounding the POS forecasts.)

## 4. Switch: "Route by status"

Mode: **Rules**.

| Rule | Value 1 | Condition | Value 2 | Rename Output |
|---|---|---|---|---|
| 1 | `{{ $json.status }}` | String → is equal to | `critical` | `Critical` |
| 2 | `{{ $json.status }}` | String → is equal to | `warning` | `Warning` |

The `ok` status is not connected to any output, so no email is sent.

## 5. Two Send Email nodes

Use your Gmail SMTP credential, put your own address in From and To, Email Format: **Text**.

**Critical alert**
- Subject: `🚨 {{ $json.business }}: payments may not be covered on {{ $json.minBalanceDate }}`
- Text:
  ```
  The 30-day cash forecast drops below the overdraft limit.

  Minimum balance: {{ $json.minBalance }} TRY on {{ $json.minBalanceDate }}
  Overdraft limit: {{ $json.overdraftLimit }} TRY
  First negative day: {{ $json.firstNegativeDate }}
  ```

**Warning**
- Subject: `⚠️ {{ $json.business }}: account goes into overdraft on {{ $json.firstNegativeDate }}`
- Text:
  ```
  The 30-day cash forecast goes negative but stays within the overdraft limit.

  First negative day: {{ $json.firstNegativeDate }}
  Minimum balance: {{ $json.minBalance }} TRY on {{ $json.minBalanceDate }} ({{ $json.overdraftUsagePct }}% of the overdraft limit)
  Forecast month-end balance: {{ $json.monthEndBalance }} TRY
  ```

## 6. Test

1. Click **Execute workflow**. You should receive the *Warning* email.
2. To test the critical path, change `let balance = 124000;` to `let balance = 60000;` in the Code node and run again. The minimum balance becomes about −95,000 TRY and you should receive the *Critical alert* email. Change the value back afterwards.
3. When everything works, **Publish/Activate** the workflow; it will run every morning at 08:30.

## 7. Export the workflow to this repo

Use **⋯ → Download** (top right) and save the JSON in this folder as `cash-shortfall-workflow.json`.

> ⚠️ Before committing, open the JSON and replace **your email address** in the Send Email nodes with `example@example.com`. Passwords are not exported, but email addresses are.
