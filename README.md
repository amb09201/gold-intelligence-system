# Gold Intelligence System

Track Joyalukkas gold and silver prices in Google Sheets, calculate a Buy Score,
and update the `Dashboard` tab. By default, Telegram alerts go out only when
the 22K gold or silver price changes.

Google Apps Script requests five GitHub Actions runs daily at **08:00, 10:00,
12:00, 14:00 and 16:00 IST**. [Manual runs](#manual-runs) are also available.

## Pipeline

```text
Google Apps Script timer or manual run
        ↓
GitHub Actions → Joyalukkas GraphQL API
        ↓
Google Sheets (Gold_Rates)
        ↓
Analytics (moving averages, trend, volatility)
        ↓
Recommendation (Buy Score + label + reasons)
        ↓
Dashboard update and optional Telegram alerts
```

## Project structure

```text
gold-intelligence-system/
├── README.md
├── requirements.txt
├── main.py
├── config.py
├── modules/
│   ├── __init__.py
│   ├── api.py             # Joyalukkas GraphQL fetch and retries
│   ├── sheets.py          # Google Sheets read/write
│   ├── analytics.py       # Moving averages, trend, volatility
│   ├── recommendation.py  # Buy Score engine
│   ├── dashboard.py       # Dashboard updates
│   ├── telegram_bot.py    # Telegram formatting and delivery
│   ├── settings.py        # Settings tab overrides
│   ├── users.py           # Per-user alert settings
│   ├── utils.py
│   └── logger.py
├── tests/
│   └── test_api.py
└── .github/workflows/daily.yml
```

## Google Sheet setup

Share the spreadsheet with your service account's email (from its JSON key)
as an **Editor**. Create a worksheet named `Gold_Rates` with this header row:

```text
Timestamp | Date | Time | Gold 14K | Gold 18K | Gold 22K | Gold 24K | Silver | Platinum | Gold 22K Change | Silver Change | Buy Score | Recommendation | Notes
```

The application creates the `Dashboard` tab on its first run if it does not exist.

## Multi-user alerts (optional)

To send personalized alerts, add a worksheet named `Users`:

```text
Name    | ChatID     | BuyTarget | EnableTelegram
Mahesh  | 987654321  | 13000     | TRUE
Friend1 | 123456789  | 12800     | TRUE
```

Each enabled recipient gets a recommendation based on their own `BuyTarget`,
sent to their `ChatID`. Recipients must first open your Telegram bot and
select **Start**. They can find their numeric chat ID using `@userinfobot`.

Without a `Users` tab, the application uses the single-user `CHAT_ID` and
`BUY_TARGET` configuration. Set `ALERT_ON_PRICE_CHANGE` to `FALSE` in the
`Settings` tab to allow alerts even when prices are unchanged.

## Local setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/amb09201/gold-intelligence-system.git
   cd gold-intelligence-system
   pip install -r requirements.txt
   ```

2. Place your service account key in the project root as `service_account.json`
   or set `GOOGLE_SERVICE_ACCOUNT_FILE` to its location.
3. Create a `.env` file. Never commit it or the service account key.

   ```dotenv
   SPREADSHEET_ID=your-google-sheet-id
   GOOGLE_SERVICE_ACCOUNT_FILE=service_account.json
   BUY_TARGET=13000
   ENABLE_TELEGRAM=True
   BOT_TOKEN=your-telegram-bot-token
   CHAT_ID=your-telegram-chat-id
   ```

4. Run `python main.py`.

## GitHub Actions setup

Add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `GOOGLE_CREDENTIALS` | Entire contents of the service account JSON key |
| `SPREADSHEET_ID` | Google Sheet ID |
| `BUY_TARGET` | Target buy price, e.g. `13000` |
| `BOT_TOKEN` | Telegram bot token from @BotFather |
| `CHAT_ID` | Telegram chat ID |

### Manual runs

Open [Gold Intelligence Daily Run](https://github.com/amb09201/gold-intelligence-system/actions/workflows/daily.yml),
select **Run workflow**, choose `main`, leave **Timer slot** blank and confirm.
This runs the live pipeline, including any applicable Sheet updates and alerts.

### Automatic runs

The [workflow](.github/workflows/daily.yml) uses `workflow_dispatch`, not
GitHub cron. The timer lives in a separate, private Google Apps Script project
named **Gold Intelligence Scheduler**. Cloning the repository alone does not
install it. No local computer needs to stay on.

The `tick` function checks `Asia/Kolkata` time every five minutes. It requests
a run on the first eligible check in each window:

| Daily slot (IST) | Dispatch window (IST) |
|---|---|
| 08:00 | 08:00 to before 08:15 |
| 10:00 | 10:00 to before 10:15 |
| 12:00 | 12:00 to before 12:15 |
| 14:00 | 14:00 to before 14:15 |
| 16:00 | 16:00 to before 16:15 |

These are request windows, not guaranteed start times. After GitHub accepts
a request, the script records `LAST_SLOT` to avoid sending it again. A failed
job does not reset that marker. Missed windows are not replayed automatically.

### Maintaining the timer

1. In the private Apps Script project, use the scheduler's `Code.gs` source.
   For a new installation, obtain it from the project owner. No web app
   deployment is needed.
2. Create a fine-grained GitHub token scoped to **only** `gold-intelligence-system`
   with **Actions: Read and write**. Store it under **Project Settings → Script
   Properties** as `GITHUB_TOKEN`, never in source code or the spreadsheet.
   [Renew the token](#how-to-renew-the-token) before it expires.
3. Run `checkAccess` to verify workflow visibility. This does not test write
   permission. Run `installTimer` once and authorize it. Under **Triggers**,
   confirm a single time-based `tick` trigger running every five minutes.
4. To pause automatic runs, delete the `tick` trigger. Manual runs remain available.

## How to renew the token

Only the GitHub token expires, not the Apps Script timer. Check the exact
expiration date in [GitHub fine-grained tokens](https://github.com/settings/personal-access-tokens)
and set a [Google Calendar reminder](https://calendar.google.com/calendar/u/0/r/eventedit?text=Renew+Gold+Intelligence+GitHub+token)
for one week before that date.

1. **Create a replacement.** Open [Generate a fine-grained token](https://github.com/settings/personal-access-tokens/new).
   Give it a distinct name, such as `Gold-Intelligence-Scheduler-Renewal`.
   Select `amb09201` as the resource owner, choose an expiration (for example,
   90 days), and select **Only select repositories** → `gold-intelligence-system`.
   Under **Repository permissions**, set **Actions** to **Read and write**.
   Click **Generate token** and copy the value. Keep the old token active until
   the replacement works.
2. **Update the scheduler.** Open [Google Apps Script](https://script.google.com/home)
   → **Gold Intelligence Scheduler** → **Project Settings** → **Script Properties**
   → **Edit script properties**. Replace only the value of `GITHUB_TOKEN` and
   click **Save script properties**. Leave `LAST_SLOT` unchanged. Never paste
   the token into code, chat, screenshots or the spreadsheet.
3. **Verify access.** In the Apps Script editor, run `checkAccess` to test read
   access. Then run `testDispatch` once to test write access. This starts a
   **real workflow** that may update Sheets and send Telegram alerts. Confirm
   a new `Gold Intelligence - manual` run appears in [GitHub Actions](https://github.com/amb09201/gold-intelligence-system/actions/workflows/daily.yml).
   If no run appears, [troubleshoot the dispatch](#verifying-and-troubleshooting-runs)
   before deleting the old token.
4. **Retire the old token.** Once the new dispatch is confirmed, return to
   [GitHub fine-grained tokens](https://github.com/settings/personal-access-tokens)
   and delete only the old scheduler token. Update your reminder for the new
   expiration date. You do not need to reinstall the timer or redeploy the script.

## Verifying and troubleshooting runs

- **No run in GitHub:** Check Apps Script **Executions** for `tick` during
  the relevant window. A successful check outside a window does not trigger
  GitHub. Look for `GitHub accepted` and the slot in the execution log.
- **Dispatch errors:** For HTTP 401 or 403, check token expiry, repository
  access, Actions permissions and rate limits. For 422, verify the `main`
  branch and the workflow's `slot` input.
- **Run accepted:** Check [Actions](https://github.com/amb09201/gold-intelligence-system/actions)
  for a title such as `Gold Intelligence - 2026-12-23 14:00 IST`. The title
  identifies the intended slot. The first workflow step logs the actual start
  time in IST. Check the final job status separately.
- **Price request failed:** On a timeout or HTTP 500, 502, 503 or 504, the
  application retries only the Joyalukkas request after 10, 30 and 60 seconds
  (four attempts total). If all fail, the job fails before saving prices or
  sending alerts. Run manually once the service recovers.
- **No Telegram alert:** Check for unchanged prices and review the `Settings`
  and `Users` tabs before rerunning the workflow.

## Running tests

```bash
pip install pytest
pytest tests/
```
