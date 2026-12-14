---
title: "Homebase Can Sign In Through didi.sh"
lede: "id.didi.sh can now issue tokens for Homebase, the one connector a firm's partners use in Claude, so each partner signs in as themselves and their firm comes with them."
publish: true
date_created: 2026-12-14
date_modified: 2026-12-14
date_authored_initial_draft: 2026-12-14
date_authored_current_draft: 2026-12-14
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
tags:
  - OAuth
  - Claude-Connectors
  - Homebase
  - Id-Didi-Sh
files_changed:
  - config/config.exs
---

## Why Care?

Homebase (vc-homebase-harness) is the connector a firm's partners add to
Claude to reach the firm's own material, starting with Humain's investment
thesis. Every change a partner makes is credited to them, so Homebase has to
know who they are and which firm they're working for. didi.sh already holds
both.

## What's New?

- **`https://homebase.lossless-group.workers.dev` is a registered OAuth
  resource,** named "Homebase". A Claude connector at
  `https://homebase.lossless-group.workers.dev/mcp` can now get a token for it.
- **Its tokens are its own.** Their audience is Homebase's address, so they're
  refused by every other didi.sh service, and other services' tokens are
  refused by Homebase.
- **The firm travels in the token.** Homebase reads the person (`sub`) and
  the firm they chose at sign-in (`entity.slug`), and lets in only partners
  it lists for that firm.

Not deployed with this change: id.didi.sh needs a `fly deploy` before the
registration is live.
