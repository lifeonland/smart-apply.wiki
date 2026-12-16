<p align="center">
  <img src="assets/smartapply_logo.svg" alt="Smart Apply Logo" width="84" />
</p>

<h1 align="center">Smart Apply Documentation</h1>

<p align="center">
  <strong>Local-first, truth-grounded AI job assistant — zero-hallucination ATS resume tailoring, Co-Pilot Chrome auto-fill, and recruiter outreach.</strong>
</p>

<p align="center">
  <a href="Getting-Started"><strong>Get Started in 3 Minutes</strong></a> ·
  <a href="Using-Smart-Apply"><strong>Workflow Guide</strong></a> ·
  <a href="Privacy-and-Safety"><strong>Privacy & Safety</strong></a> ·
  <a href="https://github.com/lifeonland/smart-apply"><strong>GitHub Repo</strong></a>
</p>

---

Smart Apply runs locally on **macOS, Linux, and Windows** using Python (`uv`), Streamlit, Google Gemini, and your local Chrome browser. Your personal files stay on your machine, while AI and job-discovery features talk only to the external services you enable — see [Privacy & Safety](Privacy-and-Safety) for the full breakdown.

## Architecture Overview

![Smart Apply Workflow](assets/workflow_diagram.png)

## Documentation Map

| Guide | What You Will Learn |
| :--- | :--- |
| **[🚀 Getting Started](Getting-Started)** | Requirements, `uv sync` install, trying Demo Mode (`?demo=1`) without an API key, onboarding your resume, and troubleshooting |
| **[🧭 Using Smart Apply](Using-Smart-Apply)** | End-to-end flow: multi-portal search, exclusions & fit scoring, Resume Studio diffs, Chrome Co-Pilot vs. Auto-Pilot, Recruiter Bypass, and Callback Analytics |
| **[⚙️ Configuration](Configuration)** | `.env` variables, Gemini fallback behavior, Chrome browser modes (`dedicated`, `attach`, `copy_profile`), and optional SMTP setup |
| **[⌨️ CLI & Daily Scheduling](CLI-and-Scheduling)** | Headless `cli.py` commands (`onboard`, `discover`, `run`, `status`) and per-user macOS LaunchAgent / POSIX `crontab` automation |
| **[🔒 Privacy & Safety](Privacy-and-Safety)** | What stays on your computer vs. what is sent to external APIs, Hallucination Guard scope, and Co-Pilot safeguards |
| **[🤝 Contributing](Contributing)** | Dev environment setup, `pytest` checks, adding new job portals/ATS handlers, and clean PR rules |

---

## Inside the App

<table>
  <tr>
    <td width="50%">
      <strong>1 · Set Up & Track Momentum</strong><br/>
      <a href="Getting-Started">Install, load Demo Mode, or upload 1 resume</a><br/><br/>
      <img src="assets/demo_home.png" alt="Home and Momentum Overview" />
    </td>
    <td width="50%">
      <strong>2 · Search & Review Matches</strong><br/>
      <a href="Using-Smart-Apply#1-search-and-review-jobs">Filter Ready / Applied / Skipped roles globally</a><br/><br/>
      <img src="assets/demo_search_apply.png" alt="Search and Apply Queue" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>3 · Inspect Resume Studio Diffs</strong><br/>
      <a href="Using-Smart-Apply#2-tailor-and-check-the-resume">Original vs. Tailored diff + 5 export formats</a><br/><br/>
      <img src="assets/demo_resume_studio.png" alt="Resume Studio Side-by-Side Diff" />
    </td>
    <td width="50%">
      <strong>4 · Measure Real Callbacks</strong><br/>
      <a href="Using-Smart-Apply#5-track-outcomes">Track funnel conversion & resume angles</a><br/><br/>
      <img src="assets/demo_analytics.png" alt="Callback Analytics" />
    </td>
  </tr>
</table>

---

## Safe First-Run Checklist

1. Start in **[Demo Mode](Getting-Started#try-demo-mode-first)** (`http://localhost:8502/?demo=1`) to explore all four tabs with sample data — no Gemini API key or personal resume required.
2. When ready for live searches, add your Gemini key and upload a text-readable `.pdf` or `.docx` resume on **Home**.
3. Keep **Ask me first (Co-Pilot)** enabled so Smart Apply fills forms in Chrome and pauses for your review before clicking **Submit**.
4. Update statuses in **Callback Analytics** only after you confirm a submission in Chrome.

> **Note:** Fit scores and local ATS keyword-coverage percentages are decision-support estimates, not employer ATS guarantees. Always review generated text, eligibility answers, and outreach messages before sending.
