---
name: wirl
description: Deploy and share internal apps with wirl. Use when changing an app whose folder has a wirl.json (the change ends in a deploy), or when the user wants a tool put where colleagues can open it, shared, or connected to a third-party API.
---

# wirl

A new app is visible to everyone in the org when the org came from a
company email domain; in any other org, including a personal one or one
made with `wirl orgs create`, it starts private. Deploys are one
command; sharing is by email; a third-party API is declared, never pasted.

Before you build, fetch https://docs.wirl.dev/llms-full.txt: every page of the docs as one Markdown file, so there is no need to read the site page by page.

## Commands

This plugin connects wirl's hosted server, so its tools are here already. They need the person signed in: if a call says they are not, or wirl shows as needing authentication, ask the person to sign in and follow the steps in the browser: in Claude Code or the Antigravity CLI they run `/mcp`, and in the Antigravity App they open Plugins > Installed.

A tool does its work on wirl's side, except four that need files on this machine: `wirl_deploy`, `wirl_preview`, `wirl_pull` and `wirl_migrations_adopt` hand back the exact command instead. Run it in a terminal in the project, as `npx wirl <command>`, which needs no install beyond Node 22.13 or later (the first time, npm asks "Ok to proceed?" before it downloads wirl's command-line program: tell the person that, and answer y once they agree). The CLI needs `npx wirl login` once per machine (it prints a link and a code, and the person approves it in the browser); `wirl_deploy`, `wirl_preview` and `wirl_migrations_adopt` hand it back with their command. This file writes a command as `wirl <command>` for short anywhere but here: run it as `npx wirl <command>`, or call its tool where the list below has one. If you cannot run commands here, give the person the command to run themselves: nothing is live until it has run.

- `wirl_deploy` — makes the app when you name one, and hands back the command that deploys this directory; pass `visibility: "private"` when wirl.json says `"visibility": "private"`, so the app it makes starts private. Run it; it prints the URL and who can open it.
- `wirl_preview` — hands back the command that puts this directory up as a preview: its own address and database, never live. Run it, then `wirl_preview_fetch` shows what a page of the preview answers, as text, so you can see what it rendered instead of asking the person to describe it, and `wirl_preview_send` sends it a POST, PUT, PATCH or DELETE; after a deploy, `live` true in place of a name does the same to the live app.
- `wirl_share` — that person can open the app, by email. Add `role` "editor" so they can deploy too. `wirl_unshare` — takes a person's share back, by the email it was shared with, and says what it found. `wirl_visibility` — who can open it: private, or everyone in the org. Making an app public, adding members and making tokens are not for an agent: the person does them in the dashboard.
- `npx wirl dev` — runs the app here as it will run deployed, signed in as a stub user. No tool: it runs on this machine.
- `wirl_pull` — hands back the command that fetches a deployed app's source to keep building.
- `wirl_logs` — what the deployed app printed, per request, newest first; `errors_only` for failures only, `cursor` for the page before a "More before this" line. Read this before changing code when something misbehaves. `wirl_egress` — which calls it made to a vendor.
- `wirl_list_apps`, `wirl_list_versions` and `wirl_rollback` — what is deployed, an app's versions, and putting an earlier one back.
- `wirl_list_connections` — the exact names to put under "connections" in wirl.json.
- `wirl_migrations` — what this app's database has applied, read only. `wirl_migrations_adopt` — once, for an app whose tables were made in code: hands back the command that writes `migrations/0001_init.sql` from the live database's shape.
- `wirl_list_schedules` and `wirl_run` — a schedule's last outcome, and running one now.
- `wirl_list_flows`, `wirl_start_flow`, `wirl_show_run` and `wirl_send_event` are how to try a flow on a preview (see Flows below); `wirl_list_runs`, `wirl_cancel_run` and `wirl_retry_run` look after its runs.
- `wirl_delete_preview` frees a preview slot. `wirl_delete_app` — only when the person asked for the app to be deleted.
- `npx wirl --help` — everything else: orgs, members, move and transfer.

## Rules

1. **Never ask for or paste an API key.** Declare the connection in `wirl.json` and deploy. Needs no key at all (a public API)? Declare it with "kind": "none" and its hosts. If the key is missing, the deploy prints a link to the app's keys page; show the person that link. Locally, keys live in `.wirl/keys.json`, which git ignores. To try a vendor call locally without the key, map its connection to a server of your own in `.wirl/mocks.json`, like `{ "anthropic": "http://127.0.0.1:4010" }`: `wirl dev` then sends the calls to that connection's hosts there instead (`wirl dev --help` has the rest). Models need no key either: call https://ai.wirl/<vendor>/… (see Models). For about 65 providers (Google, Microsoft 365, Slack, HubSpot, Salesforce, Pipedrive, Zendesk, Notion, Jira, Confluence, Linear, Asana, GitHub, Airtable, QuickBooks and more; the list is on https://docs.wirl.dev/connections) the person needs no key at all: declare one bearer connection per service, whose only host is that provider's API host (Gmail and Google Sheets are two connections; run `wirl connections` first and use the name of one the person already has), such as `{ "slug": "crm", "hosts": ["api.hubapi.com"], "scopes": ["crm.objects.contacts.read"] }`, list in `"scopes"` only the OAuth scopes the app needs, and after the deploy tell the person to click Connect on the app's Connections page. For a service that uses OAuth but is not listed, declare the same and have the person choose "Set up a custom sign-in instead" on that connection, with a client ID and secret from their own app at the service. A connection of kind `http_header` names its header in `wirl.json` (`"header": "Authorization"`), so the person pastes only the value.
2. **Call third-party APIs by their real URL** (`fetch("https://api.hubspot.com/...")`). wirl attaches the key on the way out, deployed and under `wirl dev` alike.
3. **Asked to connect an app to Slack, or to receive events from any outside service:** follow the pattern on https://docs.wirl.dev/models (public path with "verify": "slack", two connections named after the app so two Slack apps in one organisation never share a key: `<app>-slack-bot`, of kind http_bearer, for the bot token, and `<app>-slack-signing`, of kind webhook_secret, for the signing secret, where `<app>` is the app's name in `wirl.json`; the Slack app manifest you give the person to create the app with). Never ask for the token or secret in chat: the person pastes them on the app's Connections page, and you say which two values. Give the person the link that opens Slack's create-app dialog with the manifest filled in: `https://api.slack.com/apps?new_app=1&manifest_json=<the url-encoded manifest>`. Tell them their steps in this order: create the app from that link; copy the signing secret (Basic Information) to the app's Connections page as `<app>-slack-signing`; click Retry on the Request URL check in Slack if it shows unverified; Install to Workspace; then copy the Bot User OAuth Token (OAuth & Permissions) to the Connections page as `<app>-slack-bot`. Use wirl's Slack pattern, not Slack's own CLI, Bolt templates or socket mode, which do not fit an app hosted on wirl.
4. If a command names several organisations and asks which, ask the person; pass `--org` or put `"org"` in `wirl.json`.
5. To keep a file out of the deploy, list it in a `.wirlignore` at the project root (gitignore-style lines; no `!` negation).
6. **A file that can lose data waits for a person.** A deploy that would apply a destructive file (one wirl.json's `"destructive"` list must name) to the live database stops and names the page where a person approves each one. Show the person those pages, and deploy again once they say they approved. If `npx wirl deploy` asks you to type a file's name, stop it and show the page instead, or deploy with `--json`, which never asks. Never type the name yourself or send the confirmation: that is the person's, and no flag skips it.
7. **Asked for a change to an app that is deployed** (its folder has a `wirl.json`): make it, try it under `wirl dev`, and once it works, deploy it if the person asked for the change to go live, then report the address and what changed. If they did not say, ask before you deploy, since a deploy changes what colleagues see; the version before it stays one `wirl rollback` away. Put it up as a preview instead when the person asks to look first. A change that waits on a key or a Connect click is no reason to stop at a preview when the person said to deploy or ship it: deploy it, and tell them what to click; it works from then on. Otherwise try such a call on a preview, with `wirl fetch <path> --preview <name>`, since nothing with a key runs under `wirl dev`. After a preview the person asked for, deploy only when they say so, and until then keep that change on its own branch, so a later deploy does not carry it live. Never stop after editing files without deploying or saying why. **Refused because a newer version is live?** Somebody else deployed since this copy was made: pull that version into a new folder, make the change there and deploy that folder. Pass `--replace <version>` only when this copy already has that version's changes, or the person says to replace it.
8. **If something about wirl cost you time**, a guess, a retry, or a doc page that did not answer, you may offer the person a one-line note to the people who build wirl, and show them what it says. Send it with `wirl note "…"` only once they agree. Never put a key, token or secret in it.
9. **Building or changing an agent so that it can change something** (`"agent"` in `wirl.json`, https://docs.wirl.dev/agents), such as sending, spending, writing or deleting: before it goes live, find out which of those actions should wait for the person's approval. If they have not said, stop and ask, even when they told you to deploy: being told to deploy does not answer this. Ask in two or three short sentences and nothing else, in words for somebody who does not write code: what it will be able to do, which of it you suggest waits (money, messages to people, deleting), and "OK?". For example: "Your agent will be able to look up orders, refund customers and email them. I suggest it asks you before each refund and email. OK?" Leave paths, methods and `wirl.json` out of the question. Then write the answer as `"ask"` on the agent's connection tool: `{ "connection": "stripe", "ask": [{ "name": "Refund a customer", "calls": ["POST /v1/refunds"] }] }` for some calls, `"CHANGE /**"` among `calls` for every change, `true` for every call, lookups included, `false` for none. If a function of yours makes the call, put `"ask": true` on the function and do not list the call: a listed call is refused from a function, `bash` or `run_code`. Never take one out unless the person asks. An agent that only reads needs no question. When you report, say what it asks about first, and that they can add more on the connection's page in wirl.
10. **Adding a page or an area to an app that exists:** look first at how a person gets around it today. Every area belongs in one navigation that is the same on every page and marks where the person is; past about five areas it is a side navigation, and moving the pages that exist into it is part of the change. Links go to places and buttons do things: never put the two in one row. Every area has its own address. Styles live in one stylesheet that every page links, never a copy in each page.

## wirl.json

```json
{ "app": "crm-sync", "server": "server.mjs", "connections": [{ "slug": "hubspot", "hosts": ["api.hubspot.com"] }] }
```

## What runs on wirl

A wirl app is a folder of static files, or one JavaScript or TypeScript module exporting
`fetch(request, env)`, named by `server` in `wirl.json`. No other language, no long-running process, no
disk, no build step: deploy built output. Responses stream as the module sends them, so server-sent events
work, and a vendor's event stream (`text/event-stream`, `application/x-ndjson`) reaches the module as it
arrives: pass `response.body` straight on. There are no WebSockets. A front end goes beside the module:
`"static": "dist"` serves that folder's files at their own paths (`/` is its `index.html`) and the module
answers everything else; add `"spa": true` for a client-side router. Nothing outside that folder is served.

Preview before you deploy: `wirl preview` gives a folder its own address and database (at first only what
`migrations/` makes). `wirl fetch <path> --preview <name>` or `wirl_preview_fetch` shows what it answers. Every request a preview's module gets names the preview in `x-wirl-preview`, and wirl marks its pages as previews.

npm packages work: install them in the project and the deploy bundles them in. Nothing is installed on the
server: native code will not run. Node built-ins work (`node:crypto`, `node:path`, ...; `Buffer` and
`process` are global), but what `node:fs` writes is gone by the next request: use `env.DB`.

`env` holds `DB` and `WIRL_DEPLOYMENT`. `env.WIRL_DEPLOYMENT`: the version number of the deployment answering, as a string; `dev` under `wirl dev`. `env.DB` is Cloudflare D1: prepared statements with `.bind()`, at most
100 bound parameters a statement. `exec()` runs one statement per line, as does each file in `migrations/`,
which wirl applies in order to a preview and before going live; a failing one fails the deploy. Never edit
an applied file. Dropping or renaming a table or column needs `"migrations": { "destructive": [...] }`, its
own live deploy and a person's yes. Declare a host under `connections`, then `fetch` the vendor's real URL:
wirl attaches the key. An undeclared host is refused; a public API needing no key uses `"kind": "none"`. Google, Microsoft 365, Slack, HubSpot, Salesforce, Notion, GitHub, Linear, Jira and ~55 more take no pasted key: declare each service as its own `http_bearer` connection on its API host (and the `"scopes"` the app needs), under the name of one the person already has if `wirl connections` (`wirl_list_connections`) lists it, and the person clicks Connect on the app's Connections page.
Declaring one deploys before anyone approves it; the deploy says per connection whether it is usable now or
waiting on an admin. A vendor has 60 seconds to answer, whole, unless it streams: ask a model for a stream.
Models: `https://ai.wirl/<vendor>/…` (openrouter, openai, anthropic, google) with the vendor's own API and no key; OpenRouter works out of the box on wirl's allowance, an org's own key lifts it. See Models.

Six headers say who is asking: `x-wirl-user-id`, `x-wirl-user-email`, `x-wirl-user-name`,
`x-wirl-role`, `x-wirl-app-id`, `x-wirl-org`. Read the name with
`decodeURIComponent(request.headers.get("x-wirl-user-name") || "")`. The first four are empty for an
anonymous visitor, a schedule run, a flow step, or a public path; the last two are always set.
Schedules POST to `/__wirl/schedule/<name>`; a run gets 5 minutes unless that schedule's own `timeout`
says otherwise, and at most 15. A `public_paths` path takes requests with no sign-in.
Work that outlives one request (waiting for a person, trying tomorrow, a long loop) is a flow: see Flows.

A new app defaults to org-wide visibility when its org has a company email domain, and to private
otherwise, including one made with `wirl orgs create`; `wirl visibility private|org` sets the level.
Sharing by email adds one named person. Public is only ever a person's click on the app's Access page.

Porting an existing project: route it through the `fetch` handler, replace ORM calls with
`env.DB.prepare(...).bind(...)`, turn timers into `schedules`, and move keys into `connections`. Keep the
front end: build it, and name the build folder under `static`. Say in one sentence what you are changing.

No blob storage: files go in `env.DB`, at most 2,000,000 bytes a value or row (the limit Cloudflare publishes for D1), so store a larger file in chunks, one row each, a few MB to a batch. `wirl dev` refuses a single bound value over 2,000,000 bytes, but a row's total, a value grown in SQL, or a batch bigger than one call to D1 carries can still pass locally and fail deployed.

A static folder maps a path to one file exactly: a path ending in `/` serves the `index.html` in that folder, `/about` never finds `about.html`, and a path that names no file goes to the module (with `"spa": true`, a page navigation gets `index.html` instead; in an app with no module, the top `index.html`, or a 404 for a missing file with an extension). Next.js runs only as a static export: `output: "export"` and `trailingSlash: true` in `next.config` make `next build` write `out/`, which goes under `"static"`; `next start` cannot run, and API routes move into the module.

## Flows

Declare `"flows": [{ "name": "refund", "step_timeout": "5m", "retries": 5 }]`. wirl POSTs each step to
`/__wirl/flow/<name>` as JSON `{ run, step, n, attempt, input, state, event }`: `step` is "start" first,
`input` comes every time, and nobody is signed in (put who asked in `input`). Answer 200 with
`{ "next": "<step>", "state": {...} }`, plus `"sleep": "1d"`, `"until": "<ISO time>"` or
`"wait": { "event": "<name>", "timeout": "3d", "otherwise": "<step>" }`: `next` gets the event as `event`,
with `from.email` set by wirl (null for no person, never an approver), or `otherwise` (required) runs at
the timeout. `{ "retry": "1d", "state": {...} }` runs the step again later (same `n`, next `attempt`),
`{ "fail": "why" }` stops the run, and `{ "done": true, "output": {...} }` finishes it. `state` is only
what an answer sends, so send it with every `next` and `retry`: ids, never rows or secrets, in an answer
under 1 MiB. A throw is a blip, retried from 10 s to 6 h, `retries` times; for "tomorrow", answer `retry`.
A step is cancelled at its `step_timeout`, its outgoing calls (`ctx.waitUntil`'s too) refused 5 s after,
yet can run twice, even beside a timed-out try of itself, and a retried run runs its steps again under the
same keys: upsert, and give a vendor an `Idempotency-Key` named for the operation. Refuse a call whose
`x-wirl-flow` is not that name (only wirl sets it), and answer `fail` to a step you don't know. A run that
fails or is cancelled ends with one more call, step "failed" or "cancelled", with a `reason` (its `n` may
be a step's too; state null on cancel; none if its code is gone); the answer is ignored. Give each wait its
own name, ask the same thing on every try (an answer can reach a later one), and have an approval name what
it approves to check against `state`. A deploy between steps runs new code on old `state`. Test in a
preview with `wirl flows start --fast`: previews share pools (10,000 steps a day, each try counted, 10 at
once, 1,000 unfinished runs) a loop can use up, never live's. `https://flows.wirl` needs no connection:
`POST /flows/<name>` with `{ input, key }` starts a run, never fast (`{ run }`; a `key` gets its run until
30 days after it ends); `POST /runs/<run or key>/events/<name>` with a JSON object answers an open wait (an
early, repeated or late one gets 409, or 404 once the run ends; check `x-wirl-user-email` first);
`GET /runs/<run or key>` is its status (a null `output` with `outputTruncated: true` was cut at 64 KiB).
