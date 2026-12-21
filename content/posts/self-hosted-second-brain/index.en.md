---
title: "A self-hosted second brain that Claude can read from anywhere"
slug: self-hosted-second-brain
lang: en
date: 2026-12-21
description: "My Obsidian notes leave iCloud for my home server, and Claude reads them from the iPad or the web: LiveSync, CouchDB, n8n, MCP and OAuth, step by step."
tags:
  - Homelab
  - Docker
  - Obsidian
  - n8n
  - AI
---

My notes are the memory of all my projects. I wanted the AI I work with to be able to use them too, from any device, without handing them over to yet another service.

I keep everything in [Obsidian](https://obsidian.md): my electronics projects, my home lab log, the components I use, the drafts of this blog. When I work with Claude, these notes make all the difference: instead of explaining my project again in every conversation, I tell it to go and read the note.

The problem is that this only worked in one place. The vault was in iCloud, and Claude could only reach it through my MacBook Air, switched on and connected. With the Mac closed, or from the iPad: nothing. Yet at home I have [a Mac mini running Linux](/post/rack-10inch-mac-mini/) that never sleeps.

| | |
|---|---|
| **Notes** | Obsidian, about 540 files, on Mac and iPad |
| **Server** | M1 Mac mini, Fedora Asahi Remix, Docker |
| **Sync** | Self-hosted LiveSync, CouchDB, livesync-cli |
| **Access for Claude** | n8n (MCP Server Trigger), a small homemade service, mcp-auth-proxy |
| **Exposure** | Cloudflare Tunnel, no open port on the router |
| **Backup** | restic, every hour |
| **Time** | One evening, about two hours with Claude's help (n8n was already installed) |

## What I wanted

Before choosing any tools, I had five requirements:

1. **A single base for me and for the AI.** Not a "memory" hidden inside an app, but my notes, in Markdown, which I can read and correct.
2. **Access from anywhere**: the iPad, the web, and even when the Mac is closed.
3. **My notes at home**, with a full copy on each device to work offline.
4. **Limited rights for the AI.** It can read and suggest. It cannot edit, move or delete a note.
5. **Something predictable.** I looked at autonomous agents. I preferred to keep the Claude app for the conversation, with simple building blocks behind it.

## A vault designed for two readers

The technology is useless if the notes are unreadable. Mine follow the **IPCRA** method: five folders, `0-Inbox`, `1-Projets` (projects), `2-Casquettes` (hats), `3-Ressources` (resources) and `4-Archives`. Projects have an end; hats are ongoing responsibilities, like this blog or the home lab.

Two habits make them usable by an AI:

- **One context note per project**: goal, current state, decisions, next steps. It is the first thing Claude reads, and often the only one it needs.
- **A guide at the root of the vault**: what goes where, how to name a note, what an AI is allowed to do. The same rules apply to me.

What makes a note clear to an AI, an explicit title, a first sentence that says what it is about, links, also makes it clear to me six months later.

## The architecture

There are two separate paths: the sync between my devices, and Claude's access.

```mermaid
flowchart TB
    app["Mac and iPad<br/>Obsidian + LiveSync"]
    claude["Claude app<br/>web, iPad, Mac"]

    subgraph srv["Mac mini, Docker"]
        couch["CouchDB<br/>encrypted notes"]
        cli["livesync-cli"]
        vault[("Vault<br/>Markdown files")]
        proxy["mcp-auth-proxy<br/>GitHub sign-in"]
        n8n["n8n<br/>MCP Server Trigger"]
        api["vault-api<br/>access rules"]
        restic["restic<br/>every hour"]
    end

    app <-- "Cloudflare tunnel<br/>end-to-end encrypted" --> couch
    couch <--> cli
    cli <--> vault
    claude -- "Cloudflare tunnel<br/>OAuth" --> proxy
    proxy --> n8n
    n8n --> api
    api -- "read, write to 0-Inbox" --> vault
    vault --> restic

    classDef accent stroke-width:2px
    class vault accent
```

## Step 1: getting the notes out of iCloud

It all started with a silly question: how does a Linux server read an iCloud folder? Short answer: badly.

| Option | Works with the Mac closed | Verdict |
|---|---|---|
| **Self-hosted LiveSync** | Yes | Chosen: free, and everything stays at home |
| Obsidian Sync and its headless client | Yes | The simplest solution, but a paid one |
| rclone on iCloud Drive | Yes | Experimental, with two-factor authentication to redo by hand every 30 days |
| Regular copy from the Mac | No | Defeats the purpose |
| Git | Yes | Fragile on the iPad |

[Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) is a community plugin that syncs a vault through a **CouchDB** database you host yourself. Notes are **encrypted on the device** before they leave, file names included if you enable the option: neither CouchDB nor Cloudflare can read them.

CouchDB runs in a container, listening on `127.0.0.1` only. The Cloudflare tunnel gives it an HTTPS address, which Obsidian requires on the iPad. The settings that matter:

```ini
[couchdb]
single_node = true
max_document_size = 50000000

[chttpd]
require_valid_user = true
enable_cors = true
max_http_request_size = 4294967296

[cors]
credentials = true
origins = app://obsidian.md,capacitor://localhost,http://localhost
headers = accept, authorization, content-type, origin, referer
```

I created a dedicated user, limited to the vault's database: the administrator account is not used for syncing.

The first upload, 535 files, takes up about 220 MB in the database. After that, a note travels from one device to another in 3 to 6 seconds.

## Step 2: getting real files back on the server

An encrypted database is perfect for syncing and useless for everything else. The same project provides a command-line client, **livesync-cli**, with a Docker image for ARM64. In `daemon` mode, it behaves like one more device: it knows the encryption passphrase and keeps a folder of Markdown files up to date, in both directions.

It also has a safeguard I appreciate. If too many files have disappeared from the folder when it starts (more than ten, or more than a tenth of the vault if that is higher), it stops instead of spreading the deletions everywhere.

This is the main trade-off of this setup: **on the server, the notes exist in plain text**. Only my account can read the folder, but you have to trust your own machine.

## Step 3: backing up before going any further

Syncing is not a backup: a note deleted by mistake is gone everywhere within seconds. So before opening anything to an AI, **restic** takes an encrypted snapshot every hour, and keeps 48 hourly, 30 daily and 12 monthly ones. I tested a restore, because a backup that has never been restored is only a hope.

One thing is left to fix: the repository is on the same disk as the notes. It protects against a mistake, not against a server failure.

## Step 4: opening the vault to Claude

**MCP** (Model Context Protocol) is the protocol that lets you give tools to an AI. I could give it full access to the folder. I give it four tools, deliberately narrow (their names are in French, like my notes):

| Tool | What it does |
|---|---|
| `lire_contexte` | Returns the context note of a project or a hat |
| `chercher` | Searches for an exact text in the notes, 20 results at most |
| `lire_note` | Reads a whole note |
| `creer_note` | Creates a new note, in `0-Inbox` and nowhere else |

There is no tool to edit, move or delete. Claude drops its suggestions in the Inbox, and the sorting happens separately, once I have approved it.

### n8n as the way in, a small service for the rules

[n8n](https://n8n.io) is an automation tool you can host yourself. Its **MCP Server Trigger** node turns a workflow into an MCP server, with one node per tool. It will also run my next automations.

Yet n8n never touches the files. Each tool calls **vault-api**, a small homemade service, the only container on this path with access to the vault. The rules are written there in tested code, not in an instruction the model could forget. And Docker backs them up:

```yaml
# Excerpt: the whole vault read-only, except the Inbox
volumes:
  - /srv/vault/second-brain:/vault:ro
  - /srv/vault/second-brain/0-Inbox:/vault/0-Inbox:rw
```

Even with a bug in the service, the rest of the vault cannot be modified this way.

### The front door: OAuth

This is the least obvious part. A custom connector in Claude accepts OAuth or no authentication at all; a fixed token in a header is still reserved for some organizations. On my side, the n8n MCP trigger was protected by a token, which the Claude app cannot send. And Cloudflare Access, the natural idea with a tunnel, [currently fails with claude.ai](https://github.com/anthropics/claude-ai-mcp/issues/410).

The missing piece is called [mcp-auth-proxy](https://github.com/sigbit/mcp-auth-proxy). It sits in front of an MCP server and adds an OAuth sign-in to it, here with GitHub:

```bash
EXTERNAL_URL=https://notes.example.com
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
GITHUB_ALLOWED_USERS=my-account
```

**Never leave `GITHUB_ALLOWED_USERS` empty** if you don't filter some other way: any GitHub account could then sign in.

The Cloudflare tunnel points to this proxy, never to n8n. All that remains is to add the address in Claude, under Settings › Connectors, and sign in with GitHub.

## The evening's pitfalls

**"Access forbidden" in LiveSync.** The button that checks the server reads CouchDB's configuration, which is reserved for the administrator. With a limited user, the error is normal. The very first upload, on the other hand, deletes and recreates the database: I gave my user administrator rights for a few minutes, then took them away.

**The wrong vault.** I started configuring the plugin in the old iCloud vault instead of the copy. Two syncs on the same folder is a recipe for duplicates. Another surprise: on my Mac, `~/Documents` is synced by iCloud too. So the vault lives in `~/Obsidian`.

**The sync that falls asleep.** On the Mac, the plugin pauses when the Obsidian window is hidden. The "Keep replication active in the background" option fixes it.

**The DNS that remembers an absence.** The connector's subdomain had been tested before it existed. My local DNS remembered the answer "this name does not exist", and the sign-in page refused to open even though everything worked. I had to flush the DNS cache, then the Mac's:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## What it protects, and what it doesn't

- **The sync is end-to-end encrypted.** Cloudflare only sees unreadable content go by.
- **The connector is not.** When Claude reads a note, its content passes in plain text through Cloudflare, which decrypts the HTTPS, then through Anthropic. It comes with the use: for a hosted model to read a note, you have to send it the note.
- **Some notes stay out of reach.** A `prive` (private) tag, or a line in an exclusion list on the server, and the connector refuses to open them or to find them.
- **No secrets in the notes.** That is the vault's rule. Before opening access, run [gitleaks](https://github.com/gitleaks/gitleaks) on the folder: it spots keys and tokens in known formats, not a password slipped into a sentence.
- **The content of a note is data.** A web page copied into the vault may contain hidden instructions. Each answer from the service reminds the model that this text is not an instruction. It is not a guarantee, hence the value of limited rights.

## The result

My notes are on the Mac, the iPad and the server, up to date within seconds. And in a new conversation, I can ask "what does my Homelab note say?" or "save this to my notes", whether the Mac is open or not.

The first real note written by the connector was the report of its own installation. And to prepare this post, Claude read my notes, and my earlier posts, through it.

<!-- À COMPLÉTER : ressenti après quelques jours d'usage, surtout depuis l'iPad. -->

## What's next

The connector is only the first building block. With n8n in place, I would like to add:

- **Inbox sorting**, with daily notes split by topic.
- **A project summary**, suggested in the Inbox when a project's notes have changed.
- **Adding photos** through a messaging app, compressed and filed with the right note.
- **Sorting my email**, with a local model if the Mac mini can keep up.
- **A copy of the backups off the server**, and an alert when one of them fails.
