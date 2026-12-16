# Configuration

Settings can be managed visually in **Home → Settings & Automation** (and **Search & Apply → ⚙️ Options**), or configured directly in a local `.env` file copied from `.env.example`.

> [!IMPORTANT]
> Never commit `.env` or share SMTP passwords/API keys in screenshots or issue reports.

---

## AI & Discovery Environment Variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | unset | Required for live onboarding, scoring, tailoring, and outreach (obtain at [Google AI Studio](https://aistudio.google.com/apikey)) |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Primary Gemini model; automatically falls back on `503`/`429`/`404` transient spikes |
| `COPILOT_MODE` | `true` | `true` pauses Chrome before Submit; `false` enables Hands-Free mode |
| `MAX_DAILY_APPLICATIONS` | `60` | Maximum daily submitted applications (`1–300` in UI) |
| `HUMAN_DELAY_MIN_SEC` | `8` | Minimum delay (seconds) between batch actions |
| `HUMAN_DELAY_MAX_SEC` | `20` | Maximum delay (seconds) between batch actions |
| `DISCOVERY_HOURS_OLD` | `4` | Job freshness window in hours (expandable to `24h` in UI) |
| `MIN_FIT_SCORE` | `70` | Minimum `0–100` match score to pass the Fit Gate |
| `MIN_ATS_SCORE` | `85` | Keyword-coverage target that triggers a second refinement pass if needed |
| `DEFAULT_MAX_JOBS` | `25` | Default scan limit on **Search & Apply** (`cli.py run` defaults to `60`) |
| `SEARCH_INCLUDE_JOBSPY` | `true` | Enable major boards (LinkedIn, Indeed, Glassdoor, Naukri) |
| `SEARCH_INCLUDE_REMOTE` | `true` | Enable global remote feeds (Remotive, Himalayas, RemoteOK, Jobicy) |
| `SEARCH_INCLUDE_XRAY` | `true` | Enable direct ATS / startup X-Ray search (Greenhouse, Lever, Ashby, etc.) |
| `LOG_LEVEL` | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |

---

## Chrome Browser Configuration

Smart Apply auto-detects Chrome executables across **macOS, Linux, and Windows** (`core/config.py`). Optional overrides:

| Variable | Purpose |
| :--- | :--- |
| `CHROME_BROWSER_MODE` | `dedicated` (default: uses `output/chrome_profile`), `attach`, or `copy_profile` |
| `CHROME_EXECUTABLE_PATH` | Explicit path to Chrome or Chromium binary |
| `CHROME_USER_DATA_DIR` | Custom browser user-data directory |
| `CHROME_PROFILE_DIR` | Profile folder name inside Chrome user data (default: `Default`) |

> [!TIP]
> Click **Open Smart Apply Chrome (Sign In Once)** under **Home → Settings & Automation** to sign into LinkedIn or job boards inside Smart Apply's dedicated `output/chrome_profile` directory.

---

## Optional SMTP (Direct Cold Email)

If you want 1-click **Send Direct (SMTP)** inside **✉️ Recruiter Bypass** (instead of opening Gmail / `mailto:`), configure these in `.env` or **Home → Settings & Automation**:

```dotenv
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASSWORD=your-provider-app-password
SMTP_FROM_EMAIL=you@example.com
```

> [!NOTE]
> Clicking **Send Direct (SMTP)** sends immediately via your configured mail server — review the recipient address, subject, and body first. Use an app password (not your main email password) where required by your provider.

---

## Daily Automation

Smart Apply supports optional per-user scheduled runs on **macOS** (`LaunchAgent` plist or `crontab`) and **Linux/POSIX** (`crontab`). Windows Task Scheduler setup is not included in the UI. See [⌨️ CLI & Daily Scheduling](CLI-and-Scheduling) for details.

---

**Next:** [⌨️ CLI & Daily Scheduling](CLI-and-Scheduling) · [🔒 Privacy & Safety](Privacy-and-Safety)
