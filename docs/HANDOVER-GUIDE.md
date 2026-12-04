# AskSam DS Automation — Handover Guide

Everything a new owner needs to understand, run, and maintain this automation.
Read sections 1–5 first (15 minutes). Use sections 8–11 when something breaks.

> **This repo is PUBLIC.** This guide intentionally contains **no secrets** (no API keys, tokens, or
> Apps Script URLs). Those live in the VM `.env` file and with the previous owner. Get them through a
> private channel (see section 4). **Never paste secrets into this repo.**

---

## 1. What this automation does (plain English)

Twice a day it calls a fixed set of **read-only** AskSam v2 API endpoints on production
(`https://asksam.uwc.world`) and checks that each one returns the expected response.

- If everything passes → it quietly updates the dashboard. No email.
- If anything fails → it also emails the team with the failing test, the HTTP status, and the exact
  server response (the "proof"), so the backend team can act on it.

It is a **health monitor**, not a functional test suite. It never writes or deletes data on production.

| Item | Value |
|------|-------|
| API under test | `https://asksam.uwc.world` (AskSam v2) |
| Schedule | Daily at **04:00 IST** and **17:00 IST** |
| Runs on | A Linux VM (cron) |
| Results shown on | GitHub Pages dashboard + failure email (+ Google Sheet, currently broken — see §12) |
| Dashboard | https://shunyalabsai.github.io/asksam-automation/ |
| Repo | https://github.com/Shunyalabsai/asksam-automation |

---

## 2. End-to-end flow

```
VM cron (04:00 + 17:00 IST)
   │
   ▼
scripts/run-rag-api-machine.sh          (name is legacy; it runs the v2 suite)
   1. git fetch + reset --hard origin/main   ← always runs the latest code on GitHub
   2. npm ci
   3. npm run test:ds-api                    ← Playwright, project "asksam-v2-api" (10 tests)
   4. node scripts/generate-dashboard.js     ← builds docs/data/latest.json, history, CSV, proof files
   5. git commit + push docs/ to main        ← GitHub Pages redeploys the dashboard
   6. node scripts/send-email-report.js      ← emails ONLY if a test failed
   │
   ├─► Google Sheet (via Apps Script web app)   ← done by the Playwright reporter during step 3
   ├─► GitHub Pages dashboard (from docs/)
   └─► Failure email (via Apps Script web app) → recipients in REPORT_RECIPIENTS
```

Key consequence of step 1: **to change behaviour, push to `main`.** The VM picks it up on the next
run automatically. Nobody needs to SSH in to deploy code.

---

## 3. What is monitored (the 10 tests)

All tests are in `tests/asksam-v2-api-smoke.spec.ts`. Helpers are in `utils/asksamV2Api.ts`.

| ID | Call | Passes when | If it fails, it usually means |
|----|------|-------------|-------------------------------|
| TC_V2_01 | `GET /health` | 200, `{"Health":"Ok"}` | API app down |
| TC_V2_02 | `GET /redis/health` | 200, `status: healthy` | Redis down (seen before: `Error 111 connecting to localhost:6379`) |
| TC_V2_03 | `GET /vectorstore/health` | 200, `{"Health":"Ok"}` | Vector store down |
| TC_V2_04 | `GET /health/stores` | 200, `neo4j.ok`, `mongo.ok`, `redis.ok` all true | One datastore down (the body says which) |
| TC_V2_05 | `GET /note-fields/manifest` | 200, `total = 53`, exactly 4 sections | Field list changed (**may be an intentional change** → update the test) |
| TC_V2_06 | `GET /clinical-note/{session_id}` | 200, `found: true`, `filled_fields > 0` | Test patient's note was cleared, or Mongo problem |
| TC_V2_07 | `GET /chat-history` | 200, `messages` list with `role/content/timestamp` | Chat store problem |
| TC_V2_08 | `POST /drugs-interaction/graph-fe-user-year` | 200, non-empty `nodes`, `links` list | Neo4j / graph service problem |
| TC_V2_09 | `GET /org-documents/asksam` | 200, `organization_id`, `documents` list, `total_records` number | Org-documents service problem (count of 0 is OK) |
| TC_V2_10 | `POST /generate-note-fields` (1 field, `persist:false`) | 200 NDJSON, 1 line, `value.text` non-empty | AI/LLM backend problem (e.g. Gemini billing 403 seen on 29 Oct 2026) |

### Approved test data (from the AskSam backend team, 27 Oct 2026)

`user_id=714823`, `session_id=6adb50e45724764f6fbb1005`, `registered_id` = same as session id,
`organization_id=asksam`. This is a shared test-team account — **assert on response shape, not on
counts or text**, because manual testers also use it.

### Hard rules (from the backend team — do not break these)

1. **Production only, read-only.** There is no staging backend. Never add a test that writes or deletes.
2. **Never automate these** (they write/delete real data): `/insert-into-context`, `/insert-session-doc`,
   `/insert-into-context-stella`, `/chat`, `/delete-chat`, `/gen-master-patient-summary`,
   `/gen-session-note-summary`, `/clinical-note/submit`, `/note-field/feedback`, `/generate-graph-data`,
   `/ingest-document-url`, any `PUT/PATCH/DELETE /org-documents*`, and `/generate-note-fields` with
   `persist:true` (the API default!). Always send `"persist": false`.
3. **`/gen-chat` is a placeholder** that returns an empty response — do not test it.
4. **Never probe attack-style paths** (`/.env`, `/.git/`, `/.aws/`, `/wp-*`, `/actuator/`, `/phpmyadmin`,
   `/index.php`). The server treats them as an attack and blocks the calling IP for about an hour.
5. **Rate limits (per IP):** generation endpoints 30/min; health 600/min; everything else 120/min.
   Over the limit returns `429` — wait 60 seconds.
6. **Run the AI check (TC_V2_10) outside Sydney clinic hours** — not between **03:30 and 11:30 IST** —
   because it shares AI capacity with clinicians. The code enforces this automatically (see §7).
7. Some old routes return **HTTP 200 with an error message** (e.g. `{"message":"Invalid ID"}`). Always
   assert on the body, not only the status code.
8. If an upstream service (on-append, NeoGraph, etc.) is down, the host returns `503` with
   `{"detail":"upstream service unavailable","service":"..."}` — that tells you whose problem it is.

The full 47-endpoint reference from the backend team is in `docs/api-reference/`. The coverage list
(what is automated vs. deliberately excluded) is `docs/api-reference/coverage-asksam-v2.md`.

---

## 4. Systems, accounts and access you must take over

Do this checklist **first**. Several pieces are currently tied to the previous owner's personal accounts.

| # | System | What it is used for | What to take over |
|---|--------|--------------------|-------------------|
| 1 | **GitHub org `Shunyalabsai`**, repo `asksam-automation` | Code, dashboard hosting (Pages from `/docs` on `main`) | Admin/write access for you |
| 2 | **Linux VM** (host/user are in `docs/automation-server.md`) | Runs cron. Code in `~/asksam-automation`, Node 20 via nvm | Your SSH key added to the VM; confirm you can log in |
| 3 | **VM git credential** | The VM pushes dashboard commits over HTTPS using a stored token (`~/.git-credentials-asksam-automation`) | ⚠ The token belongs to the previous owner's GitHub account. If that account loses access or the token is revoked, **dashboard pushes silently stop**. Replace it with a token/service account you control (§10.8). Deploy keys are disabled in this org, which is why HTTPS is used |
| 4 | **Google Apps Script — email sender** | Sends failure emails. Code reference: `scripts/google-apps-script-email.js` | Deployed under `saira@shunyalabs.ai`; **the From address is whichever account owns the deployment.** Move ownership or redeploy under the account you want as sender |
| 5 | **Google Apps Script — Sheet writer** | Writes results to the Google Sheet. Code reference: `scripts/google-apps-script-sheet.js` | ⚠ Currently returns **404** (§12). Needs redeploying |
| 6 | **Google Sheet** | Test-coverage report (tab `test-coverage`) | Edit access; bound Apps Script project |
| 7 | **VM `.env` file** | All config and secrets | Get the current values from the previous owner via a **private** channel (password manager) |
| 8 | **AskSam backend team** | Owner of `asksam.uwc.world` | Contact: **Ahiri Mukherjee** (`ahiri@shunyalabs.ai`) for API questions, auth key, new endpoints |

---

## 5. Repository map

```
tests/asksam-v2-api-smoke.spec.ts   ← THE active suite (TC_V2_01…10)
utils/asksamV2Api.ts                ← base URL, test IDs, x-api-key header, clinic-hours logic
utils/apiProof.ts                   ← captures request/response "proof"; retry on 502/503/504
utils/google-sheets-reporter.ts     ← Playwright reporter that pushes rows to the Sheet
scripts/run-rag-api-machine.sh      ← the cron entry script (name is legacy)
scripts/generate-dashboard.js       ← builds dashboard data from the Playwright JSON report
scripts/send-email-report.js        ← failure-only email
scripts/google-apps-script-*.js     ← REFERENCE copies of the two Google scripts (not executed here)
playwright.config.ts                ← projects; "asksam-v2-api" is the active one
docs/index.html                     ← the dashboard page (served by GitHub Pages)
docs/data, history, exports, artifacts ← auto-generated each run (committed by the VM)
docs/api-reference/                 ← backend team's API pack + our coverage list
docs/automation-server.md           ← VM runbook   ·  docs/vm-automation-migration-guide.md ← VM setup
.env.example                        ← every config variable with defaults (no secrets)
```

**Legacy, NOT on the schedule any more** (kept for manual use only): `rag-api-smoke`
(`rag.uwc.world`, API v1), `clinical-notes-api-smoke`, `assistant-api-smoke`, `asr-api-smoke`, and all
the UI specs (expert dashboard, appointments, CCOP signup, letter template…). The v1 service
(`rag.uwc.world`) is still live; the backend team said to keep monitoring it **until it is formally
retired** — but since 27 Oct 2026 this project's schedule covers v2 only. Confirm with the team whether
v1 monitoring is still wanted.

---

## 6. Configuration (`.env` on the VM)

Variable **names only** — values come from the VM `.env`. Template: `.env.example`.

| Variable | Purpose | Notes |
|----------|---------|-------|
| `GOOGLE_APPS_SCRIPT_URL` | Sheet-writer web app | Currently dead (404) — §12 |
| `EMAIL_WEB_APP_URL` | Email-sender web app | Working |
| `REPORT_FROM_EMAIL` | Sender address sent to the email script | `saira@shunyalabs.ai`; actual From is decided by the Apps Script owner account |
| `REPORT_RECIPIENTS` | Comma-separated failure-email recipients | See §10.3 |
| `GOOGLE_SHEETS_URL` | Link shown as "View Sheet" in the email | Optional |
| `DASHBOARD_PAGES_URL` | Link shown as "View Dashboard" in the email | `https://shunyalabsai.github.io/asksam-automation/` |
| `ASKSAM_V2_BASE_URL` | v2 host | Default `https://asksam.uwc.world` |
| `ASKSAM_V2_API_KEY` | `x-api-key` header value | **Empty today** — APIs are open. See §10.5 |
| `ASKSAM_V2_USER_ID`, `_SESSION_ID`, `_REGISTERED_ID`, `_ORGANIZATION_ID` | Approved test data | Defaults in code match §3 |
| `ASKSAM_V2_INCLUDE_AI` | `false` skips TC_V2_10 entirely | Default `true` |

Other variables in `.env.example` (`BASE_URL`, `TEST_EMAIL`, `RAG_API_*`, `ASR_*`, …) belong to the
legacy packs and are not needed for the scheduled v2 run.

---

## 7. Schedule and timing

Cron on the VM (VM clock is **UTC**; IST = UTC + 5:30):

| IST | UTC (cron) | Command |
|-----|-----------|---------|
| 04:00 | `30 22 * * *` | `npm run automation:run-rag-api` |
| 17:00 | `30 11 * * *` | `npm run automation:run-rag-api` |

Log file on the VM: `~/automation-cron-asksam-rag-api.log`.

**Important quirk — the 04:00 IST run never executes TC_V2_10.** 04:00 IST falls inside the
03:30–11:30 IST "clinic hours" window, so the AI check is *skipped* by design. Result: the morning run
shows **9 passed, 1 skipped (90%)** on the dashboard; the 17:00 IST run shows 10/10 (100%). A "90%" with
**0 failed** is therefore normal for the morning run, not a problem. The dashboard shows only the
**latest** run, so it flips between the two during the day.

(If you want the AI check to also run in the morning you would have to change the schedule to a time
outside 03:30–11:30 IST — agree that with the backend team first.)

---

## 8. Your daily / weekly routine

**Daily (2 minutes)**
1. Open the dashboard. Latest run should be recent (within ~12h) and show 0 failed.
2. If you received a failure email, follow §9.

**Weekly**
1. On the VM, confirm cron ran: `tail -n 60 ~/automation-cron-asksam-rag-api.log` — look for
   `Dashboard data pushed.` and `Done (AskSam v2 read-only only)`.
2. Confirm GitHub shows recent commits titled `Update AskSam v2 dashboard — …`. **No commits for a day
   = the push is broken** (§11).
3. Check VM disk space (`df -h ~`) — the log file grows over time (~7 MB now; rotate or truncate it
   occasionally).

**Monthly**
- Check with the backend team for API changes, enabling of `x-api-key`, or retirement of `rag.uwc.world`.

---

## 9. When you get a failure email

The email lists failing tests and links to the dashboard. Do this:

1. **Open the dashboard** → click the failed test → read the **API proof** (URL, status, response body).
2. **Re-check live, right now** (no email is sent by this command):
   ```bash
   npm run test:ds-api
   ```
   or a single call, e.g. `curl -sS https://asksam.uwc.world/redis/health`.
3. **Decide who owns it:**

   | What you see | Meaning | Action |
   |--------------|---------|--------|
   | 503 + `service unavailable` / Redis `Connection refused` / Mongo or Neo4j `ok:false` | Backend infrastructure down | Send proof to the AskSam backend team (Ahiri) |
   | `value: null` with `LLMError … 403 … billing` | LLM provider billing/quota | Tell the backend team; it is not an automation bug |
   | 401 `{"detail":"unauthorised"}` | `x-api-key` has been switched on | Set `ASKSAM_V2_API_KEY` (§10.5) |
   | 429 | Rate-limited | Wait 60s; check nothing else is hammering from the VM's IP |
   | 404 / route-not-found / unexpected shape | API changed | Compare with the backend team's pack; update the test (§10.6) |
   | Only TC_V2_05 fails (`total` ≠ 53) | Field list changed, likely intentional | Confirm with the team, then update the expected value |
   | TC_V2_06 `found:false` | Test patient's note removed | Ask the backend team to restore or provide a new test session |
   | Timeouts / 502 / 504 | Gateway or overload | Re-run in a few minutes; the tests already retry gateway errors |

4. **Send the backend team** the failing test, the endpoint, status, and body (copy from the dashboard
   proof). Template:
   > Hi team, AskSam v2 automation shows `<TEST_ID>` failing: `<METHOD> <URL>` returned `<STATUS>`:
   > `<response body>`. Run time: `<IST time>`. Dashboard: <dashboard URL>. Please check `<component>`.
5. When they say it is fixed, re-run `npm run test:ds-api` and, if green, tell them it is confirmed.
   (The next scheduled run will refresh the dashboard; see §10.1 to refresh it immediately.)

> **A failure email does not mean the automation is broken** — it usually means the backend is. A broken
> *automation* looks like: no dashboard commits, no emails when expected, or `Failed to…` errors in the log.

---

## 10. Runbooks (how to do common things)

### 10.1 Run it manually
- **Check only — safe, sends no email, changes no dashboard:**
  ```bash
  npm run test:ds-api
  ```
- **Full pipeline on the VM without pushing:** `AUTOMATION_SKIP_GIT_PUSH=true npm run automation:run-rag-api`
  (⚠ still sends the failure email if something fails)
- **Full pipeline including dashboard push:** `npm run automation:run-rag-api`
- ⚠ **Never run `npm test` for a "quick check".** It runs the *entire* legacy UI suite, regenerates the
  dashboard from that (overwriting it with unrelated results) and **sends a failure email**. This
  happened once on 30 Sep 2026.

First-time local setup: `cp .env.example .env`, `npm ci`, then `npm run test:ds-api`
(no browser needed for the API suite).

### 10.2 Change the schedule
SSH to the VM → `crontab -e` → edit the two lines (remember UTC). Update §7 and
`docs/automation-server.md` afterwards.

### 10.3 Change email recipients
Edit on the VM (this is what is actually used):
```bash
cd ~/asksam-automation
sed -i 's|^REPORT_RECIPIENTS=.*|REPORT_RECIPIENTS=a@shunyalabs.ai,b@shunyalabs.ai|' .env
grep '^REPORT_RECIPIENTS=' .env
```
Also update `.env.example` and the list in `docs/automation-server.md` in git so docs match.
Current list (Oct 2026): arti, saira, sb, ritu, saheb, ahiri (all `@shunyalabs.ai`).

### 10.4 Change the sender (From) address
The From address is the **Google account that owns the email Apps Script deployment** — not a setting in
this repo. To change it: sign in as the desired account at script.google.com → paste
`scripts/google-apps-script-email.js` → *Deploy → New deployment → Web app* (Execute as: **Me**, Access:
**Anyone**) → copy the new URL → set `EMAIL_WEB_APP_URL` in the VM `.env`. Verify with
`curl <url>` — it should answer `{"ok":true,"message":"Use POST to send email.",...}`.

### 10.5 Turn on the API key (`x-api-key`) when the backend enables auth
The backend team will share a key. Then on the VM: set `ASKSAM_V2_API_KEY=<key>` in `.env`. No code
change is needed — the tests send `x-api-key` automatically when the variable is non-empty. Health
endpoints stay open; every other endpoint then needs the key.

### 10.6 Add or change a test
1. Check the endpoint is **read-only and allowed** (§3 rules). If unsure, ask the backend team.
2. Edit `tests/asksam-v2-api-smoke.spec.ts` — copy an existing test. Always call `attachApiProof(...)`
   **before** the `expect()`s so proof is saved even when the test fails.
3. Run `npm run test:ds-api` locally until green.
4. Update `docs/api-reference/coverage-asksam-v2.md` and the table in §3.
5. `git push` to `main`. The VM uses it on the next run.

Test IDs must look like `TC_V2_11 - <description>` — the dashboard/Sheet parse that pattern.

### 10.7 Change test data (user/session/org)
Only with the backend team's approval. Update the `ASKSAM_V2_*` variables in the VM `.env` (and the
defaults in `utils/asksamV2Api.ts` + §3 of this guide).

### 10.8 Replace the VM's GitHub credential (do this at handover)
1. Create a token (fine-grained, repo `asksam-automation`, **Contents: Read & write**) under an account
   or service account the team controls.
2. On the VM:
   ```bash
   cd ~/asksam-automation
   printf 'https://x-access-token:%s@github.com\n' '<NEW_TOKEN>' > ~/.git-credentials-asksam-automation
   chmod 600 ~/.git-credentials-asksam-automation
   git remote get-url origin        # must be the https://github.com/Shunyalabsai/asksam-automation.git URL
   git fetch origin main && git push --dry-run origin HEAD:main   # must succeed
   ```
3. (Optional/better) If the org later allows deploy keys, switch to an SSH deploy key —
   `docs/vm-automation-migration-guide.md` §6–8.

### 10.9 Fix the Google Sheet updates (currently broken)
1. Open the Google Sheet → *Extensions → Apps Script* → paste `scripts/google-apps-script-sheet.js`.
2. *Deploy → New deployment → Web app* (Execute as: **Me**, Access: **Anyone**) → copy the URL.
3. Set `GOOGLE_APPS_SCRIPT_URL=<url>` in the VM `.env`.
4. Test: next run's log should no longer say `Failed to update Google Sheets: HTTP 404`.

### 10.10 Refresh the dashboard right now
`npm run automation:run-rag-api` on the VM (also emails on failure), or locally:
`npm run test:ds-api && node scripts/generate-dashboard.js`, then commit and push `docs/data docs/history
docs/exports docs/artifacts`. Remember the dashboard shows only the **latest** run.

### 10.11 Re-enable a legacy pack
They still exist: `npm run test:rag-api`, `test:clinical-notes-api`, `test:assistant-api`, `test:asr-api`.
To put one back on the schedule, add its Playwright project to the `test:ds-api` script in
`package.json`. ⚠ Do **not** re-enable the Clinical Notes `insert-into-context` test — it writes to the
patient record (backend team rule). Some legacy tests need `playwright/.auth/ds-api-headers.json` and
`ASR_API_KEY`, which exist only on the VM.

### 10.12 View VM logs / state
```bash
tail -n 100 ~/automation-cron-asksam-rag-api.log
crontab -l
cd ~/asksam-automation && git log -3 --oneline
source ~/.nvm/nvm.sh && nvm use 20 && node -v     # must be v20.x
```

---

## 11. Troubleshooting the automation itself

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| No new dashboard commits for >12h | Cron not running, VM down, or git push failing | `crontab -l`; `tail` the log; look for `git push` errors → §10.8 |
| Log: `Authentication failed` / `could not read Username` on push | VM git token revoked/expired | §10.8 |
| Log: `SyntaxError: Unexpected token '?'` | Wrong Node version (older than 20) | Cron line must `nvm use 20` — don't edit it out |
| Log: `Failed to update Google Sheets: HTTP 404` | Sheet web-app URL dead | §10.9 (already happening — §12) |
| Failures in email but you can't reproduce | Transient / backend recovered | Run `npm run test:ds-api`; compare with proof timestamp |
| Email not received | Wrong `EMAIL_WEB_APP_URL`, Apps Script quota, spam folder, address typo | `curl "$EMAIL_WEB_APP_URL"` must return `ok:true`; check `REPORT_RECIPIENTS` |
| Email sent from the wrong address | Apps Script deployed under another account | §10.4 |
| Dashboard shows 90% with 0 failed | 04:00 IST run skips TC_V2_10 (clinic hours) | Expected — §7 |
| `429` responses | Rate limit / too many manual runs | Wait 60s |
| IP blocked (everything times out) | A request hit an attack-style path | Wait ~1 hour; never add such probes |
| `browserType.launch: Executable doesn't exist` | Playwright browser not installed (only legacy UI tests need it) | `npx playwright install chromium` — or just don't run UI tests |
| Dashboard page 404 | Pages not enabled | Repo → Settings → Pages → Source: *Deploy from a branch*, `main`, folder **`/docs`** |
| Everything green but dashboard stale | Push failing silently | §10.8, check log for `Dashboard data pushed.` |

---

## 12. Known issues and open items (as of 4 Dec 2026)

| # | Issue | Impact | Owner action |
|---|-------|--------|--------------|
| 1 | **Google Sheet web-app URL returns 404** — every run logs `Failed to update Google Sheets: HTTP 404` (confirmed on the VM, 4 Dec 2026) | The Google Sheet is **not being updated**. Dashboard and emails work fine | Redeploy the Sheet Apps Script and update `GOOGLE_APPS_SCRIPT_URL` (§10.9). Decide if the Sheet is still needed |
| 2 | VM pushes to GitHub using a token from the previous owner's personal account | Dashboard updates stop if that token/account goes away | Replace the credential (§10.8) |
| 3 | Email sender is tied to `saira@shunyalabs.ai` | Emails break/From changes if that account is removed | Move ownership or redeploy (§10.4) |
| 4 | 04:00 IST run always skips TC_V2_10 | Morning dashboard shows 90%; AI check runs once a day (17:00 IST) | Accept, or agree a different schedule with the backend team |
| 5 | The repo is **public**, and `docs/automation-server.md` / the migration guide contain the VM user@IP and test IDs | Information exposure | Consider making the repo private or removing the VM host from docs (Pages then needs a plan that supports private repos) |
| 6 | Script/command names are legacy (`automation:run-rag-api` runs the **v2** suite) | Confusing | Optionally rename later; keep cron and `package.json` in sync if you do |
| 7 | `rag.uwc.world` (v1) no longer monitored by schedule | v1 outages not detected | Confirm with the backend team whether v1 is retired |
| 8 | VM log file grows without rotation | Disk fills eventually (46 GB free today) | Add logrotate or truncate occasionally |
| 9 | `x-api-key` not yet enabled on the backend | None today | When enabled, do §10.5 |

---

## 13. History — how it got here

| When | What changed |
|------|--------------|
| Mid-2026 | Project built: Playwright + dashboard + Google Sheet + failure email + VM cron (originally UI tests plus RAG API smokes) |
| Jun–Sep 2026 | Added API "proof" capture (pass **and** fail), Clinical Notes / Assistant / ASR API smokes, retry on gateway errors, email recipients updated several times, cron moved 2h → 4h → twice daily |
| 24 Aug 2026 | Migrated repo to **Shunyalabsai/asksam-automation**, new Pages URL, VM re-cloned; cron set to 04:00 + 17:00 IST |
| 7 Sep 2026 | Failure emails sent **from** `saira@shunyalabs.ai` (new email Apps Script deployment) |
| 30 Sep 2026 | Redis outage on `rag.uwc.world` detected by automation (503, port 6379 refused); recovered same day |
| 26–27 Oct 2026 | Backend team (Ahiri) shared AskSam v2 API pack (47 endpoints) and the rules in §3 |
| 27 Oct 2026 | Scheduled monitoring switched to **AskSam v2 only** (10 read-only tests). Old packs left in repo but off schedule |
| 29 Oct 2026 | TC_V2_10 briefly failed (Gemini billing 403 on the backend), recovered; fixed assertion for omitted `stored` field |
| 4 Dec 2026 | This handover guide written |

---

## 14. Handover checklist (tick each)

- [ ] I can log in to GitHub with write access to `Shunyalabsai/asksam-automation`
- [ ] I can SSH to the VM and read `~/automation-cron-asksam-rag-api.log`
- [ ] I have the VM `.env` values via a private channel (never in git/chat history that others can see)
- [ ] I ran `npm run test:ds-api` locally and saw it pass
- [ ] I replaced the VM GitHub credential with one I control (§10.8)
- [ ] I own (or have access to) the email Apps Script deployment and know how to redeploy (§10.4)
- [ ] I fixed or consciously retired the Google Sheet integration (§10.9)
- [ ] I am on the failure-email recipient list (§10.3) and know how to read a failure (§9)
- [ ] I have the backend contact (Ahiri Mukherjee) for API issues and the future `x-api-key`
- [ ] I read the hard rules in §3 — especially: **read-only, `persist:false`, never `npm test` for a quick check**
