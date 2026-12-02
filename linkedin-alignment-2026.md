# LinkedIn Alignment Copy — Dinie Muzaffar (Sep 2026)

Source of truth: `D:\Dinie_Project\portfolio\DinieMuzaffar_Resume.docx`
Directions agreed: match resume (MAHB from Jun 2024), concise first-person About, you paste manually.

**Scope: ONLY Headline, About, Experience, Projects are changed.**
Education, Licenses & certifications, Skills, Courses, Test scores, and Languages are **NOT touched** — no edits, no additions, no deletions.

---

## 1. Headline

Paste into the "Headline" field (in *Edit profile → Intro*):

```
Data Developer / PL/SQL Developer | Oracle · ETL · Python · Power BI | Banking & Insurance
```

---

## 2. About

Replace the entire About text with:

```
I'm a data professional with 2+ years of experience in Oracle PL/SQL development, ETL, data reconciliation, reporting, and application support across Malaysia's banking and insurance sector — currently at Maybank Ageas.

I develop and maintain Oracle PL/SQL packages, stored procedures, functions, and triggers for claims, AML compliance, and LHDN E-Invoice workflows. I design ETL and batch pipelines that extract, validate, transform, and load financial data across Oracle modules, and I've improved data accuracy by 90% during a large-scale AML data remediation. Alongside my database work, I build Python data applications and dashboards using public or synthetic data — FastAPI, Streamlit, Pandas, and scikit-learn — with practical exposure to Power BI, Power Apps, and Power Automate.

I enjoy the full journey from messy data to decision-ready insight, and I'm open to roles in data analytics, data engineering, business intelligence, ETL, and Oracle database development.
```

---

## 3. Experience

### 3a. DELETE: "PL/SQL Developer" contract role at Etiqa Insurance and Takaful (Jun 2024 – Apr 2025)

Per your decision, this phase is merged into the MAHB role below. Edit the MAHB position → set start date to **Jun 2024**, keep **Present**. (Path: *Edit profile → Experience → pencil on the MAHB role → change start month/year.*)

### 3b. MAHB role — condensed bullets

Current LinkedIn entry is **Data Developer / PL/SQL Developer @ Maybank Ageas Holding Berhad (MAHB) · Full-time · Jun 2024 – Present**. Replace the bullet list (13 visible bullets seen in the profile) with these 5:

```
• Develop and maintain Oracle PL/SQL packages, procedures, functions, and triggers powering claims, AML compliance, and LHDN E-Invoice workflows.
• Automated the Regular Watchlist process with PL/SQL triggers, procedures, packages, and batch jobs — processing ~3M records daily with the ETL team and replacing a manual L2 Support process.
• Build ETL and batch-processing scripts to extract, validate, transform, and load financial data across Oracle modules; lifted data accuracy by 90% during AML data remediation.
• Write analytical SQL, data models, and complex extracts for BNM regulatory reporting and claims lifecycle analysis, refining models as business requirements evolve.
• Support LHDN E-Invoice integration with external regulatory platforms, run UAT and data-quality validation on regulatory extracts, and document Claims Lifecycle System schemas and workflows.
```

(The bullets the old Etiqa contract role carried — "sole developer for the AMLA Data Remediation project (Maybank Trinity)", Java assistance — are absorbed by the AML bullet above. Add this as an optional 6th bullet if you want it explicit:)

```
• Sole developer for the AMLA Data Remediation project (Maybank Trinity), owning data mapping, cleansing, and integration end to end.
```

### 3c. System Analyst internship (Etiqa Insurance and Takaful, Mar – Jun 2024) — condensed bullets

Replace with:

```
• Contributed to the AMLA (Anti-Money Laundering Act) compliance project, gaining hands-on experience with large-scale regulatory data initiatives in insurance.
• Performed database cleansing and data reconciliation using Oracle PL/SQL and Oracle SQL Developer to ensure accuracy and compliance.
• Developed Python scripts that cleaned SQL-format data dumps and exported structured outputs to Excel, reducing manual effort and turnaround time.
• Worked across Linux, Shell scripting, SQL*Plus, and VBA in an enterprise IT environment.
```

### 3d. Cosmetic fix: Computer Service Technician

Fix the company name **"one tech computer sdn bhd"** → **"One Tech Computer Sdn Bhd"**. Optionally add a bullet:

```
• Diagnosed and resolved hardware and software issues across diverse systems, delivering prompt technical support and maintaining high client satisfaction.
```

Leave **Event Manager for Metaverse (UiTM, Jul 2023)** unchanged.

---

## 4. Projects

Suggested for you: add 3 missing projects so LinkedIn matches the resume.

### 4a. REWRITE + RENAME existing "F1 Race Pace Analytics"

Rename project → **Box-Box Analytics: F1 Race Pace Dashboard**. Replace description:

```
Interactive F1 race-pace dashboard built with Streamlit using official FastF1 timing data — race pace comparison, tyre degradation, pit-stop timelines, and driver metrics. ETL pipeline (FastF1 → PostgreSQL/Supabase) upserts 42,300+ lap records across 38 races spanning the 2025–2026 seasons, then feeds a Power BI dashboard via ODBC with custom DAX measures. Includes cached data loading, reusable analytics functions, dual-source fallback (live API vs warehouse), automated tests, and dark-mode theming.

GitHub: github.com/DNIMUZ/f1-race-pace-analytics
```

### 4b. ADD: Kelana Jaya LRT Insights Dashboard

```
Public insights dashboard for the Kelana Jaya LRT line combining official data.gov.my ridership (2019–2026) with 800+ public Threads posts classified into crowding, delay, disruption, and other signal categories. Bulk collection pipeline (Apify SSR, ~300 curated queries) with five-stage filtering into SQLite; weekday seasonality, anomaly detection, lagged correlation, and a ridge forecast reported with holdout MAE/MAPE/RAE. Privacy-first public build reads only aggregate statistics; 51 automated tests cover pipeline, API, and dashboard.

GitHub: github.com/DNIMUZ/lrt-kelana-jaya-monitor
```

### 4c. ADD: Meko & Lily Cat Classifier

```
Fine-tuned MobileNetV2 on 5,166 privacy-stripped images (macro-recall early stopping + occlusion augmentation) to distinguish two family cats from any other cat — 0.994 validation accuracy, 0.984 macro recall. Fixed a repeated mislabel by adding a hard-negative other-cat class, lifting an unseen 7-photo holdout from 3/7 to 5/7. Streamlit app with YOLOv8 detection plus snapshot and live-webcam (WebRTC) modes.

GitHub: github.com/DNIMUZ/meko-lily-classifier
```

### 4d. ADD: Personal Portfolio

```
Responsive personal portfolio site in vanilla HTML, CSS, and JavaScript with dark/light theme and premium scroll-reveal animations following animation standards (prefers-reduced-motion, touch-aware hover). Deployed as a Cloudflare Workers static-asset project with custom routing and asset-ignore settings.

GitHub: github.com/DNIMUZ/portfolio
```

Leave the **Student Enrollment Rate Malaysia 2016–2020** project as-is (kept on your profile).

---

## 5. NOT CHANGING (per your decision)

The following sections stay **exactly as they are** on LinkedIn — do not edit anything in them:

- **Education** (APU ACDSP, UiTM BSc, UiTM Diploma)
- **Licenses & certifications** (10 entries — including the duplicate PCEP entry and "Data Management (APU)", left untouched)
- **Skills** (49)
- **Courses** (42)
- **Test scores** (MUET Band 4)
- **Languages** (English / Malay / French)