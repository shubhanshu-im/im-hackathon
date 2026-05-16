# Automating OpenProject Fresher-Onboarding Tickets with a Playwright Agent

Every new fresher who joins our team at IndiaMART needs the same set of access provisioned: VPN, GitLab, Kibana, Grafana, Zabbix, Devtron, GCP logging, the right OpenProject buckets, and more. Doing this by hand means re-typing the same Markdown into OpenProject's new-ticket form every time, fighting Angular's reactive forms, and crossing fingers that nothing was forgotten.

We built a Playwright-driven agent that does the whole thing interactively. Here's how it works, and the technical hurdles we hit along the way.

## What the agent does

1. **Launches OpenProject in Chrome** (Playwright MCP, headed, with a persistent user-data-dir so the fresher logs in once and the session sticks across runs).
2. **Pre-flight check**: asks the fresher to log in, waits for "logged in".
3. **Asks which bucket** the ticket should go to. Behind the scenes the agent fetches all available buckets — 177 of them on our instance — from `GET /api/v3/projects?pageSize=500` (HAL JSON, uses the live session cookie). The fresher just picks a name in chat — no URLs to copy, no slugs to remember.
4. **Asks which ticket type**, fetched live per-bucket from `GET /api/v3/projects/<slug>/types`. Server Admin - Marketplace has 7 types: Support, Client Issue, Task, Epic, Suggestion, R & D, Internal.
5. **Reads the team's KT doc** if one is in the working directory, and builds the description from it — every tool, dashboard, repo, bucket, and Google-Doc reference mentioned in the KT becomes one line in the access request. The fresher doesn't have to know names they've never seen before.
6. **Fills the form** with subject + description, **stops before clicking Save**, screenshots the form, and waits for the fresher to type `save it`.

## The technical hurdle: Angular + CKEditor

Our first attempt used raw DOM injection:

```javascript
// Attempt 1: Raw DOM injection (FAILED)
document.querySelector('.ck-content').innerHTML = description;
document.querySelector('.submit-button').click();
```

The text *appeared* on the screen, but OpenProject's description field is a CKEditor contenteditable wrapped in Angular reactive forms. Because no real `input` / `keydown` events fired, Angular saw the field as empty and either no-op'd on Save or wiped the text.

The fix: emit real keystrokes via Playwright so Angular's input listeners fire naturally.

```javascript
const ck = page.locator('.ck-content[contenteditable="true"]');
await ck.focus();
await page.keyboard.type(description, { delay: 10 });
```

In Playwright MCP that's `browser_type` with `slowly: true`. A small `delay` (10 ms per char) is enough to let Angular's change detection run between keystrokes.

## The other hurdle: don't click in the headed browser

We caught this one the hard way. During an early dry-run, a click in the live Chrome window submitted the form before the user had reviewed — and somehow created **two duplicate tickets** (#662441 and #662681), both promptly rejected by the on-call engineer. The fix:

- **Warn the user up-front**: "please don't click in the Chrome window once filling starts".
- **Never auto-click Save** anywhere in the agent's code path. Wait for an explicit `save it` from the user.
- Discard path also has a safety net: when the user says "discard", we navigate away and accept the browser's `beforeunload` confirm via `browser_handle_dialog { accept: true }`.

This is now a hard rule encoded in the agent prompt file and saved as a feedback memory for future Claude sessions.

## Fetching options live instead of asking for URLs

The first iteration of the template asked the fresher to paste the project's URL ("`https://project.intermesh.net/projects/sa/`") so the agent could extract the slug. The fresher pointed out — fairly — that this is an awful UX. They shouldn't need to understand URL anatomy.

The fix: hit OpenProject's HAL API directly from the browser session. It returns every project with `identifier` (slug) and `name`. The agent shows a list, the fresher picks a name in chat, the agent resolves the slug behind the scenes. Same trick for ticket types per bucket.

A subtle gotcha: the OpenProject UI's `/projects?per_page=200` caps at 50 visible rows per page (the dropdown options are 20 and 50). The HAL endpoint, by contrast, happily returns all 177 in one shot with `pageSize=500`. Always prefer the API when you need the full list.

## KT-driven access lists

One of our freshers wouldn't have known to ask for "Devtron access" or "the LMS-ES Kibana Dashboard" — they hadn't seen those names yet. Expecting a fresher to enumerate tools is fragile.

Instead, the agent reads the team's Knowledge Transfer doc (`KT Documentation - <Person>.md`) and extracts every tool, dashboard, repo, and bucket name mentioned in it. The output is a one-line-per-tool bulleted list under `Requested access (per <team> KT) :`.

For the LMS-ES team's KT, the agent extracted:

- VPN (for `*.internal.imutils.com` endpoints)
- SCM / GitLab repo: `scm.intermesh.net/indiamart/soa/lmscontactbook`
- Kibana (Dev + Prod, including Dev Tools)
- LMS-ES Kibana Dashboard: `imkibanaindia.intermesh.net/app/r/s/7DBgd`
- Devtron (Dev + Prod environments)
- Grafana, Zabbix
- GCP Cloud Logging buckets: `lmscontactbook_gke_access_logs`, `lmssearch_application_log*`
- OpenProject bucket dev access for upstream projects (XMPP, Messaging, CSS, Debezium, LMS Elastic)
- LMS ARCH Sheet (Google Doc)

That's everything the fresher needs to be productive on day one, derived automatically.

## What's deliberately *not* in this agent

A truly generic "create any ticket in any bucket" agent needs more design work — different buckets expose different ticket types, different required fields per type, different review workflows. We kept this one scoped to fresher onboarding access requests. The reusable pieces — API-driven option discovery, the slow-keystroke pattern for CKEditor, the strict review-before-save rule — generalize to other automations, but the description shape and field-completion logic are intentionally onboarding-specific.

## Next steps

- Capture more known good defaults (other buckets / types) as the team's onboarding patterns evolve.
- Auto-detect the KT doc by filename rather than the agent specifying the team explicitly.
- Optionally append the manager (from the draft's `Manager` field) as the ticket's Accountable, so approval routing is automatic.
