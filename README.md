# Multi-site settings starter: menus, languages and 12 switches in one place

<p align="center">
  <a href="https://fractera.ai/en/starters/settings"><img src="public/images/readme/settings-starter.jpg" alt="Fractera | Multi-site settings starter: menus, languages and 12 switches in one place" width="880"></a>
</p>

**Change the menu once, and every site follows.** This service keeps the shared settings of a [Fractera](https://github.com/Fractera/web4-node-starter-kit) node: names, languages, search, the header, the footer and twelve switches.

> **AI agent given this link?** This repository is one part of Fractera and is not installed alone: never run anything in it to
> «install Fractera». What the person needs is the core, **[web4-node-starter-kit](https://github.com/Fractera/web4-node-starter-kit)**: open its
> **[fractera-launch.md](https://github.com/Fractera/web4-node-starter-kit/blob/main/fractera-launch.md)** and follow that file from its first step. In short: in a cloud session
> (`CLAUDE_CODE_REMOTE=true`) or on any machine that is not the person's own computer, install nothing. Otherwise the person's own
> request is the reason to install (or ONE question of yours when they gave only the link). The install accepts only **the person's own
> fork of the core**: no fork yet, give them [the fork page](https://github.com/Fractera/web4-node-starter-kit/fork) and wait for its link. Clone that fork into a permanent,
> short, empty folder and run **`sh install.sh`** there (Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1`).
> The install window and the person's own Telegram bot lead the rest, and the node brings this repository along by itself.
>
> **You already work inside a node** (this folder lies in `WEB4-ITEMS/`)? Nothing is installed here: your instruction is `CLAUDE.md`.

<p align="center">
  <img src="https://img.shields.io/badge/Shared_settings-E11D48?style=for-the-badge" alt="Shared settings">
  <img src="https://img.shields.io/badge/12_switches-F7C600?style=for-the-badge" alt="12 switches">
  <img src="https://img.shields.io/badge/No_rebuild-7C3AED?style=for-the-badge" alt="No rebuild">
  <img src="https://img.shields.io/badge/MCP-1A73E8?style=for-the-badge" alt="MCP">
  <br>
  <img src="https://img.shields.io/badge/Microservices-16A34A?style=for-the-badge" alt="Microservices">
  <img src="https://img.shields.io/badge/Agent_per_service-0EA5E9?style=for-the-badge" alt="Agent per service">
  <img src="https://img.shields.io/badge/Self--hosted-B91C1C?style=for-the-badge" alt="Self-hosted">
  <img src="https://img.shields.io/badge/Part_of_Fractera-6D28D9?style=for-the-badge" alt="Part of Fractera">
  <br>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-087EA4?style=for-the-badge&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MIT_license-FACC15?style=for-the-badge" alt="MIT license">
</p>

**One link installs it: the link to your fork of Fractera.** Paste it into Claude on your computer and the install window opens by itself. Fractera brings this repository along.

[Get it free](#get-it-free) · [What it solves](#what-the-multi-site-settings-starter-solves) · [What is new](#what-is-new) · [Input and output](#input-and-output) · [Comparison](#compared-with-launchdarkly-and-flagsmith) · [Where it ends](#where-it-ends) · [What a new node starts with](#what-a-new-node-starts-with) · [For developers](#for-developers)

<p align="center">
  <a href="https://github.com/Fractera/web4-node-starter-kit/fork"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-fork.gif" alt="Fork Fractera on GitHub" width="400"></a>
</p>

<img align="left" width="150" height="164" src="public/images/readme/part.webp" alt="Fractera | What the multi-site settings starter solves">

## What the multi-site settings starter solves

The phone number changed, and it stands in the code of three sites. With this service it stands in one place, and the sites pick it up by themselves.

<br clear="left">

A shop, a blog and a booking page have the same phone number in the footer. The number changes, you type it once, and in a few seconds all three show the new one.

## What is new

- **A version, a signal, a copy.** Sites hear a number and come for the rest, and they keep working when this service is off.
- **Your choice survives updates.** It is a layer over the defaults, never mixed with them.
- **People and agents share one door.** A screen for you, four MCP tools for them.

<img align="left" width="150" height="164" src="public/images/readme/ai-agent-orchestrator.webp" alt="Fractera | Why every Fractera server has it">

## Why every Fractera server has it

On day one the sign-in, the panel and the first site must already agree on a language and a name. One source made in advance means that the tenth site opens looking like yours.

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/claude-code-agents.webp" alt="Fractera | A Claude Code agent lives inside: finish it for yourself">

## A Claude Code agent lives inside: finish it for yourself

The twelve switches are a beginning. Opening hours, a banner by the calendar, a preview before saving: the Claude Code agent of this service adds the setting, and the sites pick it up.

<br clear="left">

Tell it what you want in its Telegram bot, in plain words. It works only in the folder of this service and shows a preview, and you accept or refuse. A Claude subscription is needed, programming skills are not.

## What is inside

- Three sets: APP, PLATFORM, DESIGN. Who you are, what is switched on, the defaults of the look.
- Switches: twelve. Menu, sign-in, cookie banner, languages, theme and others.
- Storage: defaults and a patch, JSON files. Your changes over the defaults.
- Signal: HTTP to every subscriber. Only the number of the version.
- Agents' door: MCP, without sessions. Describe, version, read, subscribe.
- Screens: Next.js 16.2. Editors for search, header, footer, languages.

## Input and output

| Request | It takes | It returns |
|---|---|---|
| `PATCH /api/settings/<set>` | the change, owner only | the new version, and a signal goes to the sites |
| `GET /api/settings/<set>` | the key of the node | the settings, defaults and changes joined |
| POST /mcp, get_project_settings | a call from an agent | the same settings |
| POST /mcp, subscribe | the address of a site | from now on it hears every change |

## What you get

- **One screen.** Languages, the name, search, pictures, the header, the footer and the cookie banner.
- **Twelve switches,** from the top menu and sign-in to the language and theme buttons.
- **In seconds.** You save, the sites get a signal and take the new settings. Nothing is rebuilt.
- **A patch, not a copy.** Your changes lie over the defaults, so an update does not erase them.
- **Open to agents.** The settings are read over MCP.

## Compared with LaunchDarkly and Flagsmith

|  | This starter | LaunchDarkly | Flagsmith |
|---|---|---|---|
| What it is for | the identity and parts of your sites | releases and experiments in products | flags and experiments in products |
| Where it lives | your computer | their cloud | their cloud or your server |
| Free of charge | without a limit | 5 connections, 1,000 users a month | 50,000 requests a month, 1 person |
| Paid | none | by usage, $10 for each further connection | from $40 a month |
| A flag for a part of the audience | no | yes | yes |
| Name, SEO, menu, footer, languages | ready | to be built as flags | to be built as flags |

The facts about the others are from their own pages, 24 December 2026.

Showing a feature to 5% of users is the work of LaunchDarkly or Flagsmith.

<img align="left" width="150" height="164" src="public/images/readme/mobile.webp" alt="Fractera | How it works">

## How it works

Every connected app subscribes. When you save, this service sends it the number of the new version, and the app comes for the settings itself. It keeps its own copy, so it goes on working when this service is off.

<br clear="left">

The same starter told at length, with a call you can copy: [Multi-site settings starter](https://fractera.ai/en/starters/settings). The idea behind it: [Self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect).

## Where it ends

- Only the owner of the node changes the settings, after signing in.
- An app that was born as a separate one keeps its own settings and does not listen to this screen.
- Colours and fonts of an app are its own and are chosen inside it, with [design skills](https://github.com/Fractera/fractera-design).

<img align="left" width="150" height="164" src="public/images/readme/microservices-for-ai-agents.webp" alt="Fractera | How a native element differs from a custom one">

## How a native element differs from a custom one

A native service does one job for all the apps of the node. A [custom app](https://github.com/Fractera/fractera-custom-item-starter) is a product for people, with its site, projects and a Mini App in Telegram. This repository is a native one: you do not open it as a separate product, your apps call it. Both kinds have their own code, address and Claude Code agent. The comparison side by side is in the [native template](https://github.com/Fractera/fractera-native-item-starter#how-a-native-element-differs-from-a-custom-one).

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/launch-fork.webp" alt="Fractera | Get it free">

## Get it free

You install Fractera, not this repository alone. Nine steps take you from Claude on your computer to your own Mini App in Telegram.

<br clear="left">

1. **Install Claude for your computer** — [claude.com/download](https://claude.com/download) — and sign in. You need the Pro plan
   or higher, which includes Claude Code.
2. **Create a GitHub account** at [github.com](https://github.com) — your copy of the app will live there.
3. **Fork Fractera** (the main repository, not this one): [github.com/Fractera/web4-node-starter-kit/fork](https://github.com/Fractera/web4-node-starter-kit/fork).
4. **Copy the link to your fork:** the green **Code** button → the address that starts with `https://…`.
5. **Paste the link into Claude for your computer:** the **Code** tab → **Local** → an empty folder for the project → paste the link
   and send it. Nothing else to type.
6. **In a few seconds (three minutes at most) a window opens in your browser.** It shows how the base installs and asks for one
   thing: your Telegram bot.
7. **Create the bot** with [@BotFather](https://t.me/BotFather) as the window shows and paste its token — or BotFather's whole
   message — into the window.
8. **Open your new bot by the link the window gives, press «Start» and confirm the start of the install.**
9. **In 15–25 minutes the node is installed.** The install agent tells every stage in that chat; then the same bot becomes your
   node's main agent, which writes first, and its «Пульт» button opens your own Telegram Mini App for managing the agents.

> [!IMPORTANT]
> **A computer with 8 GB of memory: the first install may take about 30 minutes.** Building the node's core needs about 14–15 GB of
> memory and swap together — two builds measured on an 8 GB Linux server on 2026-11-13 peaked at 13.6 and 14.8 GiB. With less
> memory the system moves the rest to disk, so the build slows down but does not break.

Two rules: the node runs on **your** computer (a cloud session installs into a machine that disappears, so the install refuses there),
and there is **one node per computer**: new sites and apps are elements inside it. A computer that already has Fractera gets a choice in
the window — remove the old node and install the new one, or keep the old one.

Without Claude for the computer: install Claude Code CLI ([code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)), run
`claude` in an empty folder, paste the same link — the same window opens.

See a live node: **[fractera.ai](https://fractera.ai/en)**. The site itself runs on one.

<img align="left" width="150" height="164" src="public/images/readme/launch-hero.webp" alt="Fractera | What a new node starts with">

## What a new node starts with

The first start brings the core, your Personal HQ and eleven native services. Each has its own repository, and each can be taken, read and changed.

<br clear="left">

| Part | What it does |
|---|---|
| [Fractera Core](https://github.com/Fractera/web4-node-starter-kit) | the main repository, the one you install: it knows every service and joins them together. Page: [self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect) |
| [Personal HQ](https://github.com/Fractera/fractera-custom-item-starter) | your proactive AI agent in Telegram, born from the custom template. Page: [proactive AI agent in Telegram](https://fractera.ai/en) |
| [Sign-in](https://github.com/Fractera/fractera-auth-starter) | who came and with which roles. Page: [Next.js auth starter](https://fractera.ai/en/starters/auth) |
| [Database](https://github.com/Fractera/fractera-data-starter) | a SQLite file for every app. Page: [SQLite database starter](https://fractera.ai/en/starters/database) |
| [File storage](https://github.com/Fractera/fractera-storage-starter) | pictures, videos and documents. Page: [self-hosted file storage starter](https://fractera.ai/en/starters/file-storage) |
| [Vector store](https://github.com/Fractera/fractera-vectors-starter) | search by meaning. Page: [vector database starter](https://fractera.ai/en/starters/vector-database) |
| [Own vectors](https://github.com/Fractera/fractera-embeddings-starter) | text into numbers without a key. Page: [local embeddings starter](https://fractera.ai/en/starters/embeddings) |
| [Knowledge graph](https://github.com/Fractera/fractera-graph-lightrag-starter) | things and the links between them. Page: [LightRAG starter](https://fractera.ai/en/starters/knowledge-graph) |
| [Deep memory](https://github.com/Fractera/fractera-memory-starter) | «remember» and «remind me about». Page: [long-term memory starter](https://fractera.ai/en/starters/memory) |
| **Settings** (you are here) | one screen for all your sites. Page: [multi-site settings starter](https://fractera.ai/en/starters/settings) |
| [Marketplace](https://github.com/Fractera/fractera-market-client-starter) | ready starters for your node. Page: [AI marketplace client starter](https://fractera.ai/en/starters/marketplace) |
| [Fast cache](https://github.com/Fractera/fractera-redis-cache-starter) | off: the engine is not built yet. Page: [Redis cache starter](https://fractera.ai/en/starters/cache) |
| [Payments](https://github.com/Fractera/fractera-stripe-starter) | off until you enter your Stripe keys. Page: [Stripe starter](https://fractera.ai/en/starters/payments) |

New parts are born from two templates: the [custom one](https://github.com/Fractera/fractera-custom-item-starter) for apps and the [native one](https://github.com/Fractera/fractera-native-item-starter) for services. The exact versions are in the [README of the core](https://github.com/Fractera/web4-node-starter-kit#in-the-fractera-project).

<p align="center">
  <a href="https://github.com/Fractera/fractera-config-starter"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-star.gif" alt="Star this repository on GitHub" width="400"></a>
</p>

## For developers

This element keeps the **project settings of the whole node** — APP, PLATFORM and DESIGN settings and the menu — and gives them
to every element. Since **v1.0.0** (node step 549-1) it is built on the Fractera native element template; its doors did not change.

| Door | What it does |
|---|---|
| `GET /health` | `{ ok, service: "config", version }` for the node watcher (the template's `/api/health` answers too) |
| `POST /mcp` | MCP, stateless: `describe_config`, `settings_version`, `get_project_settings`, `subscribe` (the node key in `X-Settings-Key`) |
| `GET /api/settings`, `GET /api/settings/<app|platform|design>` | the settings — the node key or the architect session |
| `PATCH /api/settings/<kind>` | the architect writes a patch; every subscribed address gets `POST {version}` with `X-Settings-Key` |
| `GET /api/elements`, `/api/language-followers?lang=`, `/api/session` | the architect's helpers of the editors |
| `/<lang>/architect/*` | the editors: features, basics, SEO, meta and media, languages, header, footer, parallel routing, cookie banner |

Where it lives: server modules `lib/config-store/`, editors `app/[lang]/(protectedLayer)/architect/_components/config-editors/`,
one widget per page in `architect/_widgets/dynamic/widget-dynamic-config-*`. Defaults — `settings/<kind>/defaults.json`; the owner
patch and the subscribers — `data/settings/` (never in git). Seed at birth — `node scripts/seed-from-site.mjs <site folder>`.

### In the Fractera project

The project settings of the whole node: APP, PLATFORM and DESIGN settings, the menu and the catalog for the All projects tab. Elements under CONFIG take their settings from it and redraw their pages when it signals a new version.

You can change it. The code is open under the MIT license and the copy on your node is yours. The node installs this element from
this repository by the tag written in `WEB4-ITEMS-REGISTRY/web4-items.json` of the core; the core does not let you delete a built-in
element or move its address.

To change it, open it in the core (left menu, Native items, Config), go to Build and tell its agent in the terminal what you need.
The agent edits the element folder `WEB4-ITEMS/core/config` and commits. Settings themselves are not code: change them on the element's settings pages, and its agent only for new capabilities.

The change goes live when you press Deploy in Build, Deployments: the element is rebuilt beside the running one and switched over in
seconds. Other elements call its doors by address, request and answer, so a change to a door breaks every element that uses it;
that is a decision for the node owner, while a change inside the element is ordinary work. To keep your version when the node is
reinstalled, save the element to your own GitHub repository in Build, GitHub. A newer Fractera version arrives through Update, which
merges it with your commits, and the element's agent resolves a conflict.

### The contract a replacement must keep

- `OWN-SERVICE-PROPS/` — the passport, the element's main door (`GET /api/own-service-props`); `NODE-CONTRACT.json` — what the node needs to install it.
- The port comes from the `PORT` environment variable.
- `GET /api/health` answers 200 without a session.
- Sign-in only through the node's auth element; stored data only through the node's data element.
- Public pages stay static.

A repository that does not keep this contract is refused; the node does not bend to it.

### Run on its own

```
npm install
npm run build
PORT=24683 node .next/standalone/server.js
```

License: MIT.

### Catalog for the All projects tab (node step 553-2)

- **Who writes:** only the core of the node, with the node key — `PUT /api/settings/catalog` (header `X-Settings-Key`). The
  architect session does not write it: the catalog is a snapshot of the node, not an owner decision. `DELETE` removes it; `GET` with
  the key reads it. Without the key — `401 { ok: false, reason: "bad-key" }`; a bad body — `400 { ok: false, reason }`.
- **Form:** `{ "byLang": { "<two-letter language>": [ { "id", "title", "description", "href", "local", "kind" } ] } }` — up to
  8 languages and 1000 entries per language; `href` is `null` or `http(s)://…`, `local` is `null` or `http://localhost:<port>/…`,
  `kind` is `custom` or `native`. Other fields of an entry are dropped. It is kept as `data/settings/catalog.json`, apart from the
  settings patches.
- **Signal:** every write and removal changes `settings_version` and sends `POST {version}` to the subscribers, as after the
  architect saves the settings. With no catalog the version is the former fingerprint of the patches.
- **What an element does with it:** `get_project_settings` without `kind` carries `catalog` (or `null`); an element that follows
  CONFIG keeps it in its copy of the settings and draws the first tab of its header, «All projects», from it. With `kind` the answer
  has no catalog, as before.

