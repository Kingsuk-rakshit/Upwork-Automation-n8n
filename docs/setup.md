# Setup Instructions

This guide explains how to install, configure, and run the n8n workflow for the Upwork Automation system.

---

## Prerequisites

Make sure you have the following:

- Docker
- n8n installed
- Apify account
- Airtable account
- OpenAI or Groq API key
- Slack workspace & bot token
- Git installed

---

## Docker Installation

```bash
docker run -it --rm \
 -p 5678:5678 \
 -v ~/.n8n:/home/node/.n8n \
 n8nio/n8n
```

Then open:

```text
http://localhost:5678
```

---

## Import Workflow

1. Open **n8n UI**
2. Click **Import**
3. Upload `Upwork-Automation-Enhanced.json`
4. Save the workflow

---

## Configure Credentials

Go to **Credentials** section in n8n and add:

* Apify API Token
* OpenAI or Groq API Key
* Airtable Access Token
* Slack Bot Token

Use `credentials-template.md` as reference.

---

## Running the Workflow

### Manual Run

* Open workflow
* Click **Execute Workflow**

### Scheduled Run

The workflow includes a **Schedule Trigger** configured to:

```text
Run every 8 hours
```

You may modify this from the Schedule Trigger node.

---

## Output

The workflow will:

* Scrape Upwork jobs
* Filter and analyze with LLM
* Store qualified leads in Airtable
* Send notifications to Slack

---

## Troubleshooting

| Issue             | Fix                   |
| ----------------- | --------------------- |
| n8n not starting  | Check Node version    |
| API errors        | Verify credentials    |
| Slack not sending | Check bot permissions |
| Empty results     | Adjust filters        |

---

## Recommended

* Use Docker for production
* Rotate API keys regularly
* Use Airtable views for clean dashboards

---
