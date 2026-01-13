# Upwork Automation Workflow (n8n)

## Overview
This project implements an end-to-end automation workflow using **n8n** to discover, evaluate, and prioritize Upwork job listings relevant to automation and AI workflows. The system automatically scrapes recent jobs, scores them using an AI model based on relevance, classifies priority levels, sends real-time alerts for high-value opportunities, and stores structured results in Airtable for proposal readiness.

The workflow is designed to be **production-ready**, fault-tolerant, and easily extensible.

---

## Key Features
- Automated Upwork job scraping using Apify
- AI-based job scoring with:
  - Score (1–10)
  - Priority (High / Medium / Low)
  - Clear reasoning
- Pre-filtering before AI scoring to improve relevance and reduce cost
- Slack alerts for High-priority jobs (non-blocking)
- Airtable integration for lead tracking
- Error detection and logging
- Scheduled execution every 8 hours

---

## Workflow Architecture
High-level execution flow:

```

Schedule Trigger (8h)
→ Apify Job Scraper
→ Field Normalization
→ Pre-filtering (Experience Level)
→ AI Job Scoring
→ Error Detection
→ Slack Alert (High Priority Only)
→ Airtable Record Creation

```

Slack alerts run as a **parallel side-effect** and do not block Airtable persistence.

---

## Technology Stack
- **n8n** – Workflow orchestration (self-hosted)
- **Apify** – Upwork job scraping
- **Groq (LLaMA 3.3 70B)** – AI scoring (used as OpenAI alternative)
- **Airtable** – Lead storage and tracking
- **Slack** – Real-time alerts for high-priority jobs

---

## Setup Instructions
Detailed setup instructions are provided in:

```

docs/setup.md

```

This includes:
- Running n8n locally or via Docker
- Importing the workflow
- Configuring required credentials
- Running the workflow manually and via schedule trigger

---

## Credentials & Security

A credentials template is provided at:

```

docs/credentials-template.md

```

This file lists all required environment variables and API tokens (Apify, Groq/OpenAI, Airtable, Slack) using placeholders only.

---

## Enhancements Implemented
The following mandatory enhancements were implemented:

1. **Pre-filtering Before AI Scoring**
   - Filters jobs by experience level to reduce noise and token usage.

2. **Slack Alerts for High-Priority Jobs**
   - Sends real-time notifications only for High-priority opportunities.
   - Implemented as a parallel branch to avoid blocking data storage.

3. **Improved Error Handling**
   - Error detection logic after AI scoring.
   - Slack notifications for execution failures.
   - “Continue on Fail” enabled for external API nodes.

---

## Validation & Testing
- Workflow runs end-to-end without errors
- Successfully processes more than 10 Upwork job listings
- High-priority jobs trigger Slack alerts
- All jobs (High / Medium / Low) are persisted in Airtable with full AI output
- Error scenarios are detected and logged

---

## Demo
A short demo video (3–5 minutes) demonstrates:
- Workflow execution in n8n
- AI scoring output
- Slack alert for High-priority job
- Airtable record creation


---

## Report
A one-page technical report summarizing issues fixed, sample scored jobs, and future improvements is included as:

```

Upwork Automation Workflow Report.pdf

```

---

## Future Improvements
- Budget-based job filtering
- Duplicate job detection
- AI-generated personalized proposals
- Analytics dashboard for scoring trends
- Retry and rate-limit handling for external APIs

---

## Conclusion
This project demonstrates practical experience with real-world automation workflows, AI integration, debugging, and production readiness. The final system is reliable, extensible, and aligned with industry best practices for automation engineering.

```
