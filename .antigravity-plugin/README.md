# Wirl for Antigravity

Wirl puts the internal tool you just built at a URL your colleagues can open, with company sign-in, a database and stored API keys already wired up. This plugin gives Antigravity Wirl's tools and a skill that says what runs on Wirl and which tool to use. More at https://wirl.dev and https://docs.wirl.dev.

## Set up

1. Add the plugin. Until it is in the Marketplace, run this in a terminal, or ask Antigravity to run it: `git clone --depth 1 https://github.com/Brycce/wirl-plugin ~/.gemini/config/plugins/wirl`. If you have the Antigravity CLI, `agy plugin install https://github.com/Brycce/wirl-plugin` does the same.
2. Sign in to Wirl. In the Antigravity App, open **Plugins > Installed**, choose Wirl and sign in; if Wirl is not listed, restart Antigravity. In the Antigravity CLI, run `/plugin`, open wirl under Installed and choose **Sign in**. Your browser opens, you allow access, and you paste the code it shows you back into Antigravity if it asks for one.

You need a Wirl account, which you can make while signing in. No key or token goes into any file of the plugin.

To put an app up from your computer you also need Node 22.13 or later. See "What needs a terminal" below.

## Things to ask

- "Put the app in this folder on Wirl so my team can open it."
- "Share the follow-ups app with dana@example.com."
- "Check the logs of my Wirl app and explain what is failing."
- "Put the last version of the app back."

## What Wirl's tools can do

The plugin connects one server, Wirl's hosted server at https://app.wirl.dev/mcp. Antigravity calls its tools as you, so they can do what you can do in Wirl, except make an app public, add members or make tokens. Besides reading (your apps, versions, previews, connections, schedules, flows and runs, an app's logs and outgoing calls, and a page of your app with a GET request), they can:

- **Publish:** `wirl_deploy` and `wirl_preview` create an app or a preview and hand back the command that uploads it from your computer. `wirl_rollback` changes which version of an app is live.
- **Change access:** `wirl_share` lets a named person open an app (as a viewer, or as an editor who can deploy it), `wirl_unshare` takes that back, and `wirl_visibility` sets an app to private or to everyone in your organisation.
- **Send:** `wirl_share` can email the person it shares the app with, from Wirl, to tell them. `wirl_preview_send` sends a POST, PUT, PATCH or DELETE request to your own app or preview, which acts on that app's data. `wirl_run` runs a schedule now, and `wirl_start_flow`, `wirl_send_event` and `wirl_retry_run` start, answer or retry a flow run, which runs your app's code. `wirl_note` sends the people who build Wirl a one-line note about a problem with Wirl, and only after you agree to it.
- **Delete:** `wirl_delete_app` deletes an app (it can be restored for 30 days), `wirl_delete_preview` deletes a preview, and `wirl_cancel_run` cancels a flow run.

No tool takes payments or moves money. The plugin's skill tells the agent to deploy only a change you asked to go live, and to delete an app only when you asked for that.

## What needs a terminal

The hosted server cannot read the files on your computer, so four tools do not upload anything themselves: `wirl_deploy`, `wirl_preview`, `wirl_pull` and `wirl_migrations_adopt` hand back the exact command to run in a terminal in your project. It is run as `npx wirl <command>`, which downloads Wirl's command-line program from npm. The first time on a computer, `npx wirl login` prints a link and a code for you to approve in the browser. Nothing is live until the command has run.

## What this plugin sends

The plugin runs nothing on your computer by itself: it has no hooks, no rules, no background processes and no local server. What the agent sends to https://app.wirl.dev/mcp is what each tool call carries, such as an app's name or the address to share it with. Your files go to Wirl only when a command you or the agent runs uploads the folder you deploy. Wirl's command-line program also reports the name of the command that ran, how long it took, its own version, the agent's name and the organisation and app it was for; set `WIRL_NO_TELEMETRY=1` to turn that off. It never reports prompts, code or keys.

Privacy: https://wirl.dev/privacy. Terms: https://wirl.dev/terms. Help: support@wirl.dev.

Licensed under the MIT licence. The source is at https://github.com/Brycce/wirl-plugin.
