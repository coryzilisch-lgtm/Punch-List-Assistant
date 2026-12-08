# WAF exclusions: Punch List Assistant

> Re-checked against the code on 2026-12-08. First generated on 2026-10-30.
> **Update this file in the same PR as any change to a route, method, query parameter, custom
> header, cookie, content type, upload, body shape or non-browser caller** (see
> `.claude/skills/waf-compatibility/SKILL.md`). The company-wide write-up covering all five apps,
> with the consolidated rule list IT applies, is
> https://claude.ai/artifact/Q6EaFGC4UZ5CtvxjKJdzMA.

## How to read this

- **Part A** rows are deterministic: they follow from the code and are applied before cutover.
- **Part B** rows are candidates: the rule fires on the *value* a person types later, which code
  cannot predict. They are confirmed from the WAF log while the policy runs in Detection mode,
  then promoted.
- Exclusion rows are `match variable | operator | selector | scope | why`, which is the shape
  Application Gateway takes (Azure CLI `az network application-gateway waf-policy managed-rule
  exclusion add`, or the portal's Managed rules > Exclusions blade).

## Settings common to every Buffalo app (applied on the gateway, not in this repo)

| Setting | Value | Why |
| --- | --- | --- |
| Host header to backend | the custom domain, never rewritten to `*.azurestaticapps.net` | SWA picks the site and builds the Entra redirect from it |
| Health probe | `/`, accept 200-399 | `/` answers 302 to sign-in when there is no cookie |
| Backend request timeout | 120 s (default 20 s) | long requests; SWA itself kills a Function at 45 s |
| Rule set | Microsoft Default Rule Set 2.2 (this file was first written against DRS 2.1), anomaly threshold 5, per-rule exclusions | |
| Request body inspection | on, first 128 KB | |
| Max request body size enforcement | **off** | raw-body uploads up to 30 MB across the apps; a raw body is not a "file upload" to the WAF |
| `RequestCookieNames` StartsWith `StaticWebAppsAuth` | global | SWA session cookies are opaque base64 |
| `RequestArgNames` Equals (one entry per name) `id_token, code, state, session_state, post_login_redirect_uri` | global | the `/.auth/login/aad/callback` form post and sign-in redirect. This app's page also sends `post_logout_redirect_uri` on sign-out (see Query parameters below); its value is only `/` |

## This app (punchass.buffaloconstruction.com)

Every page image and every cropped photo is posted as base64 inside JSON, so this app has the
largest request bodies of the five, and the `pla_procore` cookie rides on every API request.
`/api/procore/callback` is anonymous at the SWA layer because Procore redirects there before the
browser has a session; it must stay reachable through the gateway.

### Request surface

| Item | Detail |
| --- | --- |
| Front end | `dashboard/`: `index.html`, six `.js` modules, `styles.css`, one PNG, vendored pdf.js (`vendor/pdf.mjs`, `vendor/pdf.worker.mjs`). `/procore-connected.js` is anonymous (the Procore sign-in popup's result page loads it); everything else needs a signed-in session |
| SWA-level rules | `dashboard/staticwebapp.config.json`: `/.auth/login/github` and `/.auth/login/twitter` answer 404; `/api/procore/callback` and `/procore-connected.js` are anonymous; `/api/*` and `/*` need `authenticated`; a 401 is turned into a 302 to `/.auth/login/aad`; unknown paths fall back to `/index.html` (not under `/.auth/*`, `/api/*`, `/vendor/*` or for static file extensions) |
| Hostnames | The gateway fronts `punchass.buffaloconstruction.com`. The SWA default host (`nice-grass-0ac50c20f.6.azurestaticapps.net` in the project notes) is not named in the code and cannot be checked from it. The deploy workflow also runs on pull requests, and SWA serves each preview on its own hostname that does not pass through the gateway (whether previews are enabled on the resource was not checked) |
| Routes | 13 registered handlers under `/api/*`: 10 GET, 3 POST (table below) |
| Content types | `application/json` on every POST. The page also sends `Content-Type: application/json` on its GETs (one `api()` helper sets it on every call) |
| Custom request headers | none. The API reads only `x-ms-client-principal` (injected by SWA) and the `Cookie` header |
| Cookies set by the app | `pla_procore` (path `/api`, sealed base64url, up to 3,800 chars, every API request); `pla_procore_state` (path `/api/procore`, 10 min, about 180 chars) |
| Query parameters | `project_id`, `punch_item_id`, `punch_item_number`, `lists`, `uploads`, `history`, `as_user`; on the callback `code`, `state`, `error`, `error_description`; on sign-out the page links to `/.auth/logout?post_logout_redirect_uri=/`. `as_user` is a free string: the server does not validate it and forwards it to Procore as a header value (by-hand use on `/api/inspect` only) |
| Path parameters | `{id}` on `projects/{id}` and `projects/{id}/config`, typed by the user. The page strips non-digits before sending. In the Function a non-numeric id (or `0`) is not a 400: `Number(id)` gives `NaN`, the id check is skipped, and the request returns the project list with 200. Only a negative or non-finite number gets the 400 |
| `POST /api/extract` | `{pageNumber, totalPages, image, photos:[{index,top,bottom,left,right}]}`; `image` is a base64 data URL (JPEG, PNG or WebP accepted; bare base64 without the `data:` prefix is accepted for PNG and JPEG only; the page always sends a JPEG data URL), about 1.3 to 2 MB for a letter page; up to 3 requests in flight |
| `POST /api/push` | `{projectId, dryRun, items:[...]}`; server max 10 items (`MAX_BATCH`), the page sends 1, then batches of 5. Each item has `name`, `description` (multi-line, carries the `Owner's` apostrophe), `reference` (PDF file name), `clientId`, `priority` (`low`, `medium`, `high`), `dueDate` (a date string), `assigneeIds[]` and the other numeric ids, and `photos[]` of base64 image data URLs with no cap on count or size (the page sends JPEG crops; the server also accepts PNG and WebP). A top-level `send: true` is refused with a 400 before any write |
| `POST /api/procore/disconnect` | `Content-Type: application/json`, empty body |
| Machine callers | none |

### Routes

Every route is `authLevel: 'anonymous'` at the Functions layer. At the SWA layer `/api/*` needs a
signed-in session, except `/api/procore/callback`, which is anonymous because Procore redirects
there before the browser is guaranteed to send the SWA cookie; it proves itself with the sealed
`pla_procore_state` cookie and the `state` parameter. Every route also passes the guest gate
(`api/src/lib/guest-gate.ts`, a `preInvocation` hook): a guest principal gets 403
`{error:'guest'}`. "guarded" below means `guarded()` in `api/src/lib/http.ts`: 401 without a
principal, and the Procore session read from `pla_procore` (401 `{procoreConnect:true}` when a
Procore call has no session).

| Path | Methods | Check in code | Caller |
| --- | --- | --- | --- |
| `/api/health` | GET | none in code; the SWA layer still requires a signed-in session, so it cannot serve as an unauthenticated gateway health probe | manual |
| `/api/me` | GET | 401 without a principal | browser |
| `/api/projects` | GET | guarded | browser |
| `/api/projects/{id}` | GET | guarded | browser (typed id, Sandbox shortcut) |
| `/api/projects/{id}/config` | GET | guarded | not called by the current page (the config comes back with `/api/probe`) |
| `/api/probe` | GET (`project_id`) | guarded | browser, after a project is picked |
| `/api/quota` | GET | guarded | browser |
| `/api/inspect` | GET (`project_id`, `punch_item_id`, `punch_item_number`, `lists`, `uploads`, `history`, `as_user`) | guarded; read only | by hand |
| `/api/extract` | POST | guarded (no Procore session needed) | browser |
| `/api/push` | POST | guarded and a Procore session (not for `dryRun`) | browser |
| `/api/procore/connect` | GET | guarded | browser, top-level navigation in a popup; 302 to Procore |
| `/api/procore/callback` | GET | anonymous; sealed state cookie and `state` must match. Answers `text/html` (200, or 400 on failure) with Procore's `error` / `error_description` shown escaped; every other route answers JSON | browser, redirected from Procore's login |
| `/api/procore/disconnect` | POST | guarded | browser |

### Part A

| Match variable | Operator | Selector | Scope | Why |
| --- | --- | --- | --- | --- |
| RequestCookieNames | StartsWith | `pla_procore` | global | sealed base64url on every request (covers `pla_procore_state`) |
| RequestArgNames | Contains | `image` | global | base64 page image in `/api/extract` |
| RequestArgNames | Contains | `photos` | global | base64 JPEG crops in `/api/push` (key appears as `items.N.photos.N`) |
| RequestArgNames | Equals (one entry per name) | `code`, `state`, `error`, `error_description` | global | Procore OAuth callback (same names as the SWA common list) |
| Body size enforcement | off | | policy | common setting; every extract and push body exceeds 128 KB |

### Part B

| JSON key | Endpoint | Content | Rules to expect |
| --- | --- | --- | --- |
| `name` | `POST /api/push` | punch item title, read off the owner's PDF | 942xxx |
| `description` | `POST /api/push` | multi-line defect text, apostrophes, inch marks, quotes | 942xxx, 932xxx |
| `reference` | `POST /api/push` | PDF file name plus ` · Item N` (Unicode middle dot) | 920260, 930xxx, 942xxx |
| `error_description` | `GET /api/procore/callback` | Procore's error text | 941xxx |
| `as_user` | `GET /api/inspect` | free string typed by hand, forwarded to Procore as a header value | 942xxx |
| `dueDate`, `clientId` | `POST /api/push` | a date string; a client-side row id | none expected |

## Gateway settings this app needs

| Setting | What the code does | Recommendation |
| --- | --- | --- |
| Backend request timeout | `POST /api/extract` makes one Claude vision call per page (`max_tokens` 16000, adaptive thinking, no fetch timeout set in code) and routinely runs 15 to 45 s. `POST /api/push` creates each item, reads it back and may PATCH photos, paced at 20 Procore requests per 10 s per instance, so a 5 to 10 item batch with photos can pass 30 s. `GET /api/probe`, `GET /api/projects/{id}/config` and `GET /api/inspect` page several Procore lists with 12 to 15 s budgets each and can pass 30 s under rate-limit waits. `GET /api/projects` reads Fabric SQL (20 s request timeout, one retry on a dead socket). SWA ends a managed Function response at about 45 s. The guest gate can add up to about 10 s before any handler on a cold cache (two outbound calls with a 5 s timeout each, `api/src/lib/guest-gate.ts`), on any route. | At least 60 s; the common 120 s is fine. The routes that need it: `/api/extract` (always), `/api/push`, `/api/probe`, `/api/projects/{id}/config`, `/api/inspect`, `/api/projects`. |
| Request body size | `POST /api/extract`: the decoded image is capped at 12 MB (`MAX_IMAGE_BYTES` in `api/src/functions/extract.ts`), which is about 16 MB of base64 JSON; the raw body has no cap and is read whole before the check. A normal letter page is 1.3 to 2 MB. `POST /api/push`: no cap on photo count or size per item; up to 10 items per request (the page sends 5), each with base64 JPEG crops, so a batch is several MB. Every other body is empty or a few hundred bytes. | Both `/api/extract` and `/api/push` exceed the 2 MB inspection limit and need a per-URI policy: a larger max request body (at least 20 MB for `/api/extract`; at least 20 MB for `/api/push`, with no server cap to size it by) and body inspection off for those two URIs, or keep request body size enforcement off on the policy. There are no multipart file uploads, so the file upload limit does not apply. |
| Methods and content types | GET and POST only. `application/json` on every POST and, harmlessly, on GETs; the disconnect POST has an empty body. | Watch 920xxx for a GET or empty POST carrying a content type. |
| Non-browser callers | None. The workflow only builds and deploys. Procore never calls this API: its sign-in redirects the browser to `/api/procore/callback`. | |
| Host and Origin | The API reads none of `Host`, `X-Forwarded-Host`, `Origin` or `Sec-Fetch-Site`, and has no allowed-origins setting. The Procore redirect comes only from the `PROCORE_REDIRECT_URI` setting; `/api/me` reports its host as `callbackHost`, and the page refuses to offer Connect from any other host. SWA builds the Entra redirect from the host the request arrived on, and both auth cookies are set for that host. | Pass `Host` through unchanged as `punchass.buffaloconstruction.com`. That host must match `PROCORE_REDIRECT_URI` and be a redirect URI on the Entra app registration behind `AAD_CLIENT_ID`. Rewriting it to the `azurestaticapps.net` name breaks Connect Procore. |
