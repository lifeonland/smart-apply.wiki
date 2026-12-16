# Using Smart Apply

Smart Apply separates **job discovery**, **fit evaluation**, **truth-grounded resume tailoring**, **browser form filling**, and **recruiter follow-up** into distinct steps so you stay in control of every claim and submission.

## End-to-End Flow

```mermaid
flowchart LR
    A[Resume PDF or DOCX] --> B[Extract text & build Fact Ledger]
    B --> C[Discover jobs across selected sources]
    C --> D[Deduplicate & check posting availability]
    D --> E[Apply exclusions & score fit]
    E -->|Passes fit gate| F[Analyze JD keywords & tailor resume]
    F --> G[Verify employers, titles, dates & metrics]
    G --> H[Review side-by-side diff & export]
    H --> I[Fill application in Chrome]
    I --> J{Submission mode}
    J -->|Co-Pilot| K[You review & click Submit]
    J -->|Auto-Pilot| L[Submits if no CAPTCHA or login wall]
    K --> M[Record application & outcome]
    L --> M
    M --> N[Recruiter Bypass & Callback Analytics]
```

---

## 1. Search and Review Jobs

On the **🔎 Search & Apply** tab, Smart Apply concurrently scans whichever source groups you enable in **⚙️ Options**:

- **Major Boards:** LinkedIn, Indeed, Glassdoor, and Naukri (via `python-jobspy`)
- **Global Remote Feeds:** Remotive, Himalayas, RemoteOK, and Jobicy
- **Startup & Direct ATS Discovery:** X-Ray search targeting Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Workday, and niche boards

Results are deduplicated against `output/applications_log.csv`, ranked across portals, and checked for closed/ghost job signals before scoring.

- **Hard Exclusions:** Companies, excluded keywords (e.g., `24/7 rotational shift`), or remote-only conflicts are blocked deterministically before spending LLM tokens.
- **Fit Gate (`0–100`):** Combines role alignment, location/remote feasibility, compensation cues, work authorization, and work-life balance signals.
- Review the **🎯 Ready / ✅ Applied / ⏭️ Skipped** queue (and restore any skipped job if you want to override it).

> [!NOTE]
> Fit scores are decision-support assessments based on available posting text, not guarantees of eligibility or recruiter screening outcomes.

---

## 2. Tailor and Check the Resume

Click **✨ Tailor & Preview** on any ready role to open **Resume Studio**:

- **2-Pass ATS Alignment:** Pass 1 extracts JD must-have/nice-to-have keywords; Pass 2 tailors your summary, reorders skills/bullets, and drafts a matching **Cover Letter**.
- **Deterministic Hallucination Guard (`verify_truth_grounding`):** Verifies employer names, titles, start/end dates, and quantitative metrics against `profiles/fact_ledger.json`, blocking generic AI clichés.
- **Visual Diff:** Compare **Original Resume** vs. **Tailored Resume** side by side — **Amber** highlights edited or promoted lines, while **Emerald** highlights matched JD keywords.
- **5 Export Formats:** Download resumes in **PDF**, **DOCX**, **Markdown**, **Plain Text**, or **HTML** (and Cover Letters in **PDF** / **DOCX**).

> [!IMPORTANT]
> Displayed ATS coverage % is a local keyword-coverage heuristic, not an external employer ATS score. Always review dates, wording, and numeric claims yourself before applying.

---

## 3. Fill and Submit Applications

Click **🤖 Apply in Chrome** to launch form filling using `browser-use` and Smart Apply's dedicated Chrome profile (`output/chrome_profile`).

Use **Open Smart Apply Chrome (Sign In Once)** on **Home** to authenticate with LinkedIn, Indeed, or company portals inside that profile beforehand.

- **Safe Co-Pilot Mode (Default / Recommended):** Fills application fields using your Fact Ledger + auto-learned `qa_memory.json`, attaches your tailored `.pdf` or `.docx`, and **pauses before final Submit** so you inspect and click Submit yourself.
- **Hands-Free Auto-Pilot Mode:** Submits automatically only when no CAPTCHA, anti-bot gate, or login wall appears, subject to `MAX_DAILY_APPLICATIONS`.
- Smart Apply **never** bypasses CAPTCHAs or login walls — if one appears, it stops cleanly for human handling.

---

## 4. Review Recruiter Outreach

Open **✉️ Recruiter Bypass** after applying:

- Review and edit generated **LinkedIn Connection Notes** (enforced `< 280` characters and backed by real metrics from your ledger) and **Cold Email Drafts**.
- Use **Locate Recruiter in Chrome**, open a prefilled **Gmail** or **Mail** compose draft in 1 click, or send directly via configured **SMTP** (`Send Direct (SMTP)` sends immediately when clicked).

---

## 5. Track Outcomes

In **📊 Callback Analytics**, track funnel progress from `Discovered -> Fit Passed -> Applied -> Outreach Sent -> Recruiter Replied -> Interview`, monitor your daily apply progress (`50` daily goal / `60` default cap), and log replies or interviews to compare which resume angle performs best.

---

**Next:** [⚙️ Configuration](Configuration) · [⌨️ CLI & Daily Scheduling](CLI-and-Scheduling) · [🔒 Privacy & Safety](Privacy-and-Safety)
