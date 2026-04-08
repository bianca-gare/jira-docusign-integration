# Jira ↔ DocuSign: Document Signing Automation

> **Architecture:** 100% Serverless · **Language:** Python 3.9+ · **Runtime:** Bitbucket Pipelines

A serverless automation that connects **Jira** to **DocuSign** — sending signature envelopes automatically when a card is created, and moving tickets to "Approved" as soon as the document is signed.

---

## Business Problem

A team required stakeholders to sign documents as part of a Jira workflow. The process was manual: someone had to identify the right person, send the DocuSign envelope by hand, monitor the signing status, and then update the Jira card.

This created delays, missed follow-ups, and no traceability between the signed document and the ticket.

**Impact after implementation:**
- 100% of envelope sending and status tracking automated
- Jira card updated automatically when document is signed — no manual monitoring
- Envelope ID stored directly on the Jira card for full traceability
- Scheduled status check runs automatically — no human intervention required

---

## Architecture

Two independent flows handle the full lifecycle:

```
Card created/updated in Jira
        │
        ▼
Jira Automation triggers Bitbucket Pipeline (default)
        │
        ▼
automation.py → Fetches reporter from Jira → Sends DocuSign envelope (JWT auth)
        │
        ▼
Saves Envelope ID to Jira custom field + Posts confirmation comment
        │
        ▼
  (awaiting signature)
        │
        ▼
Scheduled pipeline runs check_status.py
        │
        ▼
Queries DocuSign envelope status
        │
        ├── completed → Transitions card to "Approved" + Posts comment
        └── pending   → Logs current status, waits for next check
```

---

## Flow 1: Envelope Sending — `automation.py`

Triggered by Jira Automation when a card is created or reaches a specific status.

1. Fetches the **card reporter** (name and email) from Jira REST API
2. Authenticates to DocuSign via **JWT (RS256)** using an RSA private key
3. Sends an **envelope** using a pre-configured DocuSign template, assigning the reporter as the signer
4. Saves the **Envelope ID** to a custom field on the Jira card
5. Posts a **comment** on the card confirming the envelope was sent

---

## Flow 2: Status Check — `check_status.py`

Runs automatically on a Bitbucket Pipeline schedule.

1. Queries Jira for all cards with an Envelope ID and status "Awaiting signature"
   (or checks a specific card if `JIRA_ISSUE_KEY` is provided)
2. Queries the **envelope status** via DocuSign API
3. If `completed` → transitions the card to **"Approved"** and posts a comment
4. If still pending → logs the current status and waits for the next run

---

## Tech Stack

- **Jira Automation** — Send Web Request (pipeline trigger)
- **Bitbucket Pipelines** — serverless runtime + scheduled execution
- **Python 3.9+** — integration logic
- **DocuSign eSign API** — envelope sending and status querying
- **JWT (RS256 / RSA private key)** — DocuSign authentication
- **Jira REST API v3** — card data, field updates, comments, transitions

---

## Project Structure

```
jira-docusign-integration/
├── automation.py              # Flow 1: send envelope
├── check_status.py            # Flow 2: check signing status + update Jira
├── bitbucket-pipelines.yml    # Pipeline definitions (default + scheduled)
├── requirements.txt
└── README.md
```

---

## Pipelines

### Default pipeline — envelope sending (triggered by Jira Automation)

```yaml
pipelines:
  default:
    - step:
        script:
          - pip install -r requirements.txt
          - python automation.py
```

### Custom pipeline — scheduled status check

```yaml
custom:
  check-signatures:
    - step:
        script:
          - pip install -r requirements.txt
          - python check_status.py
```

Configure the schedule in: **Bitbucket → Pipelines → Schedules → Add schedule**
Suggested frequency: every 30–60 minutes during business hours.

---

## Environment Variables

All credentials are stored as **Bitbucket repository variables** — never hardcoded.

| Variable | Description | Secured |
|---|---|---|
| `JIRA_URL` | Jira base URL | No |
| `JIRA_EMAIL` | Service account email | No |
| `JIRA_API_TOKEN` | Jira API token | ✅ Yes |
| `JIRA_ISSUE_KEY` | Card key (provided by Jira Automation) | No |
| `DOCUSIGN_INTEGRATION_KEY` | DocuSign Integration Key (Client ID) | No |
| `DOCUSIGN_USER_ID` | DocuSign User ID | No |
| `DOCUSIGN_ACCOUNT_ID` | DocuSign Account ID | No |
| `DOCUSIGN_PRIVATE_KEY` | RSA private key (full content) | ✅ Yes |
| `DOCUSIGN_TEMPLATE_ID` | DocuSign template ID | No |
| `DOCUSIGN_ROLE_NAME` | Signer role name in the template | No |

---

## Jira Automation Rules

The project includes exported Jira Automation rules (`automation-rule-*.json`) that:

- Adjust the card title with the reporter's name on creation
- Trigger the Bitbucket Pipeline automatically on Jira events via **Send Web Request**

---

## DocuSign Authentication

Authentication uses **JWT Grant (RS256)** — the most secure flow for server-to-server integrations:

1. The RSA private key is stored as a secured Bitbucket variable
2. A JWT is generated and signed with the private key
3. DocuSign exchanges the JWT for an OAuth access token
4. All API calls use this token — no interactive login required

This approach is production-safe: no user credentials are exposed, and the token is scoped to the minimum permissions needed.

---

## Dependencies

```
jira==3.6.0
docusign-esign==3.26.0
requests==2.31.0
PyJWT==2.8.0
cryptography==41.0.7
```

```bash
pip install -r requirements.txt
```
