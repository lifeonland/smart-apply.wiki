# CLI & Daily Scheduling

Power users and cron/LaunchAgent automations can run every Smart Apply stage headlessly via [cli.py](https://github.com/lifeonland/smart-apply/blob/main/cli.py).

---

## CLI Commands

Run all commands from the project root using `uv`:

### 1. Onboard a Resume
```bash
uv run python cli.py onboard /path/to/resume.pdf
```
Parses a `.pdf` or `.docx` resume (requires `GEMINI_API_KEY`) and writes the structured Fact Ledger to `profiles/fact_ledger.json`.

### 2. Discover & Score Only
```bash
uv run python cli.py discover
uv run python cli.py discover --hours-old 24 --no-jobspy
```
Fetches and scores jobs against your existing Fact Ledger and prints normalized results as JSON (no tailoring or applying). Supported flags include `--hours-old`, `--no-jobspy`, `--no-remote`, and `--no-xray`.

### 3. Run the Full Pipeline
```bash
# Safe dry run: discover, score, tailor resumes, and draft outreach (no Chrome apply)
uv run python cli.py run --dry-run

# Custom scan size, 24h window, skip outreach drafts
uv run python cli.py run --dry-run --max-jobs 25 --hours-old 24 --no-outreach
```
Defaults to scanning up to `60` jobs. Pass `--dry-run` to skip browser form filling, `--no-outreach` to skip outreach drafting, or `--autopilot` to force `COPILOT_MODE=false` for unattended submissions (see [Privacy & Safety](Privacy-and-Safety) first).

### 4. Print Telemetry Status
```bash
uv run python cli.py status
```
Prints JSON metrics for your conversion funnel (`Discovered -> Fit Passed -> Applied -> Outreach Sent -> Recruiter Replied -> Interview`), tailored/rejected counts, A/B resume angles, and portal breakdown.

---

## Automated Daily Schedule (UI Setup)

Open **Home → Settings & Automation → ⏰ Automated Daily Schedule** to configure recurring runs for your current OS user:

1. Pick **Hour**, **Minute**, **Max Jobs**, **Freshness Window**, and a **Run Mode**:
   - **Tailor & Draft Only (Safe Dry Run):** Prepares tailored resumes and outreach drafts without opening Chrome to submit.
   - **Fill Forms & Wait (Co-Pilot):** Runs the pipeline in Co-Pilot mode.
   - **Hands-Free Auto-Apply:** Runs with Auto-Pilot enabled.
2. Activate or inspect the generated entry:
   - **macOS (`Darwin`):** 1-click **⏰ Activate Mac Schedule** (`~/Library/LaunchAgents/com.smartapply.daily.plist`), **📅 Install Crontab**, or download the `.plist` file.
   - **Linux / POSIX:** 1-click **Install Crontab** for the current user's crontab.
   - **Windows:** Scheduling buttons do not install Windows Task Scheduler tasks automatically.

### Per-User Behavior & Status Panel
Both `crontab` and `~/Library/LaunchAgents` are scoped strictly **per OS user**. The **Schedule Status & Command** panel displays:
- Your active system username (`System user: <user>`) and OS
- Whether a Smart Apply LaunchAgent or user crontab entry is currently active (showing the installed command if present)
- Separate **Crontab entry (with timing)** and **Manual Terminal command (run directly now)** code blocks
- A **🛑 Disable** button to remove both LaunchAgent and user crontab entries cleanly

Logs from scheduled runs append to `output/scheduled_run.log`.

> [!TIP]
> Always start with **Tailor & Draft Only (Safe Dry Run)** for your first scheduled run so you can verify environment paths, API keys, and logs cleanly.

---

**Next:** [🔒 Privacy & Safety](Privacy-and-Safety) · [⚙️ Configuration](Configuration)
