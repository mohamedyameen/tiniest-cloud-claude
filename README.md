# Tiniest Cloud for Claude

Build and put unlimited apps, websites, dashboards and reports online, free and secure, right
from a conversation with Claude, on [Tiniest Cloud](https://tiniest.cloud). Each one comes with
sign-in, a database, realtime, push notifications, scheduled jobs and AI built in — with no keys
to manage and no server to set up.

This plugin adds two skills:

- **The `tiny` skill**, which tells Claude how to build for the platform — a frontend
  using the `tiny` SDK, no login flow, no `localStorage`, no server of its own (server logic
  goes in backend functions).
- **The `tiny-design` skill**, which tells Claude how what it builds should look: a direction
  chosen for the product and its industry, its own palette and type, balanced screens, quick
  purposeful motion, light and dark, and a checklist — with a playbook each for apps, websites,
  dashboards, presentations and forms. When you have design standards of your own (a design
  system, components, a brand guide), those come first.

It also adds the **Tiniest Cloud connector**, the same one as in the Claude directory, which
is where the tools come from. With it, Claude can deploy an app and get a live URL, save a draft and
look at it before it goes live, take an app offline without deleting it, share an app by email,
roll back to an earlier version, connect a third-party API without putting its key in the page,
let an app take payments into your own Stripe or Razorpay account, schedule recurring work, put
an app on your own domain, and read or change the data an app has saved.

## Install

**Claude (web, desktop, mobile and Cowork):** open Customize → Plugins → Discover, find
*Tiniest Cloud* and add it. That adds the skills and the **Tiniest Cloud** connector together.

**Claude Code:**

    /plugin marketplace add mohamedyameen/tiniest-cloud-claude
    /plugin install tiniest-cloud@tiniest-cloud

The Tiniest Cloud connector also reaches Claude Code signed in to the same account.

The first time Claude uses a Tiniest Cloud tool, your browser opens to sign in (or create a
free account). There is nothing to paste.

## Try it

- "Build a small expense tracker and put it on Tiniest Cloud."
- "What apps do I have on Tiniest Cloud?"
- "Share my notes app with sam@example.com."

## What it sends

The plugin is two skills, which are text, and the connector's address: it has no code of its
own and stores nothing. The connector is what talks to Tiniest Cloud at `app.tiniest.cloud`,
and only when Claude calls one of its tools on your behalf. It signs in through your browser;
the plugin reads no keys, environment variables or files.

**On your machine.** Where Claude has a shell (Claude Code), the skills have it build a project
there with ordinary commands, under your usual permission settings: `npm create
@tiniestcloud@latest` to start one, `npm install` and `npm run build`, then `zip` and `curl` to
send a large build as one zip to the upload address Tiniest Cloud gives. On claude.ai and the
desktop app nothing runs on your machine.

**Sent to Tiniest Cloud:**

- the files of a project you ask Claude to deploy, or that one zip;
- the email addresses of people you share a project with, and who may open it;
- entries you ask Claude to write to a project's saved data (a write replaces the entry's whole
  value);
- the settings of an API connection, scheduled job or webhook you set up (never an API key: you
  add keys in Tiniest Cloud itself);
- the input of a backend function or job you ask Claude to run, which then writes whatever it
  writes;
- a domain name, an icon or a prompt you ask Claude to save;
- a project's name and the setting to change, for the tools that publish an earlier version
  again, take a project offline, move it to a space or change its data mode or AI quality;
- a project's name for `modernize_app`, which has Tiniest Cloud's AI model rewrite that
  project's deployed code into a new version (the previous one stays restorable).

**Brought back into your conversation with Claude:** what the reading tools look up — a
project's saved data, its source code, its logs and builds, your projects and spaces and who is
in them. `preview_app` returns a one-time link that opens a project already signed in as you,
valid for 15 minutes. `create_app_key` returns the new key in its reply unless it is made in the
card, where only you see it.

No tool deletes a project, an entry, a connection, a domain, a job, a webhook or a key; you do
that in the Tiniest Cloud dashboard. The server is hosted.

## Privacy and support

- Privacy policy: https://tiniest.cloud/privacy
- Terms: https://tiniest.cloud/terms
- Support: support@tiniest.cloud

This repository contains only the Claude plugin: its manifest and the skills. The server
itself is hosted by Tiniest Cloud.
