# Contributing to Smart Apply

Contributions for new job portals, ATS form handlers, regional discovery adapters, Hallucination Guard checks, and UI/test improvements are very welcome!

---

## Local Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/lifeonland/smart-apply.git
   cd smart-apply
   uv sync
   ```
2. Launch the UI in **Demo Mode** (no Gemini API key or personal resume needed):
   ```bash
   uv run streamlit run app.py --server.port 8502
   ```
   Open **http://localhost:8502/?demo=1** or click **🧪 Try Interactive Demo** on **Home**.

---

## Verification Checklist (Run Before Opening a PR)

GitHub Actions (`.github/workflows/ci.yml`) runs these checks automatically on every push and PR:

```bash
uv run python -m py_compile app.py cli.py core/*.py
uv run pytest -v
```

---

## High-Impact Areas to Contribute

- **Job Portals & Regional Feeds (`core/discovery.py`):** Add regional job boards, public remote APIs, or improved closed-job detection.
- **ATS Form Handling (`core/applier.py`):** Improve field detection and Q&A mapping across Greenhouse, Lever, Ashby, Workable, and Workday while preserving Co-Pilot safeguards.
- **Hallucination Guard Rules (`core/tailor.py`):** Expand verification rules and regression tests in `tests/test_hallucination_guard.py`.
- **Modular UI & Charts (`app.py`):** Improve visualizations (for example, ordered emerald funnel charts in Callback Analytics) or add multi-provider LLM adapters.

---

## Privacy Reminder for Contributors

- Never commit `.env`, `profiles/fact_ledger.json`, `profiles/qa_memory.json`, `output/`, or real resumes/emails.
- Keep all test fixtures and demo assets strictly synthetic.
- Use our issue templates when reporting bugs or suggesting new portals:
  - [🐛 Report a Bug](https://github.com/lifeonland/smart-apply/issues/new?template=bug_report.md)
  - [🌐 Request a New Job Portal / ATS](https://github.com/lifeonland/smart-apply/issues/new?template=new_portal.md)

---

**Back:** [🏠 Home](Home) · [🚀 Getting Started](Getting-Started)
