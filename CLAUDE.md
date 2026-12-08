# Punch List Assistant — Claude Code context

> **New session? Read this first, then `docs/SETUP.md` for anything operational
> and `docs/procore-oauth.md` before touching who items are created by.**

## What this is

A superintendent connects their own Procore login, picks a project, uploads the
punch list PDF the owner sent, reviews what was read off it, and presses create.
The app creates the punch items in Procore **as that super**, as **Drafts** with
their photos attached, so they sit in the super's own court; the super sends them
from Procore. The work it replaces is retyping
59 items by hand — an afternoon per list.

```
Owner's PDF (a scan, no text layer)
  │  browser: pdf.js renders each page, finds + crops the photos
  ▼
POST /api/extract   one page per request — Claude reads it, returns structured items
  ▼
the superintendent reviews and corrects every row        ← the point of the app
  ▼
POST /api/push      creates punch items as Drafts, attaches photos — never sends
  ▼
Procore punch list
```

Deployed to Azure Static Web Apps on push to `main`, served at
**punchass.buffaloconstruction.com** (also reachable as
nice-grass-0ac50c20f.6.azurestaticapps.net; use the first, which is where Procore's
sign-in returns). Entra sign-in gates the whole app —
see **Who can open this** below, including the reason that sentence was false for
the app's whole life until 2026-09-14.


## Azure Application Gateway WAF (Oct 2026)

IT fronts this app with an Application Gateway WAF (OWASP DRS 2.1), tuned from an inventory
of what the app sends: `docs/Punch-List-Assistant-waf-exclusions.md`. **A change to a route, method, query parameter,
custom header, cookie, content type, upload, request body shape or a non-browser caller is a WAF
change.** Read `.claude/skills/waf-compatibility/SKILL.md` before making one, update the
inventory in the same PR, and put a `WAF impact:` line in the PR description. A request the WAF
rejects is a 403 from the gateway with no Function log: the app never sees it. The write-up
covering all five apps is https://claude.ai/artifact/Q6EaFGC4UZ5CtvxjKJdzMA.


---

## 🛑 The rule that overrides everything else

**Never guess a Procore contract. Make the tenant answer.**

`developers.procore.com` **and** its `procore.github.io` mirror are both blocked
by this build environment's egress proxy (CONNECT answered 403). Every Procore
detail in this repo was therefore inferred from search snippets, and that
inference has been wrong three separate times — each time Procore answered
**200** and stored **nothing**, because Rails filters unpermitted parameters
silently and does not tell you that you misnamed a key.

So:

- **Never trust a 2xx.** Read the record back and report what Procore actually
  stored. A write that "succeeds" without a read-back is unverified.
- **`GET /api/inspect` is the tool for this.** It is strictly read-only and
  exists precisely so nobody has to guess. Extend it rather than guessing.
- **A count of zero is never evidence on its own.** An empty tenant, a
  permission-filtered endpoint and a row-dropping filter look identical from
  outside.
- **A 200 with an empty array is not a working endpoint.** This is how the
  curated project team hid for two sessions in the sibling repo.

---

## Settled facts — do not re-derive these

| Fact | Detail |
|---|---|
| `workflow_status` is the Draft/Initiated field | `draft` → `initiated` → … → `closed`. **`status` is `Open`/`Closed`** and says nothing about the workflow. The first send step gated on `status === 'draft'`, so it never ran and reported nothing. |
| Assignees go as top-level `login_information_ids` on create | From Procore's Create Punch Item reference (pasted by Cory, 2026-10-14). **Not** `assignee_id` (accepted and filtered out), and never alongside the nested `assignments[].login_information_id` (read off a stored row, not the request contract; both together could assign a person twice). A company with no person keeps `assignments: [{vendor_id}]`. Locked by `api/test/punch-payload.test.mjs`; not yet confirmed by a tenant read-back. |
| The photo file part is `punch_item[attachments][]` | **Not** `images[]` — `images` is an empty array even on items that have photos. `has_attachments` is the boolean to trust; `web_images` mirrors `attachments`. |
| Ball-in-court is derived, never writable | A **Draft** sits with its **creator**; an **initiated** item with its **assignee**. Naming a punch item manager does not move it (item #274 proves it). |
| Items are created as the super, never a robot | User-level OAuth, built 2026-10-14 (see **Who items are created by**). **No service-account fallback**, by Cory's decision: an unconnected super cannot push. (The old service account could not act as a user: all four impersonation headers were probed and ignored.) |
| Running the app inside Procore was decided against | Reasoning in `docs/SETUP.md`. The iframe and *acting as a user* are independent problems; do not conflate them. |
| Procore has no validate-only mode for punch items | The only way to test a write is to create a real one. Hence: preview payloads, then push exactly one item. |
| Two rate limits, one set of headers | Procore's rate-limiting docs (pasted by Cory, 2026-10-13): an **hourly** limit and a **10-second spike** limit. `X-Rate-Limit-*` reports whichever you will hit first: the spike limit (this tenant: 25) until the hourly one is close, then the hourly numbers. **Every request counts, failures included.** See **The Procore rate budget**. |

The tenant: company `18895`. This app is its own Developer App, **BCI Punchlist
Assistant**, with its own **3,600/hour** (Cory, 2026-10-14; per Procore's
increase form the limit is per Developer App). The old service account
`abs-api-export-b171139a@procore.com` belongs to the Safety Dashboard ingest and
is no longer used here; until this app's own credentials were in place it shared
that account's hourly limit, which is what the October 429s were.

---

## 🛑 This app never sends — 2026-10-01 incident

One import put **~350 emails** in front of every sub on a project, and they kept
arriving until the items were deleted in Procore. The super had ticked **"Send
items to the punch item manager"**. Sending is what moves an item out of Draft,
and leaving Draft is what notifies the manager, the assignees and their
companies. Two things in the code made one tick worse than one email per item:

1. `procoreRequest` retried **writes** on a 5xx or a dropped socket, though
   Procore may already have performed them. Writes now retry only on 401/429,
   which Procore answers before doing anything. (Still in force: it is what
   stops a retried create from making duplicate items.)
2. The send step tried **up to three different send writes per item**
   (`PATCH draft=false`, `PATCH workflow_status=initiated`, `POST /send`)
   whenever the read-back could not prove the first had worked.

**So sending was removed, not switched off.** The checkbox, the send chain,
`POST /api/resend`, `GET /api/drafts` and the Retry sending / unsent-drafts UI
are gone. Every item is created as a **Draft** and the super sends it from
Procore. `/api/push` refuses a body with `send: true` (400, before any write),
because the dashboard has no cache-busting and a tab opened before the deploy
can still post it. If an item ever reads back **out** of Draft, the results
screen flags it in red: something notified people, and it was not this app.

`api/test/send-safety.test.mjs` asserts that a push makes exactly one write
(`POST /punch_items`) and never touches `/send` or `workflow_status`. Do not add
sending back without a decision from Cory: it is the one thing this app could do
that reaches people outside Buffalo.

⚠️ **Unresolved: creates are reading back `initiated`.** On the 228-item
Darden import (10-12) all 147 items read back `workflow_status: initiated`, and
on 10-14, with items created as Cory on his own login, 11 of 11 did again. Cory
confirmed **Initiated is what notifies people; Draft notifies no one.** The create
payload has never asked for a Draft, so "every item is created as a Draft" was an
assumption, not a tenant answer.

✅ **Answered by the tenant, 2026-10-14: Procore initiates on create.** With the
create as the only write, 9 of 9 items on the Sandbox read back
`create response: initiated, read-back: initiated`. No follow-up write was
involved.

✅ **Procore's Create Punch Item reference (pasted by Cory, 2026-10-14)** lists
`workflow_status` (draft, initiated, …) and `distribution_member_ids` as create
parameters, and the due date's request key as **`due`** (`due_date` is only the
response field; the app sent `due_date` until now, so due dates were dropped).
Every create now sends `workflow_status: "draft"` and an explicitly **empty**
`distribution_member_ids` (in multipart, one empty
`punch_item[distribution_member_ids][]` part: omitting it means "use the
project default", the opposite). Assignees: the reference shows
`login_information_ids` at the top level; the app still sends nested
`assignments[].login_information_id`. Not yet compared on the tenant.

⚠️ **Not yet proven on the tenant.** That the reference accepts these is not
proof the tenant honours them, nor that an explicit empty list beats the
project's Default Distribution List. Hence **the safety catch**: the dashboard
sends the **first item alone**, and `/api/push` stops (`safetyStop`) at any
item that reads back unreadable or with anyone in `distribution_members`.
**Initiated is accepted, not a stop** (Cory, 2026-10-14): *Item Created* emails
the distribution group whether or not the item is a Draft, so Draft was never
the protection; the distribution list is. The create still asks for Draft, and
the results show an Initiated item as "emails its punch item manager". If
"Someone else" is the manager, that is one email to them per item. Everything after it is unsent and stays selected. The
worst case is one item's emails, not a whole list's. Tested in
`send-safety.test.mjs` and `push-quota.test.mjs`, both confirmed failing with
the catch removed.

**Who Initiated emails is a per-project setting.** Punch List → Settings →
Email Notifications. On the Sandbox the **Distribution Group** column is ticked
for every action, including *Item Created* and *Item Initiated*, and the punch
item manager is locked on for *Item Initiated*. This app never sets a
distribution list on an item; the project's Default Distribution List does.

The assignee follow-up chain is gone (a missing assignee is reported). The photo
PATCH was removed for one push and **came back**: photos sent with the create are
dropped on this tenant (0 of 12 landed), and they have only ever arrived by
`PATCH /punch_items/{id}` with `punch_item[attachments][]` (then `attachments[]`).
It runs only when the read-back shows no photo, never throws, and adds an
`after photos` step to the trail. `send-safety.test.mjs` holds both.

**The distribution list gate (step 1), 2026-10-14.** The setting is per
project and cannot be turned off company-wide (Cory), and no API for it was
found. So after a project is picked, a loud card gives the steps (with a link to
`app.procore.com/webclients/host/companies/{company}/projects/{id}/tools/punchlist/settings/general`;
`/api/me` carries `companyId` for it) and Continue stays disabled until the super
ticks that they unticked **Distribution Group** for Item Created and Item
Initiated and saved. Remembered per project **in that browser only**
(`localStorage`, `pla:dist-gate:{id}`): losing it asks again, the safe
direction. It cannot verify the setting; the first-item safety stop does that.

**Every pushed item needs a punch item manager.** `/api/push` refuses the whole
batch (400, before any write) if any item lacks one, and the dashboard disables
Create until they are set. 81 items on that import went over with none. Dry runs
are exempt. Final approver is still only a warning at the API.

**The review step asks who the manager and final approver are** (Cory,
2026-10-14). A card at the top offers **Me (name)** or **Someone else** for
each, and Continue stays disabled until both name a person. The answer is
written onto every item; a single row can still be changed below. "Me" is the
signed-in super's row in the project directory, matched on `procoreUserId` from
`/api/me`, then email (Procore login, then Entra). If they are not in the
directory, "Me" is disabled and the card says so: an id Procore's directory
does not hold is not one it will accept. The bulk card no longer carries these
two fields. Covered in `tools/dashboard-test/push-quota.test.mjs`.

A batch killed at 45s is also no longer shown as "rejected, still selected so
you can resend": some of it may have been created. It is marked "may already be
in Procore" and unticked, so a re-press cannot duplicate it.

## Who items are created by — user-level OAuth, 2026-10-14

Every Procore request runs on the **signed-in super's own token**. Items are
created by them, a Draft sits in their court, Procore's own permissions apply,
and the audit trail names who did the work.

- **No fallback.** No connection, no push: `/api/push` refuses before any write,
  and any Procore call without a session throws `ProcoreConnectRequired`, which
  `guarded()` turns into a 401 with `procoreConnect: true`. That is distinct from
  the Entra 401, and the dashboard offers "Connect Procore" for it.
- **The token lives in one cookie, for one session.** `pla_procore` is AES-GCM
  sealed with `PROCORE_SESSION_KEY`, HttpOnly, Secure, bound to the Entra
  `userId`. A cookie in someone else's session does not open. **No refresh token
  is kept**, so there is nothing long-lived at rest and no rotation race. Expiry
  (~2h) means one click to reconnect. 🛑 **A permanent link was built and
  removed by Cory's decision (2026-10-14)**: a refresh token per super, sealed in
  Azure Table Storage. It is in the git history (`a458001`) if the decision
  changes; do not rebuild it without one.
- **Connecting is a popup** (`/procore-connected.js` reports back to the open
  tab), so a reconnect mid-review loses nothing. A push whose token expires
  mid-batch stops: later items are never sent into the 401, and everything not
  created stays selected.
- ⚠️ **The callback is anonymous at the platform**, the one exception to the
  Entra gate (`staticwebapp.config.json`). It arrives as a redirect from
  procore.com, and whether the browser sends SWA's login cookie on that is not
  this app's to decide. It proves itself with the sealed `state` cookie instead:
  set by `/connect` for one signed-in user, encrypted, ten minutes, checked in
  constant time. If SWA does pass a principal, it must match.
- **Everything remembered is per super.** Cache entries, list-path verdicts and
  failed write strategies are keyed by `actorKey()`, because Procore filters what
  it returns by the caller's permissions: one super's project directory or 403 is
  not a fact about anybody else.
- **The redirect URI must match byte for byte** between `PROCORE_REDIRECT_URI`
  and the app's OAuth Credentials page in Procore's developer portal.
- 🛑 **It must be on the domain supers actually open:
  `punchass.buffaloconstruction.com`**, not the `nice-grass-…azurestaticapps.net`
  name. Both serve the app, but they are different sites to a browser: on
  2026-10-14 the callback pointed at the azurestaticapps name while Cory used
  punchass, so the state cookie and the session landed on the other site and
  connecting could not work. `/api/me` now reports `callbackHost`, and the
  step 1 card refuses to offer Connect from any other address and links to
  the right one.
- ⚠️ **Procore's login severs the popup from the tab** (Cross-Origin-Opener-
  Policy), so `window.opener` is null by the time the callback page loads. The
  result goes out on `BroadcastChannel` and `localStorage` instead, and the tab
  re-checks `/api/me` when it regains focus. The first version relied on the
  opener, and its fallback loaded the whole app inside the popup.

**Not yet seen against the live tenant:** Procore's token response and `/me`
shape for a user-level app, and whether a super whose role cannot create punch
items gets a clear 403 (the results screen shows Procore's own error).

## Who can open this

Single-tenant Entra sign-in, enforced two ways on purpose.

1. **`dashboard/staticwebapp.config.json`** requires `allowedRoles: ["authenticated"]`
   on `/*` and `/api/*`, and redirects a 401 to `/.auth/login/aad`. The
   `openIdIssuer` names the Buffalo tenant, so only a Buffalo account can
   complete sign-in.
2. **`guarded()` refuses a request with no SWA principal**, in code.

🛑 **The config file must live in the `app_location` folder — `dashboard/`, not
the repo root.** It sat at the root for the app's entire life while the workflow
deployed `app_location: ./dashboard`, so SWA never read it and **nothing was
gated**: the dashboard and every `/api/*` route, including the ones that create
punch items in live Procore projects, were reachable by anyone with the URL.

Nothing failed, nothing logged, and this very file said the app was gated. That
is the whole reason for the second enforcement point: a platform rule nobody has
watched enforce anything is a hypothesis, not a gate. The app's own code now
refuses anonymous callers regardless of where a config file ends up.

⚠️ **The gate depends on two app settings.** `AAD_CLIENT_ID` and
`AAD_CLIENT_SECRET` must be present in the Static Web App's **Production**
environment variables. Without them the Entra redirect cannot complete, and
because the routes now require an identity, the result is a locked door rather
than an open one. Check them before wondering why nobody can get in — including
you.

⚠️ **Every Buffalo account can sign in.** There is no per-person allowlist here,
unlike the Safety Dashboard's `ADMIN_EMAILS`. Anyone in the tenant who has the
link can import punch items. If that needs narrowing, an allowlist checked in
`guarded()` is the place.

A local `func start` has no SWA principal to inject, so it 401s. That is
deliberate: an environment flag that bypasses an auth check is how auth checks
get bypassed in production.

3. **Guest accounts are refused on every route (Nov 2026).** `api/src/lib/guest-gate.ts`,
   registered as a `preInvocation` hook at the top of `api/src/index.ts`, before `guarded()`
   ever runs. A principal is a guest when a name claim carries `#EXT#`, an `idp` claim names
   another tenant, `acct` is `1`, **or Microsoft Graph says the account's `userType` is
   `Guest`** (app-only token on `AZURE_CLIENT_ID`; needs `User.Read.All` on that registration,
   otherwise the lookup fails, is logged as `guest gate: Graph lookup failed`, and the claims
   decide). Cached an hour per oid. The answer is `403 { error: 'guest' }`; `app.js` wraps
   `window.fetch` once (top of the file) and turns the first one into a full-page notice with
   Sign out. One warning per refusal in the Function log with the claim TYPES, never values.
   Why in code and not only Entra: "Assignment required" is checked at sign-in only, and an
   SWA session cookie outlives it (IT's guest session on The Range survived the setting). Set
   the Entra side too (Enterprise applications → this app → Properties → Assignment required
   → Users and groups: an employee group). `api/test/guest-gate.test.mjs` covers it.

## Repo layout

```
api/                            SWA managed Azure Functions (v4 node, TypeScript)
  src/lib/procore.ts            the Procore client: auth, pagination, list discovery,
                                the punch-item write contract, the strategy chains
  src/lib/fabric.ts             Fabric SQL — the project mirror, and the vendor-table probe
  src/lib/extract.ts            page → structured items (schema + prompt)
  src/lib/model.ts              Anthropic API or Claude on Foundry; reasoning params
  src/lib/http.ts               guarded(), json(), errorResponse()
  src/functions/                one route per file
dashboard/                      vanilla JS SPA, no build — this is `app_location`
  staticwebapp.config.json      auth, routes, CSP. MUST be here, not the repo root
  app.js                        state, review screen, name combos, push
  pdf-pipeline.js               pdf.js render + page dispatch
  photo-detect.js               finds and crops the jobsite photos
tools/extract-cli/              run the extraction locally against a PDF, no Azure
docs/SETUP.md                   the runbook, and most of the hard-won Procore detail
docs/procore-oauth.md           acting as the superintendent instead of the robot
```

### Endpoints

| Route | Purpose |
|---|---|
| `GET /api/health` | config flags — `procoreConfigured`, `extractionConfigured`, provider, model |
| `GET /api/me` | signed-in identity from the SWA principal |
| `GET /api/projects` · `/{id}` · `/{id}/config` | the picker, and everything the review dropdowns need |
| `POST /api/extract` | one page → structured items |
| `POST /api/push` | create items as **Drafts** (+ photos, assignees). Never sends. `dryRun` previews payloads |
| `GET /api/probe?project_id=` | the connection check the app shows on step 1 |
| `GET /api/quota` | Procore's rate limit left, and how many items that is room for. One request |
| `GET /api/procore/connect` · `/callback` · `POST /disconnect` | The super's Procore login (user-level OAuth). The callback is the one anonymous route; see below |
| `GET /api/inspect` | the read-only truth probe — see below |

### `/api/inspect` modes

```
?project_id=123                  survey: enums, collections, objects, raw rows
?project_id=123&punch_item_id=N  dump one item verbatim
?project_id=123&lists=1          which list paths this tenant serves + vendor sources
?project_id=123&uploads=1        does the direct-upload flow exist here
?project_id=123&punch_item_number=953&history=1
                                 who moved #953 and when: read-only candidate
                                 change-history paths, each answer reported
?as_user=<procore user id>       can the service account act as a person (answer: no)
```

---

## How lists are resolved (trades, vendors) — Sept 2026

**The symptom was:** "Some dropdowns will be empty. Vendors unavailable (404);
Trades unavailable (404)". A 404 on a list endpoint means the **path** is wrong,
not that the data is missing.

**✅ Answered by the live tenant, 2026-09-14 (project 603781):**

| List | The path that works | Rows |
|---|---|---|
| Trades | `GET /rest/v1.0/companies/{company}/trades` — **nested** | 190 |
| Vendors | `GET /rest/v1.0/projects/{project}/vendors` — **project-scoped** | 30 |

**They are mirror images, and that is the whole lesson.** Trades works nested and
404s flat (`/trades?company_id=`, `/trades?project_id=`, `/projects/{id}/trades`,
and the v1.1 nested form all 404). Vendors 404s nested (`/companies/{id}/vendors`)
and works project-scoped *and* flat with `company_id=`. Whichever rule you infer
from one, the other breaks it. There was no reasoning available here — only
asking.

**So the app does not hold an opinion about the path. It asks.**
`listCandidates()` holds five candidates per list, each tagged `scope`;
`resolveList()` pages them in order and keeps the one that answers **with rows**.
The confirmed winners lead, so steady state is one request per list. This is the
candidate-chain-with-memory pattern the write path already uses, applied to
reads, where it is far cheaper: every candidate is a GET that changes nothing,
and the answer verifies itself, because a list of `{id, name}` rows *is* the
contract.

Five properties are load-bearing and must survive any refactor:

1. **A 200 with an empty array does not win the chain.** It is remembered and
   discovery continues; it only becomes the answer if nothing returns rows.
2. **"Reachable but empty" and "no path answered" are reported differently.** The
   first is a tenant with no Trades defined — a configuration choice. The second
   is a broken integration.
3. **A transient failure records no verdict.** A 429 or 5xx aborts discovery and
   is retried; writing it down as "this path does not exist" is the mistake the
   send chain already made once, which poisoned every later item in a push.
4. **One deadline covers the whole chain**, not one per candidate — five × 12s is
   sixty seconds against a 45-second ceiling. The remaining budget never reaches
   `0`, because `paginateWithBudget` reads `0` as *unlimited*.
5. **The probe imports the same candidate list.** A probe with a private copy can
   pass while the app still fails.

### `onProject` comes from the PATH, not the directory

⚠️ **The first version got this backwards, and the live probe caught it.** The
plan was to read the subs on a job off `/projects/{id}/users`. On project 603781
that directory is **Buffalo's own staff** — every row resolves to Buffalo
Construction Inc. — so the flag landed on the **general contractor** and floated
it to the top of the picker, above the 30 subs a punch item actually gets
assigned to.

`/projects/{id}/vendors` is already the subs on this job, so scope is read off
the winning candidate: a project-scoped path marks every row `onProject`. The
directory is a supplement only — it adds a company the vendor list missed, and it
marks rows when the only list available is company-wide. `vendorsFromDirectory()`
keeps **only companies carrying a numeric Procore vendor id**; a name cannot be
sent, and another system's id would assign the item to the wrong company
silently.

### The Vendor Compliance list in Fabric — reported, and not needed

Vendor lists are being maintained in the Vendor Compliance database. They are
**not** wired into the picker, and after 2026-09-14 they do not need to be:
Procore's own `/projects/{id}/vendors` returns the subs on the job, carries
Procore's ids by definition, and is live rather than a nightly mirror.

The probe still reports them so the option stays open. Note that
`FABRIC_SQL_DATABASE` points at **herd-intranet**, which holds no vendor tables —
the compliance roster lives in the **Safety-Dash** database, so the probe needs
**`PUNCH_VENDOR_SQL_DATABASE`** set to see it (same server, same service
principal, different catalog).

The probe does not ask whether a column *looks like* a Procore id. It intersects
the column's values with the vendor ids Procore just returned for the project
(`matchedProcoreVendorIds`). A column whose values **are** those ids is Procore's
key, proven. `looksLikeProcoreId` rules a column **out**; it never rules one in —
a five-digit sequence from another system is indistinguishable by shape and
points at the wrong company.

## The name / company picker

The assignee and company fields are a type-ahead over the project directory, and
it has had two bugs, both invisible to a syntax check and both now covered by
`tools/dashboard-test/combo.test.mjs`.

**It matches on the COMPANY as well as the name.** On a punch list you usually
know which sub owns the item before you know which of their people to name, so
typing "Zeta Roofing" narrows to Zeta's crew. Every term must hit somewhere
across name + company, so "zeta mike" finds Mike at Zeta Roofing. A row matching
on its **name** is ranked above one matching only through its company — typing
"smith" offers Dave Smith before the six people at Smith Electric — and the
company line is highlighted too, so a row that matched on company does not read
as a stray result.

⚠️ **The scroll listener is in the CAPTURE phase**, which means it sees scroll
events from every element — including the popup itself, which is
`max-height: 300px; overflow-y: auto`. Closing unconditionally meant the list
shut the moment you tried to scroll it, so on a 200-person directory everything
past the first dozen names was unreachable. A scroll **inside** the popup is
someone reading it; the handler ignores those, follows the input on any other
scroll, and gives up only once the input has left the screen.

Two smaller things worth not breaking: the "— None —" row carries `data-id=""`
(which is why the keyboard handler treats index 0 as the clear row), and
`highlight()` wraps matches in `<mark>`, so the name is several text nodes —
reading it with `firstChild` returns only the part before the first match.

## Finding the photos — Oct 2026

**The symptom was:** "punch lists not attaching all of the photos". On the Darden
*Operations Punch Walkthrough* (228 issues, one photo each) the detector found
**74**. Nothing failed: the items just arrived in Procore without photos.

Two causes, both in the pixel detector:

1. **A divider rule drawn flush against a photo joined it into one page-wide
   blob**, which was mostly empty, so the fill-ratio check discarded the photo
   with the rule. Fixed by a 3×3 morphological opening on the cell grid
   (`openGrid`), which strips lines 1–2 cells thick and cannot invent a photo.
2. **Near-white reads as paper.** A photo of a white wall, a bright sky or a
   stainless counter splits in two or vanishes. No threshold fixes this; the
   pixels genuinely look like blank page.

So the pipeline now asks the PDF first. `placedImageRegions()` walks pdf.js's
operator list and reports where each image was painted — exact, for any
app-exported PDF that embeds its photos one by one. It returns `null` (fall back
to pixels) when a single image covers the page, which is what every scan looks
like, or when no image is photo-sized. Result on that document: **228 of 228**,
checked by eye.

⚠️ Transform tracking mirrors pdf.js's canvas: a form XObject applies its matrix
inside save/restore; **a transparency group does not change the transform its
contents are painted with** (its matrix only sizes the scratch canvas). Getting
that wrong shifts every photo inside a group. Both are tested.

## The Procore rate budget

**✅ From Procore's own rate-limiting docs** (developers.procore.com is blocked
here; Cory pasted the page on 2026-10-13):

- Two limits: an **hourly** limit (60-minute window) and a **spike** limit
  (10-second window). The `X-Rate-Limit-Limit/Remaining/Reset` headers report
  **whichever you are most likely to exceed first**: the spike limit, until you
  are close to the hourly one, then the hourly numbers. `Reset` is a Unix
  timestamp in seconds. This tenant: spike **25** (seen in the headers, 10-13),
  hourly **3,600** (Cory, 10-14). Read the headers anyway; Procore says they can change.
- **The limit belongs to a Developer App.** Procore's "API Rate Limit Increase
  Request" form asks for the company ID *and* the application name and Developer
  App URL, and calls it "your application's API rate limit". Increases come in
  multiples of 600, and the review board judges the app's last **30 days** of
  traffic: consistent use, backoff after 429s, and a low rate of non-429 4xx.
- **Every request counts, including failures.** A 400, 403, 404 or 429 spends
  quota exactly like a create.
- On a 429, pause until `Reset` and retry. Don't keep sending while over.
- Under heavy platform load Procore answers **503 with `Retry-After`**.
- The **API Call Activity Report** in Procore's developer portal shows requests
  by status code and endpoint. That, not this app, is the answer to "who spent
  the hourly limit": this app shares its account with the Safety Dashboard ingest.

This app's
service account is the same one the Safety Dashboard's nightly ingest uses, so
the budget is shared: a burst here can be throttled by work nobody in this app
started, and vice versa. Measured, not asserted — `/api/probe` and
`/api/inspect` both report `requests`, the count for that invocation.

**Selecting a project: 34 requests → 7** (measured against live-shaped data: 190
trades, 30 vendors, 5 types, 40 locations, a 214-person directory, 800 punch
items).

| Fix | Why it was costing |
|---|---|
| The probe returns the config | The dashboard called `/api/projects/{id}/config` **and** `/api/probe` in parallel, and the probe built its own copy of the same ~7 requests. One round trip now. |
| `punchItemAccess()` for the read check | The check paged **every** punch item to print a count in a sentence — 9 requests to answer yes/no. One request, with `Total` from the header. |
| `cached()` with in-flight dedup | Two endpoints wanting the same thing at the same moment share one fetch. A result cache alone could not help: neither call had finished when the other started. |
| Page size 1000 on the list reads | 190 trades and a 214-person directory were 5 requests at 100 a page. |
| Discovery pages candidates directly | It used to probe with `per_page=1` and then re-fetch the winner — double cost for the common case. |

Three rules that keep it honest:

1. **A failure is never cached.** Caching one turns a transient 429 into a
   guaranteed minute of failure — the same mistake the write chains make when
   they record a rate limit as a broken contract. `ProjectPunchConfig.degraded`
   exists for the harder version of this: the config never *rejects* (each lookup
   softens to an empty list), so a rate-limited load looks like a good answer to
   a cache and would be served for ten minutes.
2. **⚠️ Never end pagination on `rows.length < perPage` alone.** That reads the
   SERVER's page size as if it were ours: ask for 1000 from an endpoint capped at
   100 and the first short page looks like the end, silently truncating an
   800-item punch list to its first 100 — a wrong answer delivered as a complete
   one. `paginateWithBudget` follows Procore's **`Total`** header when present
   and only falls back to the row count when it is absent. That is what makes
   asking for a big page safe.
3. **`listPunchItems()` is the most expensive read in the app.** Only the
   recovery sweep and the inspect survey need every row. Anything asking "can we
   read this" wants `punchItemAccess()`.

### Pushing inside the quota — 2026-10-12

The Darden import ran out of quota after 147 items, and a retry 40 minutes later
hit an empty quota again with only 3 items pushed. **This app was not what drained
it** (measured: 2 requests per item on the normal path, 6 when the photo PATCH
fallbacks run), but it could not see that coming, because it never read the
quota headers, and it could not stop: the dashboard sent 78 more items into the
429, and each one was retried up to four times.

`api/src/lib/quota.ts` now reads `X-Rate-Limit-Limit/Remaining/Reset` off every
response. Five rules:

1. **The create step shows the quota** (`GET /api/quota`) and how many items fit
   at `REQUESTS_PER_ITEM` (3) while leaving a reserve for the ingest. The reserve
   is **a tenth of the reported limit, capped at 200** (`reserveFor()`).
   🛑 It shipped first as a flat 200, sized for the hourly quota. Against the
   tenant's 25-request window that computed room for 0 items, and the app refused
   to push anything (2026-10-13).
2. **A reset less than 90 seconds out is waited out, not a stop.** The dashboard
   holds the push with a countdown and carries on; items refused by that window
   were never written and go back to the front of the queue. Inside a Function,
   `procoreRequest` sleeps through a spent window that resets within 5s. Only a
   reset further out caps the push, disables Create, or stops it.
3. **Against a far-off reset, a push takes only what fits** and leaves the rest selected. `/api/push` also
   refuses a batch it *knows* will not fit (429, before any write). Unknown quota
   (a cold instance, no headers) is not a refusal.
4. **A rate-limited batch with a far-off reset stops the push.** Items it never sent, and
   items refused with a 429, were never written, so they stay selected and the
   results say when to press Create again.
5. **A spent window is refused locally.** After `Remaining: 0` (resetting more
   than 5s out), or a 429 that resets more than a minute out, `procoreRequest`
   throws the same 429 without calling Procore until the reset time Procore gave. It only ever refuses
   early, never permits what Procore would refuse.

### The push stopped on the spike window, not the hourly limit — 2026-10-14

On the 228-item Darden import the push kept stopping "at Procore's rate
limit", and pressing Create **seconds later** carried on. So it was the
10-second spike window (25), misjudged as a long stop. Two causes, both fixed:

1. **A reset was trusted on its own.** Any 429 whose `X-Rate-Limit-Reset` read
   as more than 90s out was treated as the hourly limit. Now
   `plausibleReset()` (quota.ts) caps the reset to the 10-second window unless
   the reported `X-Rate-Limit-Limit` is **hourly-scale (≥ 600**, the value in
   Procore's own docs example of hourly headers). Applied to every response
   and every 429.
2. **An unknown reset stopped the push.** When the quota read as spent with no
   reset time, or a 429 came back without one, the dashboard stopped. Procore's
   docs (pasted again by Cory, 2026-10-14) say pause and retry with backoff and
   jitter, so `spikeReset()` waits ~11–12.5s and carries on. Only a **known**
   reset far off still ends a push (bounded by `MAX_IDLE_WAITS`).

**And the push is paced, so it rarely meets the window at all.** The server
holds each instance to **20 requests per 10 seconds** (`pace()` in
procore.ts); the dashboard spaces batches at **~2 requests a second** from each
batch's reported `requests`, because batches can land on different instances.
A 228-item list (~500 requests) takes roughly four minutes. Both are tested,
and both new tests were confirmed failing against the old code.

**The clock (Cory, 2026-10-14).** While a push runs, the progress line shows
**Elapsed m:ss**, redrawn every second, and any pause says why and counts down
in **m:ss**: "Paused for Procore's rate limit · resumes in 0:09", or "Pacing …
next batch in 0:03". The results say how long the push ran, and the resume box
counts down to the reset. One renderer (`renderProgress()`, state `P`) drives
all of it; `pauseUntil()` is the only way the push waits.

### Resuming a stopped import — browser storage, 2026-10-14

Cory chose **this browser** over a server store: no Azure resource, and owners'
documents stay off Buffalo's servers; the cost is resuming on the same computer.
`dashboard/saved-imports.js` (IndexedDB, one record per project) holds **only
items Procore never received**: never the created ones, never the "may already
be in Procore" ones (resuming those duplicates items and emails subs twice).
It is saved after every batch and at the end, and cleared when nothing is left.

- The results screen shows a big **"N items still to create"** box with the
  reset time and one **Resume** button that unlocks at the reset.
- Step 1 shows **Unfinished import** cards (Resume / Discard) on the next visit,
  even after the tab was closed. Resume reloads the project, the items (photos
  included) and the role answers, and goes straight to Create; the distribution
  gate is asked again if this browser lost it.
- A `localStorage` lock (`pla:import-lock:{id}`, 45s, refreshed every 15s)
  stops a second tab resuming the same import.
- 🛑 The screen is made final **before** the save is awaited. Awaiting the save
  first left "Stopped" on screen beside a button still reading "Creating…"
  (found as flaky browser tests, 2026-10-14).

### Which limit was it — the evidence, 2026-10-13

A reset seconds away is the spike window; a reset minutes away means the
headers have switched to the hourly limit, which per the docs happens as it gets
close. The create step names it ("Procore is reporting its hourly limit") and the
results screen does the same on a stop. The raw evidence is at
**`GET /api/quota`** in a browser:

- `evidence.lastHeaders`: every rate/limit/retry header Procore last sent, verbatim.
- `evidence.recentLimitHits`: the last 20 429s, each `short` (resets ≤ 90s) or
  `long`, with their headers.
- `evidence.thisInstance.requestsLastHour` and `lastHourByOutcome` (ok, 429,
  other 4xx, 5xx): this Function instance's own requests. A floor on what the
  app spent, never an account total.

**What the docs changed in the code, 2026-10-13:**

- **A 429 is retried once**, after its reset, never four times. On 10-12 each
  refused item cost up to five requests, ~390 spent on 429s alone, so part of
  that second run's empty limit was this app.
- **Every 429 marks the window spent until its reset**, so the next request in
  the same invocation waits instead of firing into it.
- **A 503 on a read honours `Retry-After`.** A write is still never retried on a
  5xx: it may have been performed.

The results screen adds up the import's own requests (`requests` on every push
response) and, on a stop, names which limit it was and what this import had
spent. On 10-13 a Sandbox push stopped at a long reset after **96 items, about
200 requests**. Against 3,600/hour that leaves ~3,400 spent by something else on
the same Developer App in that hour, most likely the Safety Dashboard ingest.
Confirm it in Procore's API Call Activity Report.

**Where an import's requests go** (measured with a mocked Procore): project list
0 (the Fabric mirror), selecting a project ~7 (cached 10 min), reading the PDF 0,
the create step 1, then **2 per item** (create, read-back), or 6 when the photo
PATCH fallbacks run. The quota is no longer re-asked after each short wait.

**The read-back is half of every push**, and still deliberately kept. Each push
result now carries `echo`: whether the create's own response already said what
the read-back said (draft state, attachments, assignees, manager). If the tenant
shows `echo.agrees` on every item of real imports, dropping the read-back would
halve the cost. That is a decision for Cory, with that evidence in hand, not a
default.

**Giving this app its own Developer App is the fix for contention** (done with the
user-level OAuth build, 2026-10-14), and needed no approval: per the increase form the limit is per app, so its own credentials
would carry their own 3,600/hour, untouched by the ingest. (Inferred from the
form's wording; confirm by watching the headers after the switch.) It means a new
`PROCORE_CLIENT_ID`/`PROCORE_CLIENT_SECRET` in this app's settings only, not in
Key Vault, plus granting the new app's service account the same project access.

Covered by `api/test/quota.test.mjs` and, through the real UI,
`tools/dashboard-test/push-quota.test.mjs`. Writing the browser test found that
the "may already be in Procore" warning had been pasted into `renderReadNotes()`
on 10-01, where it threw after every PDF read and never reached the results
screen. It is back in `renderResults()`.

**A push is ~2 requests per item** (create, read-back). That is deliberately NOT optimised.
The read-backs are the safety property — Procore has answered 200 and stored
nothing three times — and trading them for rate would reintroduce exactly the bug
class this repo has already paid for. A 60-item list is ~120 requests:
small against 3,600/hour, and the 228-item Darden list is ~460. The thing to
avoid is sharing the hour with the Safety Dashboard ingest.

## The Sandbox shortcut and the visual layer — Nov 2026

**"Use the Sandbox" on step 1** selects project **603781**, the Sandbox Test Project
(`SANDBOX_PROJECT_ID` in `app.js`). It is a shortcut for choosing a project and
nothing more: it goes through `selectProject()`, so the distribution-email gate, the
first-item safety stop and the manager/approver questions all still apply. If the
mirror lists the project it makes no request; otherwise it uses the same
`/api/projects/{id}` lookup as "Can't find it?". While it is selected a navy strip
with caution-tape edge sits under the Beta notice on every step. 🛑 **The Sandbox is
a real project in the live tenant**, so the strip says to keep assignees to Buffalo
staff: an Initiated item emails whoever is assigned. Do not describe it as "safe"
or add a path that skips the gate. Tested in `tools/dashboard-test/sandbox.test.mjs`.

**Flair rules** (all in the last block of `styles.css`, from the Buffalo brand
system): orange marks what matters, one featured gradient per screen (the hero on
step 1), and a watermark on navy is **white at 5-8%**, never faded orange. The white
buffalo is `buffalo-orange.png` drawn through a CSS mask at its own 240:165 ratio, so
there is no second asset and it cannot be squished. **BN Kragen is not embedded**
(the OTF is not in this repo); headlines use Montserrat 800, the brand fallback.
Set `--font-display` to switch.

**The win banner** on the results screen appears only when nothing needs a second
look: no stop, no failure, every created item read back with its photos, assignee
and nobody on its distribution list. Anything else gets the plain note and the
per-item flags, so a celebration never sits above something the super must act on.

There is no cache-busting on `styles.css`, so a browser can pair a new page with an
old stylesheet. New elements must read correctly unstyled (the Sandbox strip is a
plain `<p>`). No routes, headers or request bodies changed: **WAF impact: none.**

## Beta notice and branding

A **Beta** strip sits between the header and the step rail, on every screen. It
says the tool can get things wrong, points at the Review step, and carries a
`mailto:` to Cory for bug reports.

It is deliberately **not dismissible**. What it asks for — check the items before
they are written into a live Procore project — applies on every import, not just
the first one. It is a plain `<p>` with a `<span>` tag, so it still reads
correctly if `styles.css` is served from cache after a deploy (there is no
cache-busting on the asset URLs here, unlike the sibling intranet).

The header mark is Buffalo's **Roman Mark** in orange, which is the correct
colour on a navy background. Two brand rules apply and both are easy to break:
the mark is **1.45:1 and must never be squished** — hence `height` with
`width: auto` rather than a square — and it **always faces left**.

`dashboard/buffalo-orange.png` is resized to 240×165 from the 6250px master. That
is not premature optimisation: the original decodes to roughly **107 MB of
bitmap** for a 34px slot, which is a real cost on the jobsite LTE these are opened
on. `width`/`height` are set on the tag so the header cannot reflow while it
loads.

## Known gotchas

- **`staticwebapp.config.json` is read from the deployed app folder, not the
  repo root.** Put it anywhere else and it is silently ignored — no warning, no
  log, no failed deploy. Auth rules, CSP headers and route rules all quietly do
  nothing. See **Who can open this**.
- **SWA managed Functions are killed at 45 seconds**, with no error the app can
  catch — the browser just sees "Backend call failure". This shapes everything:
  one PDF page per request, `paginateWithBudget` on every list, a wall-clock
  budget on anything that chains calls. `PUNCH_EXTRACT_EFFORT=low` if a page
  times out.
- **SWA caps a deployment at ~15,000 files** and the error is the opaque "Failure
  during content distribution". Count **files**, not bytes. Check any new
  dependency's file count first — adding one SDK broke every Herd Intranet deploy
  for hours. This API has five runtime deps deliberately.
- **Key Vault references do not work in SWA app settings** for managed functions,
  and managed identity is unreliable in that sandbox. Secrets are pasted. ⚠️
  Rotating the Procore secret means updating **both** Key Vault (for the Safety
  Dashboard notebooks) and this app's settings.
- **`mssql`/`tedious` cannot connect to `*.datawarehouse.fabric.microsoft.com`.**
  Fabric **SQL Database** (`*.database.fabric.microsoft.com`) only. No driver
  option fixes it.
- **The deploy token secret is `AZURE_STATIC_WEB_APPS_API_TOKEN`** — deliberately
  *not* the `…_<NAME>` one Azure generates, whose name embeds a resource that may
  be deleted and recreated. Keep exactly one workflow file.
- **`X-Rate-Limit-Reset` is not reliably an epoch second.** Treating a
  seconds-from-now value as one gives a negative wait clamped to zero, and the
  retry fires immediately against a limit still in force. `rateLimitWaitMs` never
  returns less than the normal backoff.
- **A throttled or timed-out push is not a failed import.** Items that landed
  are in Procore with their photos. Check the punch list before pushing anything
  again — re-pushing duplicates everything that already landed.
- **Procore's punch list is one of the most tenant-configurable tools in the
  product.** Which fields are required is set per company, not by the API schema.
  Do not hardcode a required-field set; surface Procore's own error body.

---

## Verify before pushing

```bash
cd api && npx tsc --noEmit && npm test    # pretest runs tsc
node --check dashboard/app.js
```

⚠️ **`node --check` only proves the file parses.** It cannot catch a handler that
does the wrong thing — the sibling Safety Dashboard shipped a page that threw
before a single handler bound, with a clean syntax check. For anything touching
dashboard behaviour, run the browser checks too:

```bash
cd tools/dashboard-test && npm install && npm test
```

They drive the real `dashboard/` files in headless Chromium. `tools/` is outside
`app_location`, so none of it deploys or counts against the file cap. `app.js`
exports one test seam (`__test.setConfig`) for them and nothing else.

**And re-introduce the bug to prove the test catches it.** Both picker bugs below
were put back and confirmed failing before their fixes were committed.

Commit messages end with:

```
Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
```

---

## Open work

- ~~Run the lists probe~~ **done 2026-09-14** — trades and vendors both resolve,
  190 and 30 rows. Two lookups came back **429** in that run (Locations, Project
  users) because the probe fires its candidate sweep and a full config load at
  once; the control call read a location successfully in the same response, so
  nothing is wrong with them. Discovery now pages candidates directly instead of
  probing then re-fetching, which removes one request per list.
- **Claude on Foundry** — swap three settings when the Marketplace agreement
  lands (`ANTHROPIC_FOUNDRY_RESOURCE`, `ANTHROPIC_FOUNDRY_API_KEY`,
  `PUNCH_EXTRACT_MODEL`); no code change.
