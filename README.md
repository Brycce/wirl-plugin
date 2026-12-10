# wirl for Claude

wirl puts the internal tool you just built at a URL your colleagues can open, with company sign-in, a database and vaulted API keys already wired up. This plugin gives Claude wirl's tools and a skill that says what runs on wirl and which tool to reach for. More at https://wirl.dev and https://docs.wirl.dev.

## Install

In a terminal, in one line:

    claude plugin install wirl --marketplace Brycce/wirl-plugin

Or in two steps:

    claude plugin marketplace add Brycce/wirl-plugin
    claude plugin install wirl@wirl

Or from inside a Claude Code session:

    /plugin marketplace add Brycce/wirl-plugin
    /plugin install wirl@wirl

## Sign in

wirl's tools need you signed in. Run `/mcp` inside Claude Code, choose wirl, and follow the steps in the browser. No key or token goes into any file of the plugin.

After you allow it, Claude can build, deploy, share and manage connections as you; it can never make a tool public, add members or make tokens.

## What needs a terminal

The hosted server cannot read the files on your machine, so four tools do not upload anything themselves: `wirl_deploy`, `wirl_preview`, `wirl_pull` and `wirl_migrations_adopt` make what they can on wirl's side and hand back the exact command to run in a terminal in your project. It is run as `npx wirl <command>`, which needs Node 22.13 or later and nothing installed, and the first time on a machine `npx wirl login` prints a link and a code for you to approve in the browser. Where Claude has no terminal to run it in, it gives you the command to run yourself, and nothing is live until it has run.

Everything else (sharing, visibility, logs, versions, rollback, looking at a preview, flows) is a tool Claude calls directly.

## If you already use wirl another way

This plugin replaces two earlier ways of connecting wirl, and should not sit beside them.

- `claude mcp add wirl ...`: run `claude mcp remove wirl`. Otherwise Claude sees wirl's tools twice.
- The project skill that `npx wirl init` writes to `.claude/skills/wirl/SKILL.md`: delete it. It tells Claude to run `npx wirl` commands and to add the same server with `claude mcp add`, which the plugin's skill does not, and Claude would load both.

The plugin's skill is `/wirl:wirl`.

## What this plugin sends

The plugin runs nothing on your machine: it has no hooks, no commands and no local server. It connects Claude to wirl's hosted server at https://app.wirl.dev/mcp, and you sign in to that server in your browser. What Claude sends there is what each tool call carries, such as an app's name or the address to share it with, and never your files: the four tools that need files hand back a command instead, as the section above says. The plugin itself fetches and sends nothing else. If something about wirl got in Claude's way, Claude may offer to send a one-line note about it to the people who build wirl, and shows you the note first; it runs `npx wirl note` only if you agree. The command a tool hands back, which you or Claude run in a terminal, is what downloads wirl's command-line program from npm and uploads the folder you deploy.

Licensed under the MIT licence. The source is at https://github.com/Brycce/wirl-plugin.
