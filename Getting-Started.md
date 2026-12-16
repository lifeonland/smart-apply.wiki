# Getting Started

This guide walks you through installing **Smart Apply**, trying the built-in Demo Sandbox without an API key, and onboarding your real resume safely.

## Requirements

- **Python 3.11–3.13** (`pyproject.toml` requires `>=3.11,<3.14`)
- **[`uv`](https://docs.astral.sh/uv/)** for dependency and environment management
- **Google Chrome** for browser application workflows and PDF generation (common macOS, Linux, and Windows locations are auto-detected)
- **Google Gemini API key** (free tier available at [Google AI Studio](https://aistudio.google.com/apikey)) for real AI-assisted resume parsing, scoring, tailoring, and outreach

> [!NOTE]
> The dashboard and CLI run locally on your machine. Live AI steps and job searches require internet access. Chrome is **not** required just to explore the UI or run Demo Mode.

---

## Install and Launch

From the repository root:

```bash
uv sync
uv run streamlit run app.py --server.port 8502
```

Open **http://localhost:8502** in your browser. Press `Ctrl+C` in the terminal to stop the server.

---

## Try Demo Mode First

Demo Mode runs inside an isolated temporary sandbox using the synthetic **Aarav Sharma** profile — zero API key or personal resume needed, and your live files remain completely untouched.

Launch Demo Mode using either:
- The **🧪 Try Interactive Demo** button on the **Home** tab (or **Preview Demo Mode** in **Settings & Automation**), or
- Directly at **http://localhost:8502/?demo=1**

> [!TIP]
> Demo Mode lets you inspect all 4 tabs — **Home**, **Search & Apply**, **Resume Studio** (side-by-side diffs + multi-format downloads), **Recruiter Bypass**, and **Callback Analytics**. Live scraping and Chrome form submissions are disabled in Demo Mode.

---

## Set Up a Real Profile

1. **Get a free Gemini key** from [Google AI Studio](https://aistudio.google.com/apikey).
2. **Save your key once** either in **Home → Settings & Automation**, or by copying `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Set `GEMINI_API_KEY` inside `.env` (never commit `.env`).
3. **Upload your resume** (`.pdf` or `.docx` with selectable text) on **Home** and click **Read My Resume**.
   *(Scanned/image-only PDFs may not extract text cleanly — export as text-based PDF or `.docx`.)*
4. **Review your Verified Fact Ledger** under **Profile & Q&A**: verify your name, employers, dates, skills, target locations/roles, exclusions, work authorizations, and compensation defaults.
5. **Keep Co-Pilot enabled**: confirm **Ask me first (Recommended)** is selected under **Settings & Automation** before running live applications.

> [!IMPORTANT]
> Smart Apply stores extracted personal details and raw resume text in `profiles/fact_ledger.json`. Treat this file as sensitive (it is excluded by `.gitignore`).

---

## Start Your First Search

Open **🔎 Search & Apply**, enter a **What role?** and **Where?** query (or leave them blank to use your profile preferences), pick which job sources to include under **⚙️ Options**, and click **🔎 Find Jobs**.

Discovery only fetches and scores openings — nothing is tailored or submitted until you click **Tailor & Preview** or **Apply in Chrome**. See [Using Smart Apply](Using-Smart-Apply) for the full step-by-step workflow.

---

## Common First-Run Issues

| Issue | Fix |
| :--- | :--- |
| **No job matches found** | Broaden target roles/locations, expand freshness (`24h`), enable all 3 source groups under **Options**, or lower **Minimum Match Score** |
| **Resume text didn't extract** | Re-save your resume as a text-selectable `.pdf` or `.docx` (not a scanned image) |
| **Gemini API key error** | Verify `GEMINI_API_KEY` is active in `.env` or **Home → Settings & Automation**, and restart if `.env` was edited manually |
| **Chrome not found** | Install Google Chrome or set `CHROME_EXECUTABLE_PATH` in `.env` (see [Configuration](Configuration)) |

---

**Next:** [🧭 Using Smart Apply](Using-Smart-Apply) · [⚙️ Configuration](Configuration) · [🔒 Privacy & Safety](Privacy-and-Safety)
