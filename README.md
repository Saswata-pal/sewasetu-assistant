# Sewa Setu Assistant
 
AI-assistant layer for the Sewa Setu old-age pension portal (Department of Social
Welfare, Government of Purvanchal). The portal remains the system of record. This
repo adds two separate MCP servers, one for applicants and one for block officers,
plus personas, evals and a dashboard.
 
## What is in the repo
 
| Folder | Purpose |
| --- | --- |
| `app/` | Flask portal, OAuth 2.1 authorization server, agent API, templates, nightly job |
| `mcp_servers/` | `citizen/`, `officer/` and `common/` (token checks, portal client, config) |
| `evals/` | Persona definitions, an MCP-client runner and its output |
| `dashboard/` | The page served at `/eval-dashboard` |
| `smsgw/` | Simulated SMS gateway (OTPs and notifications) |
| `seed/` | `seed.sql`, a snapshot of about 100k applications |
| `tests/` | Unit tests for the agent API, auth, runner and dashboard |
 
## Live deployment
 
| Item | URL |
| --- | --- |
| Portal | https://sewasetubharat.work.gd/ |
| Citizen MCP (streamable HTTP) | https://sewasetubharat.work.gd/citizen/mcp |
| Officer MCP (streamable HTTP) | https://sewasetubharat.work.gd/officer/mcp |
| Eval dashboard | https://sewasetubharat.work.gd/eval-dashboard |
| OAuth discovery | https://sewasetubharat.work.gd/.well-known/oauth-authorization-server |
 
Connect with Claude Code, then run `/mcp` to sign in:
 
```bash
claude mcp add --transport http citizen https://sewasetubharat.work.gd/citizen/mcp
claude mcp add --transport http officer https://sewasetubharat.work.gd/officer/mcp
```
 
Citizens sign in with mobile and OTP. Officers sign in with the departmental
login (credentials were provided in the application form).
 
## Quick start
 
1. Copy `.env.example` to `.env` and set `ADMIN_PASSWORD`.
2. Start everything:
```bash
docker compose up --build
```
 
| Service | URL |
| --- | --- |
| Portal | http://localhost:8000 |
| Status portal (mobile + DOB as `DDMMYYYY`) | http://localhost:8000/status |
| Departmental login (`admin`) | http://localhost:8000/admin |
| SMS gateway console | http://localhost:8000/__gateway/ |
| Citizen MCP | http://localhost:8001/mcp |
| Officer MCP | http://localhost:8002/mcp |
| Eval dashboard | http://localhost:8000/eval-dashboard |
 
OTPs appear in the gateway console after a simulated 1 to 4 second delay. The
inbox is also available as JSON at `/__gateway/api/messages?to=<mobile>`.
Postgres loads `seed/seed.sql` on first boot.
 
## Deploying
 
Set these to the exact public HTTPS addresses before going live:
 
```bash
PUBLIC_BASE_URL=https://sewasetubharat.work.gd \
CITIZEN_RESOURCE_URL=https://sewasetubharat.work.gd/citizen/mcp \
OFFICER_RESOURCE_URL=https://sewasetubharat.work.gd/officer/mcp \
ADMIN_PASSWORD=choose-a-password \
docker compose up --build -d
```
 
`PUBLIC_BASE_URL` is written into tokens and discovery documents, so a wrong value
stops clients from finding the sign-in page. A token's audience must match the
resource URL it was issued for, character for character.
 
`MCP_ENABLED_BLOCKS` is a comma-separated allowlist. By default all six portal
blocks are on: Sonari, Rajapara, Dhemaji Pathar, Borgaon, Namti and Khelua. The
list applies on the server side to agent submissions, the officer queue, case
lookup and decisions. The normal web portal is not affected.
 
## Design decisions
 
- **Two servers, two audiences.** A citizen's assistant never connects to the
  officer endpoint, so officer tools cannot appear in its tool list.
- **Identity comes from the token, not from the model.** Tools never accept a
  mobile number from the caller. The citizen's mobile is read from the verified
  token's `sub`, so one citizen cannot act on another's record.
- **Every token is checked on every call:** signature (via the portal's JWKS),
  issuer, audience, role and scope.
- **The portal's rules are not duplicated.** Submissions go through the portal's
  own validation (age 60+, required fields, document present, open scheme window,
  one active application per mobile, IFSC format). The MCP layer cannot bypass them.
- **Consent is explicit.** Submitting and withdrawing both require the user to
  confirm.
- **The assistant does not judge documents.** It treats the age-proof file as
  opaque. Only an officer verifies it.
## Tools
 
### Citizen server
 
| Tool | What it does |
| --- | --- |
| `pension_scheme_information` | Current rules and enabled blocks |
| `submit_pension_application` | Submits for the signed-in mobile. Needs declaration confirmation and an age-proof file (PDF, JPG or PNG, up to 5 MB) |
| `check_my_application` | Latest application: fields, document availability, status, decision details, audit trail (file contents are not returned) |
| `withdraw_application` | Withdraws one of the citizen's own pending applications, after confirmation. Logged, and the citizen may reapply |
 
### Officer server
 
| Group | Tools |
| --- | --- |
| Queue and cases | `list_pending_applications`, `review_application`, `search_applications`, `get_applicant_history` |
| Decisions | `decide_on_application`, `batch_decide_applications` (up to 50 cases, reason required) |
| SLA | `list_sla_risk_applications`, `list_deemed_approved_applications` |
| Fraud checks | `check_duplicate_claims`, `verify_bank_details` |
| Documents and notes | `get_application_document` (sensitive, returned as base64), `add_field_verification_note` |
| Flags | `reassign_or_flag_case` (audit-note flags only, no routing, does not pause deemed approval) |
| Reporting | `get_queue_summary`, `get_village_breakdown` |
 
Notes for officers and assistants:
 
- Duplicate matches are leads for review, not proof of fraud.
- Bank checks validate account and IFSC format only. They do not contact a bank
  or a closed-branch registry.
- Responses should report only fields the tools returned.
- The queue summary counts `APPROVED`, `DEEMED_APPROVED`, `REJECTED` and
  `WITHDRAWN` separately.
Officer access can come from the OAuth flow or from a program token issued at
`/admin/tokens` with the officer MCP URL as its audience. Tokens must never be
shared between citizens and officers.
 
## Evaluation
 
`evals/personas.json` holds the synthetic citizens. The page at `/eval-dashboard`
shows those personas next to a live, read-only count of application statuses from
the portal database. It does not show applicant identities, and it needs no
tokens to view.
 
Current limits, stated plainly:
 
- The database counts are real portal data. They are not evidence that an
  assistant completed any persona's scenario.
- `evals/run_evals.py` makes real streamable-HTTP MCP calls and verifies Postgres
  afterwards. It does not drive a conversational model through the personas.
- The runner creates and approves a synthetic application, so use it only on a
  disposable evaluation database with fresh citizen and officer tokens. Never put
  live tokens in source control or in the results file.
Run the unit tests with `pytest tests/`.
 
## Portal as an OAuth 2.1 server
 
The portal lets third-party applications act for a citizen (scope `citizen`) or a
block officer (scope `officer`) after that person signs in and consents.
Applications never see OTPs or passwords.
 
| Item | Endpoint |
| --- | --- |
| Discovery (RFC 8414) | `/.well-known/oauth-authorization-server` |
| Client registration (RFC 7591) or metadata-document `client_id` | `/oauth/register` |
| Authorization (code + PKCE S256, `resource` becomes the audience, RFC 8707) | `/oauth/authorize` |
| Tokens | `/oauth/token` |
| Revocation (RFC 7009) | `/oauth/revoke` |
| Signing keys | `/.well-known/jwks.json` |
 
Sessions have a hard end that refreshing cannot extend: 2 hours for citizens and
8 hours for officers, counted from consent. Access tokens last 20 and 30 minutes
respectively. Refresh tokens rotate inside the session. People can end any
sign-in from **Connected applications** in the status portal, or from the admin
dashboard for officers.
 
A receiving service verifies the JWT against the JWKS, confirms `iss` is this
portal and `aud` is its own URL, and reads `scope`, `role` and `sub`
(`citizen:<mobile>` or `officer:<username>`).
 
## Portal behaviour
 
Citizen flow: mobile, OTP, personal details, address, bank details, age-proof
upload, preview and declaration, then an application number. A nightly job
(`app/scripts/deemed_approval.py`, run by cron in the `scheduler` container) marks
any application still pending after the 15-day statutory SLA as deemed approved.
A pending application can be withdrawn from the status portal, after which the
same mobile may apply again. Departmental users can filter, approve or reject
pending applications and view each audit trail.