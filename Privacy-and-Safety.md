# Privacy & Safety

Smart Apply is **local-first, not 100% offline**. Your resume ledger, Q&A memory, application logs, generated documents, and Chrome session stay on your machine — while AI analysis, job discovery, and applications communicate with the external services you choose to use.

---

## What Stays Strictly Local

| Local Path | Contents |
| :--- | :--- |
| `.env` | `GEMINI_API_KEY`, preferences, and optional SMTP credentials |
| `profiles/fact_ledger.json` | Extracted personal details, work history, verified metrics, preferences, and raw resume text |
| `profiles/qa_memory.json` | Saved and learned ATS screening questions & answers |
| `output/resumes/` | Tailored resumes, cover letters, and artifact JSON metadata |
| `output/applications_log.csv` | Discovered jobs, match/ATS scores, status, and resume paths |
| `output/discovered_jobs.json`, `output/outreach_queue.json`, `output/pipeline_events.jsonl` | Cached job postings, outreach drafts, and run logs |
| `output/chrome_profile/` | Dedicated persistent Chromium session & login cookies |

All of these paths are excluded from Git tracking via [.gitignore](https://github.com/lifeonland/smart-apply/blob/main/.gitignore).

> [!IMPORTANT]
> `.gitignore` prevents accidental commits to Git, but files on disk are stored unencrypted in your local workspace. Keep your OS account secure and do not commit or share `profiles/`, `.env`, or `output/chrome_profile/`.

---

## What Leaves Your Machine

Depending on the features you trigger:

- **Google Gemini API (`google-genai`):** Resume text is sent during onboarding; candidate profile details and job descriptions are sent for fit evaluation, resume/cover-letter tailoring, outreach drafting, and `browser-use` form actions.
- **Job Discovery Providers:** Role/location queries and HTTP requests go to enabled job boards (`python-jobspy`), remote feeds (Remotive, Himalayas, RemoteOK, Jobicy), ATS endpoints, and X-Ray search.
- **Application & Outreach Actions:** Chrome interacts directly with job sites and LinkedIn when applying or looking up recruiters; SMTP sends email directly through your configured provider; Gmail/`mailto:` links open prefilled drafts in your mail client.

---

## Built-In Safety Controls

1. **Co-Pilot Mode by Default:** Fills ATS forms in Chrome and pauses before final Submit so you verify every field and eligibility answer.
2. **Zero CAPTCHA / Anti-Bot Bypass:** Automation stops cleanly at CAPTCHA, Cloudflare, or login gates and hands control back to you.
3. **Deterministic Hallucination Guard:** Cross-checks tailored resume companies, titles, dates, and numeric metrics against `fact_ledger.json` and rejects generic AI clichés.
4. **Daily Submission Cap:** Enforces `MAX_DAILY_APPLICATIONS` in both Co-Pilot/Auto-Pilot runs.
5. **Isolated Demo Mode (`?demo=1`):** Uses a temporary directory with synthetic data (`Aarav Sharma`) and never touches your personal `.env`, `profiles/`, or `output/`.

---

## User Responsibilities

- Review generated resumes, cover letters, screening answers, work-authorization statements, and outreach drafts before submitting or sending.
- Use job boards, ATS portals, and LinkedIn responsibly in accordance with their terms of service.
- Use provider-generated App Passwords (not primary passwords) when configuring optional SMTP.

---

**Back:** [🏠 Home](Home) · [🧭 Using Smart Apply](Using-Smart-Apply)
