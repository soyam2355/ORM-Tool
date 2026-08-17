# ORM Platform

Operational Risk Management incident-reporting web app built on Google Apps Script. A 10-state workflow (Open → Resolved) with a 26-field root-cause-analysis module, a 30-working-day SLA, allowlist-based role access for three roles, automated email triggers, a timestamped audit log, and a live dashboard with KRI cards and a risk heatmap.

## Project structure

```
src/
  Code.gs           doGet() + workflow / RCA / SLA / email / audit logic
  appsscript.json   manifest (V8, IST, domain-restricted web app)
  Index.html        dashboard: incident form + KRI cards + risk heatmap
```

## OAuth scopes

The manifest requests exactly what the app uses:

- `spreadsheets.currentonly` — read/write the bound Sheet (incident store + audit log)
- `script.send_mail` — automated email triggers on state changes
- `userinfo.email` — allowlist role checks via the viewer's email
- `script.external_request` — `UrlFetchApp` for external calls / bundled assets

## Setup

```bash
npm install -g @google/clasp
clasp login
cp .clasp.json.example .clasp.json   # paste your Script ID
clasp push
```

Or create a fresh script:

```bash
clasp create --type webapp --title "ORM Platform" --rootDir ./src
clasp push
```

## Deploy

```bash
clasp deploy --description "v1"
```

Or Apps Script editor → **Deploy → New deployment → Web app**.

- `executeAs: USER_DEPLOYING` — runs under the deployer's account
- `access: DOMAIN` — only Workspace-domain users can open it; `Session.getActiveUser().getEmail()` still returns the visitor, so role checks work

## Notes

- `.clasp.json` is gitignored (holds your Script ID) — commit `.clasp.json.example` instead.
- Before pushing publicly, check `Code.gs` / `Index.html` for hardcoded allowlist emails, role mappings, or real incident data. Make the repo private or move these to a config file if so.
