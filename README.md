# n8n Workflows – Job Search Automation

Real, published n8n workflows that I built and use for my own job search.
Each folder contains the exported workflow (`workflow.json`) and a screenshot.

| Workflow | What it does | Nodes |
|---|---|---|
| [LinkedIn Job Alerts Matcher](linkedin-job-alerts-matcher/) | Reads LinkedIn job-alert emails, lets OpenAI score each job 1–10 against my profile and emails me only the matches with score ≥ 7 | Gmail Trigger → OpenAI → IF → Gmail |
| [Job Rejection Tracker](job-rejection-tracker/) | Detects rejection emails from employers and logs company, position, date and subject to a Google Sheet | Gmail Trigger → OpenAI → IF → Set → Google Sheets |

---

## 1. LinkedIn Job Alerts Matcher

![LinkedIn Job Alerts Matcher](linkedin-job-alerts-matcher/screenshot.png)

- **Trigger:** Gmail, every 15 minutes, only unread mails from `jobalerts-noreply@linkedin.com`
- **AI step:** OpenAI rates the job against my profile (languages, remote/Burgas, no sales/call-centre) and returns structured JSON (`title`, `company`, `score`, `reason`)
- **Logic:** IF `score >= 7` → send me a short summary e-mail; otherwise stop
- **Tested:** live with a real LinkedIn alert (scored 4/10 → correctly filtered out)

## 2. Job Rejection Tracker

![Job Rejection Tracker](job-rejection-tracker/screenshot.png)

- **Trigger:** Gmail, every 30 minutes, unread mails in the inbox
- **AI step:** OpenAI classifies the e-mail and returns JSON `{is_rejection, company, position, date}`
- **Logic:** IF `is_rejection = true` → Set node prepares the row → Google Sheets *Append Row*
- **Tested:** simulated rejection (true branch, row written to the sheet) and a real inbox e-mail (false branch, nothing written)
- **Issue fixed:** the Sheets node could not find the sheet by name (*"Sheet with name … not found"*); solved by selecting the sheet by URL/gid instead of by name and using automatic column mapping

---

## How to use

1. In n8n: **… → Import from File** and choose `workflow.json`
2. Connect your own credentials (Gmail OAuth2, OpenAI, Google Sheets OAuth2)
3. Replace the placeholders `YOUR_EMAIL@example.com` and `YOUR_SHEET_URL`
4. For the tracker, create a Google Sheet with the header row `Date | Company | Position | Email Subject`

No credentials, API keys or personal data are included in the exports.

## Author

Georgi Patronov – Project Manager · QA · AI automation
[LinkedIn](https://www.linkedin.com/in/georgi-patronov-3904a4151) · [GitHub](https://github.com/PatronovGeorgi)
