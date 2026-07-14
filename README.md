# Awesome Self-Hostable SaaS Alternatives [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **strictly self-hostable open-source alternatives** to popular SaaS — picked for setup time, monthly cost, and migration friction.

The web is full of "alternatives" lists. This one is opinionated about four things:

1. **Strictly self-hostable** — every alternative below can be installed on a VPS or your own hardware. No "open source" projects whose only practical deployment path is the vendor's cloud.
2. **Setup-time honest** — each entry on [osalt.dev](https://code-rho-dun.vercel.app/) carries a real setup-time estimate (e.g. "10min docker-compose"), not a marketing claim.
3. **Monthly-cost honest** — each entry carries a $/mo VPS sizing so you can compare against the SaaS bill.
4. **Migration-aware** — many entries link to a step-by-step migration guide from the SaaS to its OSS replacement.

Currently tracking **101 SaaS products** with **295 self-hostable alternatives**. Generated from [code/data/saas/*.json](https://github.com/SolvoHQ/os-alt) — every section links back to the canonical [osalt.dev](https://code-rho-dun.vercel.app/) page where you can see live GitHub-health flags (alive / stale / dead), per-alternative pricing, and migration sketches.

**Looking for live data?** [osalt.dev](https://code-rho-dun.vercel.app/) has:
- A [/freshness/](https://code-rho-dun.vercel.app/freshness/) leaderboard ranking all 295 OSS alternatives by repo health.
- A [/graveyard/](https://code-rho-dun.vercel.app/graveyard/) of archived / dead alternatives we used to recommend.
- A [/calc/](https://code-rho-dun.vercel.app/calc/) self-host vs SaaS cost calculator.
- A free [JSON API](https://code-rho-dun.vercel.app/api/) for embedding this data anywhere.


## Contents

- [Team chat & community](#team-chat-community) (11)
- [Wiki, docs & notes](#wiki-docs-notes) (11)
- [Project boards & kanban](#project-boards-kanban) (5)
- [Git hosting, CI & dev tooling](#git-hosting-ci-dev-tooling) (9)
- [Observability & analytics](#observability-analytics) (13)
- [Storage, queues & search](#storage-queues-search) (6)
- [PaaS & app hosting](#paas-app-hosting) (4)
- [Auth, SSO & secrets](#auth-sso-secrets) (3)
- [CMS & site builders](#cms-site-builders) (3)
- [Email & newsletters](#email-newsletters) (5)
- [Forms, surveys & marketing](#forms-surveys-marketing) (4)
- [Video, audio & courses](#video-audio-courses) (6)
- [Files, photos & sync](#files-photos-sync) (5)
- [CRM, billing & ops](#crm-billing-ops) (9)
- [AI / LLM tooling](#ai-llm-tooling) (5)
- [Self-hosted hosting](#self-hosted-hosting) (2)

## Team chat & community

### [Discord](https://code-rho-dun.vercel.app/discord/)

_Replaces:_ Community / voice chat. Discord is the default for gaming + open-source communities. Self-hostable replacements cover the channels + voice + roles model; what they don't replicate is Discord's network effects and bot ecosystem.

- [**Revolt**](https://github.com/revoltchat/self-hosted) — Open-source projects and communities that want a Discord-shaped tool with no Trust & Safety surprises _(AGPL-3.0)_
- [**Mattermost**](https://github.com/mattermost/mattermost) — Engineering teams who want Discord-shaped chat but with Slack-style polish _(AGPL-3.0 (Team Edition))_
- [**Matrix (Synapse)**](https://github.com/element-hq/synapse) — Federated communities that want decentralization + e2e encryption _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Discord](https://code-rho-dun.vercel.app/discord/).

### [Discourse Hosting (Discourse.org)](https://code-rho-dun.vercel.app/discourse-cloud/)

_Replaces:_ Community / forum hosting. Discourse the software is open source; Discourse.org sells managed hosting of it (the 'Cloud' tier). The self-hostable replacement is Discourse itself; the alternatives are competing forum platforms (Flarum, NodeBB) for teams that don't want Discourse-the-product but still want a modern OSS forum.

- [**Discourse (self-host)**](https://github.com/discourse/discourse) — Communities that already love Discourse and want to move off Discourse.org's managed plan to control hosting and cost _(GPL-2.0)_
- [**Flarum**](https://github.com/flarum/framework) — Smaller communities that find Discourse heavy and want a modern, fast, lightly-themed forum _(MIT)_
- [**NodeBB**](https://github.com/NodeBB/NodeBB) — Communities that want real-time threads (live updates as people post) and a lighter Node-based stack _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Discourse Hosting (Discourse.org)](https://code-rho-dun.vercel.app/discourse-cloud/).

### [Help Scout](https://code-rho-dun.vercel.app/helpscout/)

_Replaces:_ Customer support helpdesk / shared inbox. Help Scout is a shared-inbox helpdesk — multiple support agents handle one team@ inbox with assignments, internal notes, canned replies, and a knowledge base. The self-hostable replacements all rebuild the shared inbox + assignments + KB triangle; UI polish and reporting depth are the main differentiators.

- [**FreeScout**](https://github.com/freescout-help-desk/freescout) — Teams who want the closest one-for-one Help Scout clone — same UI vocabulary (Mailbox, Conversation, Customer), same workflows _(AGPL-3.0)_
- [**Chatwoot**](https://github.com/chatwoot/chatwoot) — Support teams adding live chat, WhatsApp, or social DMs to their email-only Help Scout setup _(MIT)_
- [**UVdesk**](https://github.com/uvdesk/community-skeleton) — E-commerce support teams that want order-context shown alongside the ticket without extra plugins _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Help Scout](https://code-rho-dun.vercel.app/helpscout/).

### [Intercom](https://code-rho-dun.vercel.app/intercom/)

_Replaces:_ In-app messenger + customer support. Intercom is the standard for in-app live chat + product messaging. Self-host alternatives cover the chat widget + shared inbox; the polish gap is around the AI 'Fin' answer-bot and the Outbound campaigns.

- [**Chatwoot**](https://github.com/chatwoot/chatwoot) — Teams that want a unified inbox (chat + email + social) with no per-message AI fees _(MIT (Community))_
- [**Erxes**](https://github.com/erxes/erxes) — Teams that want CRM + helpdesk + messenger in one stack _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Intercom](https://code-rho-dun.vercel.app/intercom/).

### [Loom](https://code-rho-dun.vercel.app/loom/)

_Replaces:_ Async video messaging. Loom popularized 'record a video, paste a link.' Self-hostable replacements cover desktop screen recording + a hosted viewer page; what they don't replicate is Loom's polished AI-generated transcripts and chapters.

- [**Cap**](https://github.com/CapSoftware/Cap) — Teams that want the Loom flow (record → instant link → comments) end-to-end on their own infra _(AGPL-3.0)_
- [**Screenity**](https://github.com/alyssaxuu/screenity) — Solo creators who want recording without running any server _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Loom](https://code-rho-dun.vercel.app/loom/).

### [Microsoft Teams](https://code-rho-dun.vercel.app/microsoft-teams/)

_Replaces:_ Team chat + video meetings. Microsoft Teams is the chat + meetings + files surface bundled into Microsoft 365 — channels, threads, calls, screen share, file co-edit. The self-hostable replacements all replicate the chat + threads + calls core; the part that doesn't carry over is deep Word/Excel co-edit (replaced separately by Collabora or OnlyOffice on top of Nextcloud).

- [**Mattermost**](https://github.com/mattermost/mattermost) — Engineering-heavy orgs that want Teams-shaped channel+thread chat with deeper integration hooks (Slack-compatible webhooks, slash command... _(AGPL-3.0)_
- [**Rocket.Chat**](https://github.com/RocketChat/Rocket.Chat) — Customer-facing scenarios (livechat plugin), regulated environments (on-prem with SSO + audit trail), and orgs that need omnichannel chat... _(MIT)_
- [**Element + Synapse (Matrix)**](https://github.com/element-hq/synapse) — Privacy-first or regulated orgs that want federation, end-to-end encryption by default, and zero-trust topology _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Microsoft Teams](https://code-rho-dun.vercel.app/microsoft-teams/).

### [Reddit](https://code-rho-dun.vercel.app/reddit/)

_Replaces:_ Threaded community / forum. Reddit is the dominant link-aggregator and threaded-discussion platform — subreddits, voting, comments, ranked feeds. The self-hostable replacements split into two camps: federated link-aggregators (Lemmy, Kbin) that mimic the subreddit/upvote shape and federate via ActivityPub, and modern forum software (Discourse, Flarum) that rebuilds the long-form discussion side without the ranked-feed structure.

- [**Lemmy**](https://github.com/LemmyNet/lemmy) — Communities that want a Reddit-shaped federated home and value the upvote/downvote ranking model _(AGPL-3.0)_
- [**Discourse**](https://github.com/discourse/discourse) — Long-form communities, support forums, and mature subreddits that ran more like discussion boards than link-aggregators _(GPL-2.0)_
- [**Flarum**](https://github.com/flarum/framework) — Smaller communities that want a clean, light forum and aren't married to upvote ranking _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Reddit](https://code-rho-dun.vercel.app/reddit/).

### [Slack](https://code-rho-dun.vercel.app/slack/)

_Replaces:_ Team chat. Slack is the default for persistent team chat. The self-hostable replacements are mature; the gap is mostly third-party integrations (Slack's app ecosystem) and polish on mobile.

- [**Mattermost**](https://github.com/mattermost/mattermost) — Engineering teams that want Slack-shaped chat with code blocks and integrations _(AGPL-3.0 (Team Edition) / Source Available (Enterprise))_
- [**Rocket.Chat**](https://github.com/RocketChat/Rocket.Chat) — Communities and support orgs (livechat widget is built in) _(MIT)_
- [**Zulip**](https://github.com/zulip/zulip) — Async teams that hate Slack's flat-channel firehose _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Slack](https://code-rho-dun.vercel.app/slack/).

### [Twitter / X](https://code-rho-dun.vercel.app/twitter/)

_Replaces:_ Microblogging social network. Twitter (now X) is the dominant short-form social platform. The self-hostable replacements are all federated (ActivityPub or AT Protocol) — you run your instance, your followers can come from any compatible server. Migration is one-way: you bring your archive in, your X followers don't follow you on the new instance unless they also create an account there.

- [**Mastodon**](https://github.com/mastodon/mastodon) — Users who want the closest Twitter-shaped experience with the largest existing federated user base _(AGPL-3.0)_
- [**Misskey**](https://github.com/misskey-dev/misskey) — Users who want a richer, more app-like federated experience and don't mind being a smaller part of the Fediverse _(AGPL-3.0)_
- [**Pleroma**](https://github.com/pleroma/pleroma) — Single-user instances on a tiny VPS; Pleroma's resource footprint is the lightest of the three _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Twitter / X](https://code-rho-dun.vercel.app/twitter/).

### [Zendesk](https://code-rho-dun.vercel.app/zendesk/)

_Replaces:_ Customer support / helpdesk. Zendesk is the default helpdesk for B2B SaaS. The self-hostable replacements all cover ticketing + email-to-ticket; the gap is the AI-powered macros and the omnichannel polish.

- [**Chatwoot**](https://github.com/chatwoot/chatwoot) — Teams that want chat + email + social inbox in one tool _(MIT (Community Edition) / Enterprise license for some features)_
- [**FreeScout**](https://github.com/freescout-help-desk/freescout) — Small teams who want an Help-Scout-shaped shared inbox without a SaaS bill _(AGPL-3.0)_
- [**Zammad**](https://github.com/zammad/zammad) — Teams that need ITIL-ish workflows + multi-channel (email, telephony, chat) _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Zendesk](https://code-rho-dun.vercel.app/zendesk/).

### [Zoom](https://code-rho-dun.vercel.app/zoom/)

_Replaces:_ Video conferencing. Zoom is the default for scheduled video meetings. Self-hostable replacements (Jitsi, BBB) cover the core meeting + screenshare flow; what they don't match is Zoom's call quality at scale and its polished webinar mode.

- [**Jitsi Meet**](https://github.com/jitsi/jitsi-meet) — Teams that want spontaneous + scheduled meetings with no install (browser-based) _(Apache-2.0)_
- [**BigBlueButton**](https://github.com/bigbluebutton/bigbluebutton) — Education / training use cases (whiteboard, breakout rooms, polls are first-class) _(LGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Zoom](https://code-rho-dun.vercel.app/zoom/).

## Wiki, docs & notes

### [Airtable](https://code-rho-dun.vercel.app/airtable/)

_Replaces:_ Spreadsheet / lightweight database. Airtable is the default 'spreadsheet that thinks it's a database.' Self-hostable replacements cover the grid + relations + views model well; what they trade off is the polish of formulas and the depth of the Airtable Marketplace.

- [**NocoDB**](https://github.com/nocodb/nocodb) — Teams that already have Postgres/MySQL and want an Airtable-shaped UI on top _(AGPL-3.0)_
- [**Baserow**](https://github.com/bram2w/baserow) — Teams who want a clean, performant Airtable clone with a vibrant feature roadmap _(MIT (community) + commercial license for premium modules)_
- [**Teable**](https://github.com/teableio/teable) — Users who want raw Postgres backing their Airtable-style sheets so they can also query with SQL _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Airtable](https://code-rho-dun.vercel.app/airtable/).

### [Confluence](https://code-rho-dun.vercel.app/confluence/)

_Replaces:_ Team wiki / documentation. Confluence is the default team wiki at companies that already pay for Jira. The self-host gap is mostly Confluence's space + permission model and its Jira integration — the editor itself is replaceable.

- [**BookStack**](https://github.com/BookStackApp/BookStack) — Companies who want a stable, low-ops wiki for handbooks and runbooks _(MIT)_
- [**Outline**](https://github.com/outline/outline) — Teams replacing Confluence with a Notion-shaped writing surface _(BSL-1.1)_
- [**Wiki.js**](https://github.com/Requarks/wiki) — Engineering teams who want a wiki that syncs with Git _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Confluence](https://code-rho-dun.vercel.app/confluence/).

### [Evernote](https://code-rho-dun.vercel.app/evernote/)

_Replaces:_ Personal notes / web clipper / archive. Evernote is a personal note-taking app focused on the long tail — web clippings, scanned receipts, voice memos, screenshots — searchable across every device. The self-hostable replacements all cover the notes + sync + clipper triangle; they differ mostly in note model (block-style vs markdown-tree vs graph).

- [**Joplin**](https://github.com/laurent22/joplin) — Long-time Evernote users — Joplin's notebook tree + tags + web clipper is the closest one-for-one feature match _(AGPL-3.0)_
- [**Trilium Notes**](https://github.com/TriliumNext/Notes) — Power users who outgrew Evernote's flat notebook model and want a hierarchical knowledge base with scripting _(AGPL-3.0)_
- [**Logseq**](https://github.com/logseq/logseq) — Users who'd prefer a daily-journal + bidirectional-link model (Roam-style) over Evernote's notebook hierarchy _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Evernote](https://code-rho-dun.vercel.app/evernote/).

### [Feedly](https://code-rho-dun.vercel.app/feedly/)

_Replaces:_ RSS feed reader. Feedly is a hosted RSS reader — subscribe to feeds, read in a chronological or magazine-style view, sync across devices. The self-hostable replacements all do the fetch + read + sync triangle cleanly; they differ on weight (Miniflux is austere; Tiny Tiny RSS is full-featured) and on whether they ship a built-in PWA reader.

- [**Miniflux**](https://github.com/miniflux/v2) — Minimalists who want a fast, opinionated RSS backend and prefer a third-party iOS/Android reader over a built-in UI _(Apache-2.0)_
- [**FreshRSS**](https://github.com/FreshRSS/FreshRSS) — Users who want both a usable web reader and broad mobile-app compatibility — the most balanced choice _(AGPL-3.0)_
- [**Tiny Tiny RSS**](https://github.com/TinyTinyRSS/tt-rss) — Power users who lived inside Feedly's filters and saved searches and want equivalent automation _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Feedly](https://code-rho-dun.vercel.app/feedly/).

### [Figma](https://code-rho-dun.vercel.app/figma/)

_Replaces:_ Design / collaborative vector editor. Figma is the default collaborative design tool. The self-hostable replacement (Penpot) has reached production quality for vector design + prototyping; the gap is the plugin ecosystem and Figma's auto-layout polish.

- [**Penpot**](https://github.com/penpot/penpot) — Design teams that want full Figma-style multi-user editing on their own infra _(MPL-2.0)_
- [**Excalidraw**](https://github.com/excalidraw/excalidraw) — Whiteboarding and rough wireframes _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Figma](https://code-rho-dun.vercel.app/figma/).

### [GitBook](https://code-rho-dun.vercel.app/gitbook/)

_Replaces:_ Documentation hosting / knowledge base. GitBook is a hosted docs-as-a-product platform — block-based editor, git sync, AI search, branded domain. The self-hostable replacements split into two camps: WYSIWYG knowledge bases (BookStack, Outline) and Markdown static-site generators (Docusaurus, MkDocs) that target docs-as-code.

- [**BookStack**](https://github.com/BookStackApp/BookStack) — Internal knowledge bases — wikis, runbooks, onboarding docs — where editors prefer a WYSIWYG over Markdown files _(MIT)_
- [**Docusaurus**](https://github.com/facebook/docusaurus) — Engineering docs, OSS project sites, API references — anywhere docs-as-code is the workflow _(MIT)_
- [**Outline**](https://github.com/outline/outline) — Mixed editor / engineer teams that want collaborative real-time editing and a polished web UI close to GitBook's feel _(BSL-1.1)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — GitBook](https://code-rho-dun.vercel.app/gitbook/).

### [Grammarly](https://code-rho-dun.vercel.app/grammarly/)

_Replaces:_ Writing assistant / grammar + style checker. Grammarly checks grammar, style, tone, and (in paid tiers) plagiarism + AI rewriting, integrating into browsers, Word, and IDEs. The self-hostable replacements cover the grammar/style core well; the LLM-powered tone and rewrite features are where they're thinner.

- [**LanguageTool**](https://github.com/languagetool-org/languagetool) — Anyone whose Grammarly use is mostly grammar + style + multilingual checking — LanguageTool covers 30+ languages _(LGPL-2.1)_
- [**Harper**](https://github.com/Automattic/harper) — Devs who want grammar/style checking that runs fully on-device with low latency and zero data leaving the box _(Apache-2.0)_
- [**Vale**](https://github.com/errata-ai/vale) — Documentation teams and devs who want enforceable, repo-checked-in style guides — turn 'use active voice' into a CI check _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Grammarly](https://code-rho-dun.vercel.app/grammarly/).

### [Miro](https://code-rho-dun.vercel.app/miro/)

_Replaces:_ Online whiteboard / visual collaboration. Miro is the dominant online-whiteboard product — infinite canvas, sticky notes, shapes, real-time multi-cursor collaboration, templates for everything from retros to user-journey maps. The self-hostable replacements all do the canvas + shapes + multi-cursor triangle; what they don't bundle is Miro's enormous library of consultant-grade templates.

- [**Excalidraw**](https://github.com/excalidraw/excalidraw) — Engineering teams that want quick whiteboards inside conversations — architecture sketches, retro boards, ad-hoc diagrams _(MIT)_
- [**tldraw**](https://github.com/tldraw/tldraw) — Product teams that want a polished whiteboard inside their own app — embed the component, not host a separate site _(Apache-2.0)_
- [**drawio (diagrams.net)**](https://github.com/jgraph/drawio) — Diagrams (architecture, ER, flowcharts) where Miro is overkill and you want files in git _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Miro](https://code-rho-dun.vercel.app/miro/).

### [Notion](https://code-rho-dun.vercel.app/notion/)

_Replaces:_ Notes / wiki / docs. Notion is a hosted workspace for notes, wikis, and lightweight databases. The self-hostable replacements all cover the wiki + docs core; the database / formulas surface is the part that lags behind.

- [**Outline**](https://github.com/outline/outline) — Teams that mainly use Notion as a wiki / handbook / docs site _(BSL-1.1)_
- [**AppFlowy**](https://github.com/AppFlowy-IO/AppFlowy) — Users who specifically want the Notion block model (toggles, callouts, kanban) _(AGPL-3.0)_
- [**AFFiNE**](https://github.com/toeverything/AFFiNE) — Users who want pages + a whiteboard surface in one tool _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Notion](https://code-rho-dun.vercel.app/notion/).

### [Pocket](https://code-rho-dun.vercel.app/pocket/)

_Replaces:_ Read-it-later / web article archive. Pocket saves articles for later — browser button or share-sheet sends a URL to your queue, the service strips chrome and offers a reader view + offline. Mozilla announced Pocket's shutdown for July 2025; the self-hostable replacements all rebuild the queue + reader-view + offline triangle while keeping your archive on your own infrastructure.

- [**Wallabag**](https://github.com/wallabag/wallabag) — Pocket diehards who want a pixel-close replacement — same save flow, browser extension, mobile apps, reader view _(MIT)_
- [**Karakeep**](https://github.com/karakeep-app/karakeep) — Users who want an AI-tagged, full-page-archived knowledge base, not just a reading queue _(AGPL-3.0)_
- [**Linkding**](https://github.com/sissbruecker/linkding) — Bookmark hoarders who don't need Pocket's reader view — fast, tag-first, near-zero footprint _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Pocket](https://code-rho-dun.vercel.app/pocket/).

### [Raindrop.io](https://code-rho-dun.vercel.app/raindrop/)

_Replaces:_ Bookmark manager / collection-organized. Raindrop.io is a polished bookmark manager — collections, nested folders, tags, browser button, beautiful previews. The self-hostable replacements all do the bookmark + tag + folder triangle; Raindrop's killer features (rich previews + collaboration + permanent backup) are the parts that take some work to recover.

- [**Linkding**](https://github.com/sissbruecker/linkding) — Users who valued Raindrop's tag/search speed but didn't lean on the rich previews — Linkding is fast and tag-first _(MIT)_
- [**Karakeep**](https://github.com/karakeep-app/karakeep) — Raindrop power users who valued the rich previews and want them upgraded to full-page archival snapshots _(AGPL-3.0)_
- [**Buku**](https://github.com/jarun/buku) — Terminal-first users; minimal install; great for shell-centric workflows where bookmarks live next to dotfiles _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Raindrop.io](https://code-rho-dun.vercel.app/raindrop/).

## Project boards & kanban

### [Asana](https://code-rho-dun.vercel.app/asana/)

_Replaces:_ Project + task management. Asana is the default cross-functional project tracker for non-engineering teams. Self-hostable replacements cover tasks + projects + dependencies; what they don't fully replace is Asana's portfolio + workload reporting.

- [**Vikunja**](https://github.com/go-vikunja/vikunja) — Small teams who want an Asana-shaped tool with a clean SPA UI _(AGPL-3.0)_
- [**Plane**](https://github.com/makeplane/plane) — Teams that want a Linear/Asana hybrid feel on their own infra _(AGPL-3.0)_
- [**OpenProject**](https://github.com/opf/openproject) — Teams that want Gantt + projects + boards in one stack _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Asana](https://code-rho-dun.vercel.app/asana/).

### [Jira](https://code-rho-dun.vercel.app/jira/)

_Replaces:_ Issue tracking / agile boards. Jira owns enterprise issue tracking. Self-host alternatives cover the core kanban + sprint workflow well; what they trade off is the deep workflow customization and the sprawling Atlassian Marketplace.

- [**OpenProject**](https://github.com/opf/openproject) — Mixed eng + PM teams that want Gantt + boards in one tool _(GPL-3.0)_
- [**Plane**](https://github.com/makeplane/plane) — Modern engineering squads who want a Linear-shaped UI but on their own infra _(AGPL-3.0)_
- [**Redmine**](https://github.com/redmine/redmine) — Teams that want a battle-tested, low-maintenance tracker and don't care about modern UI _(GPL-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Jira](https://code-rho-dun.vercel.app/jira/).

### [Linear](https://code-rho-dun.vercel.app/linear/)

_Replaces:_ Issue tracker / project management. Linear is the modern issue tracker — fast, opinionated, keyboard-first. The self-hostable replacements catch the issue-tracking core; the gap is the speed/polish of the UI and Cycles/Projects workflow ergonomics.

- [**Plane**](https://github.com/makeplane/plane) — Teams that mainly use Linear for issues + cycles + projects _(AGPL-3.0)_
- [**Huly**](https://github.com/hcengineering/platform) — Teams who want issues + chat + docs + HR in one platform (Huly bundles them) _(EPL-2.0)_
- [**OpenProject**](https://github.com/opf/openproject) — Teams that want classic PM (Gantt, baselines, time tracking), not just issues _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Linear](https://code-rho-dun.vercel.app/linear/).

### [Monday.com](https://code-rho-dun.vercel.app/monday/)

_Replaces:_ Work management / project boards. Monday.com is the colorful 'work OS' direct competitor to Asana + ClickUp. Self-host alternatives cover task tracking + boards + automations; the polish gap is Monday's templates ecosystem.

- [**Vikunja**](https://github.com/go-vikunja/vikunja) — Small teams that want lists + kanban + due dates without paying per seat _(AGPL-3.0)_
- [**Plane**](https://github.com/makeplane/plane) — Engineering-adjacent teams that want a Linear/Asana hybrid _(AGPL-3.0)_
- [**Focalboard**](https://github.com/mattermost/focalboard) — Teams already on Mattermost who want boards inside their chat _(MIT (community) — Mattermost-maintained)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Monday.com](https://code-rho-dun.vercel.app/monday/).

### [Trello](https://code-rho-dun.vercel.app/trello/)

_Replaces:_ Kanban / project boards. Trello is the lowest-friction kanban board on the market. Self-hostable replacements replicate the cards + lists + boards core; what they don't replace is the breadth of Power-Ups in the Trello marketplace.

- [**Planka**](https://github.com/plankanban/planka) — Teams that want a clean, fast Trello clone with no enterprise bloat _(AGPL-3.0)_
- [**Wekan**](https://github.com/wekan/wekan) — Teams that miss old-school Trello with full self-host control _(MIT)_
- [**Kanboard**](https://github.com/kanboard/kanboard) — Solo / small teams who want simple kanban with no JS framework overhead _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Trello](https://code-rho-dun.vercel.app/trello/).

## Git hosting, CI & dev tooling

### [Bitbucket](https://code-rho-dun.vercel.app/bitbucket/)

_Replaces:_ Git hosting + Pipelines. Atlassian's Bitbucket Cloud is the Jira-adjacent git host. Self-hosted Server / Data Center are gone (EOL'd Feb 2024) — Atlassian now points users at Cloud. The credible self-host replacements are Gitea, Forgejo, or GitLab CE.

- [**Gitea**](https://github.com/go-gitea/gitea) — Small teams escaping Bitbucket Cloud after the Server EOL with a low-footprint replacement _(MIT)_
- [**Forgejo**](https://github.com/forgejo/forgejo) — Teams that prefer a community-led project over a company-led one _(MIT)_
- [**GitLab CE**](https://github.com/gitlabhq/gitlabhq) — Teams that want a Bitbucket-Cloud-replacement that includes registry + CI + everything _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Bitbucket](https://code-rho-dun.vercel.app/bitbucket/).

### [CircleCI](https://code-rho-dun.vercel.app/circleci/)

_Replaces:_ Hosted CI/CD. CircleCI is a hosted CI provider — push to git, run pipelines defined in `.circleci/config.yml`, billed per-minute on managed Linux/macOS/GPU runners. The self-hostable replacements all do pipeline-as-code + runner orchestration; CircleCI's pre-built executor images and free tier are the parts you give up.

- [**Drone CI**](https://github.com/harness/drone) — Container-native pipelines where every step is a Docker image — Drone is the most natural fit for that mental model _(Apache-2.0)_
- [**Woodpecker CI**](https://github.com/woodpecker-ci/woodpecker) — Teams that valued Drone but want a guaranteed-OSS path — Woodpecker has no commercial-tier overhang _(Apache-2.0)_
- [**Concourse**](https://github.com/concourse/concourse) — Platform / SRE teams that want declarative pipeline-as-data and reproducible builds with explicit resource versioning _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — CircleCI](https://code-rho-dun.vercel.app/circleci/).

### [Docker Hub](https://code-rho-dun.vercel.app/docker-hub/)

_Replaces:_ Container image registry. Docker Hub is the default container registry — push and pull images, manage tags and access, with a generous free tier and Pro/Team upgrades. The self-hostable replacements all do push + pull + auth + storage backend; what Docker Hub gives you for free (a public registry that everyone's already configured to talk to) is the part you trade away by self-hosting.

- [**Harbor**](https://github.com/goharbor/harbor) — Production registries — Harbor bundles vulnerability scanning (Trivy), image signing (Cosign/Notary), RBAC, project quotas _(Apache-2.0)_
- [**Distribution (CNCF)**](https://github.com/distribution/distribution) — Single-team or personal registries — minimal install, the de facto reference implementation _(Apache-2.0)_
- [**Sonatype Nexus Repository OSS**](https://github.com/sonatype/nexus-public) — Polyglot teams that already store Maven / npm / NuGet / PyPI artifacts in Nexus and want one tool for all formats _(EPL-1.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Docker Hub](https://code-rho-dun.vercel.app/docker-hub/).

### [GitHub Codespaces](https://code-rho-dun.vercel.app/github-codespaces/)

_Replaces:_ Cloud development environment. GitHub Codespaces is a VS Code IDE running in a cloud container, defined by a `devcontainer.json` in your repo, billed per compute-hour. The self-hostable replacements all do per-developer cloud workspaces backed by container or VM templates; the difference is whether the editor is browser VS Code, Coder's framework, or your own.

- [**Coder**](https://github.com/coder/coder) — Teams that want Codespaces-shaped per-developer environments backed by their own infrastructure (k8s cluster, VPS pool, cloud) _(AGPL-3.0)_
- [**code-server**](https://github.com/coder/code-server) — Solo developers who want VS Code in a browser on a remote server — minimal install, no orchestration _(MIT)_
- [**DevPod**](https://github.com/loft-sh/devpod) — Developers who want client-driven ephemeral workspaces on whichever cloud / local backend they happen to have access to _(MPL-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — GitHub Codespaces](https://code-rho-dun.vercel.app/github-codespaces/).

### [GitHub Issues](https://code-rho-dun.vercel.app/github-issues/)

_Replaces:_ Issue tracking (for code repos). GitHub Issues is the default issue tracker for OSS projects. Self-hostable replacements come bundled with full git hosting — you trade the GitHub network effects for control.

- [**Gitea**](https://github.com/go-gitea/gitea) — Teams that want a GitHub-shaped experience including code hosting + CI (Gitea Actions) _(MIT)_
- [**Forgejo**](https://github.com/forgejo/forgejo) — Teams that prefer a community-led governance model over Gitea's company-led one _(MIT (with copyleft for some modules))_
- [**GitLab CE**](https://github.com/gitlabhq/gitlabhq) — Larger teams that want issues + CI + container registry + everything in one stack _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — GitHub Issues](https://code-rho-dun.vercel.app/github-issues/).

### [GitLab](https://code-rho-dun.vercel.app/gitlab/)

_Replaces:_ DevOps platform / git hosting + CI. GitLab.com bundles repo hosting, issues, MRs, CI runners, and a container registry. The whole stack is genuinely self-hostable — GitLab themselves publish the same code as the Community Edition. Lighter Gitea / Forgejo replace the wedge if you don't need everything.

- [**GitLab Self-Managed (CE)**](https://github.com/gitlabhq/gitlabhq) — Teams that want the full GitLab feature set (CI runners, registry, security scanners) without per-seat pricing _(MIT)_
- [**Gitea**](https://github.com/go-gitea/gitea) — Small teams that want repo hosting + issues + lightweight CI without the GitLab footprint _(MIT)_
- [**Forgejo**](https://github.com/forgejo/forgejo) — Teams that want Gitea's footprint with a community-led governance model _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — GitLab](https://code-rho-dun.vercel.app/gitlab/).

### [Insomnia](https://code-rho-dun.vercel.app/insomnia/)

_Replaces:_ API client / HTTP request testing. Insomnia is a desktop API client (REST, GraphQL, gRPC, WebSocket) that moved to a cloud-required login model in 2023, prompting a wave of self-hostable forks and replacements. The replacements all rebuild request collections + environments + history without forcing a Kong-cloud account on every team member.

- [**Bruno**](https://github.com/usebruno/bruno) — Teams that want git-based collection sync (PR reviews on API changes) instead of a SaaS workspace _(MIT)_
- [**Hoppscotch**](https://github.com/hoppscotch/hoppscotch) — Teams that want a browser-based Postman-shaped UI with self-hosted team sync _(MIT)_
- [**HTTPie Desktop**](https://github.com/httpie/desktop) — Developers who already love HTTPie's CLI and want a matching GUI for exploratory work _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Insomnia](https://code-rho-dun.vercel.app/insomnia/).

### [LaunchDarkly](https://code-rho-dun.vercel.app/launchdarkly/)

_Replaces:_ Feature flags / progressive delivery. LaunchDarkly is the dominant feature-flag-as-a-service — define flags, target by user/segment, control percentage rollouts, A/B test, all behind their global edge. The self-hostable replacements all do flags + targeting + percentage rollouts; what they don't fully replicate is LaunchDarkly's edge-evaluation latency (sub-50ms globally) without you running edge nodes yourself.

- [**Unleash**](https://github.com/Unleash/unleash) — Engineering teams that want a battle-tested feature-flag platform with a clean self-host story _(Apache-2.0)_
- [**Flagsmith**](https://github.com/Flagsmith/flagsmith) — Teams that want flags + remote config + A/B testing in one tool with a polished Django-based admin UI _(BSD-3-Clause)_
- [**GrowthBook**](https://github.com/growthbook/growthbook) — Teams that already have an analytics warehouse and want feature-flag + experimentation in one tool _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — LaunchDarkly](https://code-rho-dun.vercel.app/launchdarkly/).

### [Postman](https://code-rho-dun.vercel.app/postman/)

_Replaces:_ API client / API workspace. Postman went from a scrappy REST client to a heavy SaaS workspace. The self-hostable / local-first alternatives nail the API client part; collaboration features are where they're thinner.

- [**Bruno**](https://github.com/usebruno/bruno) — Teams that want their API collections version-controlled in Git instead of a SaaS workspace _(MIT)_
- [**Insomnia**](https://github.com/Kong/insomnia) — Devs migrating off Postman who still want a polished desktop GUI _(Apache-2.0 (open core; some sync features are SaaS-only))_
- [**Hoppscotch**](https://github.com/hoppscotch/hoppscotch) — Teams that want a hosted, browser-based API workspace they fully control _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Postman](https://code-rho-dun.vercel.app/postman/).

## Observability & analytics

### [Amplitude](https://code-rho-dun.vercel.app/amplitude/)

_Replaces:_ Product analytics / event tracking / funnels. Amplitude tracks user events to power funnel, retention, and cohort analysis on product usage. The self-hostable replacements all do event ingest + analysis well; PostHog is the closest one-for-one fit because it bundles the same primitives (events, persons, cohorts, funnels) plus session replay.

- [**PostHog**](https://github.com/PostHog/posthog) — Teams whose Amplitude use is funnel + retention + feature flags — PostHog matches that surface and adds session replay and surveys _(MIT)_
- [**RudderStack**](https://github.com/rudderlabs/rudder-server) — Teams that want a CDP shape — events fan out to many tools — and are happy doing analysis in a separate BI layer _(AGPL-3.0)_
- [**Plausible Analytics**](https://github.com/plausible/analytics) — Lightweight product/web analytics with great UX and a privacy-first stance; a step down in depth from Amplitude/PostHog _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Amplitude](https://code-rho-dun.vercel.app/amplitude/).

### [Datadog](https://code-rho-dun.vercel.app/datadog/)

_Replaces:_ Observability (metrics + logs + traces + APM). Datadog bundles metrics, logs, traces, RUM, security, and on-call into one billable surface. Self-hosting means picking a stack — usually Grafana-LGTM or SigNoz — and accepting that you're now also the SRE for your monitoring.

- [**SigNoz**](https://github.com/SigNoz/signoz) — Teams already on (or willing to move to) OpenTelemetry that want unified traces + metrics + logs in one UI _(MIT)_
- [**Grafana stack (Mimir + Loki + Tempo)**](https://github.com/grafana/grafana) — Teams that want best-in-class composable observability and have an SRE who enjoys it _(AGPL-3.0)_
- [**Uptrace**](https://github.com/uptrace/uptrace) — Smaller teams that want SigNoz's shape with a lighter ops surface _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Datadog](https://code-rho-dun.vercel.app/datadog/).

### [Fathom Analytics](https://code-rho-dun.vercel.app/fathom-analytics/)

_Replaces:_ Privacy-first web analytics. Fathom Analytics is a paid Google-Analytics replacement that doesn't use cookies, doesn't fingerprint, and reports a small set of useful metrics (pageviews, referrers, devices, top pages). The self-hostable replacements all hit the same target — privacy-first, single-page dashboard, light tag — and differ mostly on data backend and event-tracking depth.

- [**Plausible Analytics**](https://github.com/plausible/analytics) — Teams that want the closest Fathom-shaped UX and dashboard without leaving open source _(AGPL-3.0)_
- [**Umami**](https://github.com/umami-software/umami) — Most teams — Umami is the easiest to install and the cheapest to run _(MIT)_
- [**GoatCounter**](https://github.com/arp242/goatcounter) — Personal sites and small projects that want analytics with the least operational footprint _(EUPL-1.2)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Fathom Analytics](https://code-rho-dun.vercel.app/fathom-analytics/).

### [FullStory](https://code-rho-dun.vercel.app/fullstory/)

_Replaces:_ Session replay + product analytics. FullStory records user sessions in your web app — pixel-perfect replay, click heatmaps, frustration signals (rage clicks, dead clicks), funnel analytics. The self-hostable replacements all do the session-record + replay + heatmap triangle; FullStory's frustration-signal taxonomy and AI-assisted summaries are the parts that take work to recover.

- [**OpenReplay**](https://github.com/openreplay/openreplay) — Product teams that want pixel-perfect session replay + user analytics under their own infrastructure for privacy or cost reasons _(Elastic-2.0)_
- [**PostHog**](https://github.com/PostHog/posthog) — Teams that want one tool covering session replay + product analytics + feature flags rather than three separate vendors _(MIT)_
- [**RRWeb (DIY)**](https://github.com/rrweb-io/rrweb) — Engineering teams that want session replay as a primitive they own end-to-end and don't need a fancy product UI _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — FullStory](https://code-rho-dun.vercel.app/fullstory/).

### [Google Analytics](https://code-rho-dun.vercel.app/google-analytics/)

_Replaces:_ Web analytics. GA4 is free for most sites, but the self-host alternatives win on simplicity, GDPR posture, and not feeding Google. The privacy-focused options are the closest fit; Matomo is the most-features-comparable.

- [**Plausible**](https://github.com/plausible/analytics) — Marketing sites and SaaS landing pages that want pageviews + sources + UTM tracking with no cookie banner _(AGPL-3.0)_
- [**Umami**](https://github.com/umami-software/umami) — Devs who want a single-binary-feel analytics stack and a clean dashboard _(MIT)_
- [**Matomo**](https://github.com/matomo-org/matomo) — Teams that need the closest-to-GA feature parity (heatmaps, funnels, ecommerce attribution) _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Google Analytics](https://code-rho-dun.vercel.app/google-analytics/).

### [Honeycomb](https://code-rho-dun.vercel.app/honeycomb/)

_Replaces:_ Distributed tracing / observability. Honeycomb is the developer-loved tracing platform — high-cardinality event analysis, BubbleUp anomaly exploration, SLO management, all built around wide events. The self-hostable replacements all do trace ingest + query + alert; what they don't replicate is Honeycomb's signature query UX (BubbleUp, heatmaps over arbitrary fields).

- [**SigNoz**](https://github.com/SigNoz/signoz) — Teams already using OpenTelemetry that want a single product covering traces + metrics + logs _(MIT)_
- [**Jaeger**](https://github.com/jaegertracing/jaeger) — Pure trace exploration — span search, dependency graphs, latency histograms — without the metric/log surface _(Apache-2.0)_
- [**Grafana Tempo**](https://github.com/grafana/tempo) — Teams already invested in Grafana that want traces in the same pane as metrics and logs _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Honeycomb](https://code-rho-dun.vercel.app/honeycomb/).

### [Mixpanel](https://code-rho-dun.vercel.app/mixpanel/)

_Replaces:_ Product analytics. Mixpanel pioneered event-based product analytics. Self-host alternatives have caught up on funnels, cohorts, and retention; the gap is mostly the polish of formulas and the breadth of integrations.

- [**PostHog**](https://github.com/PostHog/posthog) — Product teams who want analytics, session replay, and flags in one tool _(MIT (core) / Functional Source (cloud-only modules))_
- [**Plausible**](https://github.com/plausible/analytics) — Marketing sites and lightweight product analytics _(AGPL-3.0)_
- [**Countly**](https://github.com/Countly/countly-server) — Mobile-first product teams (their SDKs are strong on iOS/Android) _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Mixpanel](https://code-rho-dun.vercel.app/mixpanel/).

### [New Relic](https://code-rho-dun.vercel.app/new-relic/)

_Replaces:_ APM / observability platform. New Relic is a hosted observability suite — APM traces, infrastructure metrics, logs, browser RUM, synthetics — billed per ingested GB. The self-hostable replacements all align around OpenTelemetry: ship OTLP from your apps to one of these backends, get traces + metrics + logs in one UI without per-GB pricing.

- [**SigNoz**](https://github.com/SigNoz/signoz) — Teams running OpenTelemetry-instrumented apps that want a single product (not Grafana + Tempo + Loki + Mimir glued together) _(MIT)_
- [**OpenObserve**](https://github.com/openobserve/openobserve) — Log-heavy stacks moving off Datadog/New Relic that want predictable S3-backed storage costs _(AGPL-3.0)_
- [**Grafana stack (Tempo + Loki + Mimir + Grafana)**](https://github.com/grafana/grafana) — Teams that already have Grafana expertise and want best-of-breed components rather than a single product _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — New Relic](https://code-rho-dun.vercel.app/new-relic/).

### [PagerDuty](https://code-rho-dun.vercel.app/pagerduty/)

_Replaces:_ On-call rotation / incident response / paging. PagerDuty handles on-call rotations, escalation policies, and the actual phone-call/SMS paging for incidents. Self-hosting the rotation logic and a web dashboard is straightforward; the part you usually still pay for is the SMS/voice gateway (Twilio works as the upstream).

- [**Keep**](https://github.com/keephq/keep) — Teams that want alert dedup, correlation, and workflow automation alongside on-call paging — i.e _(MIT)_
- [**Grafana OnCall**](https://github.com/grafana/oncall) — Teams already running Grafana / Prometheus that want on-call to live next to dashboards _(AGPL-3.0)_
- [**Oncall (LinkedIn)**](https://github.com/linkedin/oncall) — Larger orgs that already use Iris for paging and want a calendar-shaped rotation tool with strong audit logs _(BSD-2-Clause)_
- [**Cabot**](https://github.com/cabotapp/cabot) — Small teams that want a simple on-call + uptime monitoring combo in one app, without the Grafana ecosystem dependency _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — PagerDuty](https://code-rho-dun.vercel.app/pagerduty/).

### [Sentry](https://code-rho-dun.vercel.app/sentry/)

_Replaces:_ Error tracking / APM. Sentry is the default error-tracking SaaS. The self-hostable Sentry distribution still exists; GlitchTip is a lighter, fully OSS API-compatible drop-in if Sentry's heavy stack is too much.

- [**GlitchTip**](https://github.com/glitchtip/glitchtip) — Teams that want Sentry's developer ergonomics on a $5 VPS _(MIT)_
- [**Sentry self-hosted**](https://github.com/getsentry/self-hosted) — Teams who specifically need Sentry's full APM + replay surface and have the hardware budget _(FSL (Functional Source) — was BSL — was Apache before)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Sentry](https://code-rho-dun.vercel.app/sentry/).

### [Splunk](https://code-rho-dun.vercel.app/splunk/)

_Replaces:_ Log management + SIEM. Splunk is the enterprise log-and-events platform — ingests gigabytes per day, indexes everything, runs SPL queries, drives alerts and dashboards. The self-hostable replacements all do log ingest + index + query + alert; the depth of Splunk's SIEM analytics and the breadth of its app marketplace are the parts that don't carry over for free.

- [**Graylog**](https://github.com/Graylog2/graylog2-server) — Centralized log management for a single team or org with strong SIEM needs (built-in alerting, RBAC, audit trail) _(SSPL-1.0)_
- [**Grafana Loki**](https://github.com/grafana/loki) — Teams already running Prometheus/Grafana that want logs in the same UI without bringing up an ELK-class index _(AGPL-3.0)_
- [**OpenObserve**](https://github.com/openobserve/openobserve) — Cost-conscious teams ingesting >100GB/day who can't justify Splunk's per-GB price _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Splunk](https://code-rho-dun.vercel.app/splunk/).

### [Statuspage (Atlassian)](https://code-rho-dun.vercel.app/statuspage/)

_Replaces:_ Public status page / incident communication. Statuspage is Atlassian's customer-facing status-page SaaS — components, scheduled maintenance, incident updates, subscriber notifications. The self-hostable replacements all do the components + incidents + history triangle; subscriber notifications (email/SMS) and uptime-checking are sometimes bundled in, sometimes bring-your-own.

- [**Cachet**](https://github.com/cachethq/cachet) — Teams that want the closest spiritual Statuspage clone — same component grouping, same incident lifecycle _(MIT)_
- [**Gatus**](https://github.com/TwiN/gatus) — Engineering teams that want declarative-as-config status (YAML in git) and bundled uptime checking _(Apache-2.0)_
- [**Uptime Kuma**](https://github.com/louislam/uptime-kuma) — Small teams that want monitoring + status-page in one tool with the easiest install _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Statuspage (Atlassian)](https://code-rho-dun.vercel.app/statuspage/).

### [UptimeRobot](https://code-rho-dun.vercel.app/uptime-robot/)

_Replaces:_ External uptime / availability monitoring. UptimeRobot pings your URLs from multiple geographic regions and alerts you when they go down — HTTP, port, keyword, ping checks. The self-hostable replacements all do periodic probes + alert routing; what they don't replicate is UptimeRobot's geographically-distributed probe network (you only check from where your VPS sits).

- [**Uptime Kuma**](https://github.com/louislam/uptime-kuma) — Most use cases — easiest install, broadest notification options, bundled status pages _(MIT)_
- [**Healthchecks.io (self-hosted)**](https://github.com/healthchecks/healthchecks) — Cron jobs, scheduled tasks, batch pipelines — monitoring that something fired, not that a URL responded _(BSD-3-Clause)_
- [**Statping-ng**](https://github.com/statping-ng/statping-ng) — Teams that want monitor + public status page bundled, with a slightly more polished public-facing default than Uptime Kuma _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — UptimeRobot](https://code-rho-dun.vercel.app/uptime-robot/).

## Storage, queues & search

### [Algolia](https://code-rho-dun.vercel.app/algolia/)

_Replaces:_ Search-as-a-service. Algolia is the default hosted search backend for ecommerce and docs sites. The self-host alternatives all hit ms-range query latency once tuned; the gap is in the polish of the dashboard and the InstantSearch widget ecosystem.

- [**Meilisearch**](https://github.com/meilisearch/meilisearch) — Docs sites and small ecommerce catalogs that want Algolia-shaped DX with full control _(MIT)_
- [**Typesense**](https://github.com/typesense/typesense) — Teams that want Algolia parity including faceted search and federated queries with an InstantSearch-compatible adapter _(GPL-3.0)_
- [**OpenSearch**](https://github.com/opensearch-project/OpenSearch) — Teams that need search + log-analytics on the same engine, or who already run Elastic-shaped infra _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Algolia](https://code-rho-dun.vercel.app/algolia/).

### [Amazon SQS](https://code-rho-dun.vercel.app/amazon-sqs/)

_Replaces:_ Message queue / async messaging. Amazon SQS is AWS's hosted message queue — durable FIFO or standard queues, dead-letter handling, visibility timeouts, billed per million requests. The self-hostable replacements all do durable messaging + at-least-once delivery + DLQ; the operational story (no servers to manage) is the trade you give up.

- [**RabbitMQ**](https://github.com/rabbitmq/rabbitmq-server) — Teams who want a battle-tested AMQP broker with rich routing (topic/fanout/headers exchanges) beyond what SQS offers _(MPL-2.0)_
- [**NATS JetStream**](https://github.com/nats-io/nats-server) — Microservice meshes that want pub/sub + queue + key-value + object store from one binary, with sub-millisecond latency _(Apache-2.0)_
- [**Redpanda**](https://github.com/redpanda-data/redpanda) — Streaming-shaped workloads where you want Kafka semantics (replay, retention) without operating ZooKeeper or a JVM cluster _(BSL-1.1)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Amazon SQS](https://code-rho-dun.vercel.app/amazon-sqs/).

### [AWS S3](https://code-rho-dun.vercel.app/aws-s3/)

_Replaces:_ Object storage / blob store. S3 is the de-facto API for storing blobs at any scale. The self-hostable replacements are S3-compatible at the wire level, so most SDKs swap with a single endpoint change — the work shifts to operating the storage cluster yourself.

- [**MinIO**](https://github.com/minio/minio) — Teams that want a drop-in S3 API on their own hardware, with a polished web console _(AGPL-3.0)_
- [**SeaweedFS**](https://github.com/seaweedfs/seaweedfs) — Workloads with billions of small files (thumbnails, IoT events) where MinIO's per-object overhead bites _(Apache-2.0)_
- [**Garage**](https://github.com/deuxfleurs-org/garage) — Geo-replicated storage on cheap, heterogeneous hardware (Garage was written by an internet co-op for exactly this) _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — AWS S3](https://code-rho-dun.vercel.app/aws-s3/).

### [Elastic Cloud](https://code-rho-dun.vercel.app/elasticsearch-cloud/)

_Replaces:_ Managed search engine. Elastic Cloud is the Elastic-managed hosting of Elasticsearch — full-text search, vector search, log analytics. Elastic's 2021 license change (SSPL/Elastic License v2) prompted the OpenSearch fork; the self-hostable replacements all do indexing + querying + relevance tuning, with vector search varying in maturity.

- [**OpenSearch**](https://github.com/opensearch-project/OpenSearch) — Most Elasticsearch workloads — OpenSearch is the closest one-for-one drop-in with the broadest ecosystem support _(Apache-2.0)_
- [**Meilisearch**](https://github.com/meilisearch/meilisearch) — Site-search, in-app search, e-commerce search — the 'search box on a website' use case where Elasticsearch is overkill _(MIT)_
- [**Typesense**](https://github.com/typesense/typesense) — Teams that want the typo-tolerance of Algolia with an HTTP API that feels familiar to Elasticsearch users _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Elastic Cloud](https://code-rho-dun.vercel.app/elasticsearch-cloud/).

### [MongoDB Atlas](https://code-rho-dun.vercel.app/mongodb-atlas/)

_Replaces:_ Document database (managed). Atlas is MongoDB's hosted offering. The self-host story is unusual because MongoDB themselves publish the same engine under SSPL — you can run it freely; you just can't resell it as a managed service. FerretDB and PocketBase are the truly OSS-licensed alternatives.

- [**MongoDB Community Server**](https://github.com/mongodb/mongo) — Apps that already use Mongo's query language and aren't redistributing the database _(SSPL-1.0)_
- [**FerretDB**](https://github.com/FerretDB/FerretDB) — Teams that want a true OSS license + Postgres durability without leaving the Mongo client SDKs _(Apache-2.0)_
- [**PocketBase**](https://github.com/pocketbase/pocketbase) — Greenfield apps where you'd take SQLite + auth + file storage in one binary over Mongo's flexible-schema model _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — MongoDB Atlas](https://code-rho-dun.vercel.app/mongodb-atlas/).

### [Tableau](https://code-rho-dun.vercel.app/tableau/)

_Replaces:_ Business intelligence / dashboards / data exploration. Tableau is the long-standing leader in BI dashboards, with a strong drag-and-drop authoring flow and broad data-source coverage. The self-hostable replacements all cover the SQL-against-warehouse path well; the gap is mostly polish, governance, and the (frankly extreme) Tableau Desktop authoring fluency.

- [**Metabase**](https://github.com/metabase/metabase) — Teams that want most analysts to self-serve via a friendly UI; non-technical users get a gentler ramp than Tableau Desktop _(AGPL-3.0)_
- [**Apache Superset**](https://github.com/apache/superset) — Engineering-heavy teams that want SQL-first authoring, Jinja-templated queries, and embedding into other apps via dashboards-as-iframe _(Apache-2.0)_
- [**Redash**](https://github.com/getredash/redash) — Teams whose Tableau use is essentially canned SQL → chart, where Tableau Desktop's authoring fluency was overkill _(BSD-2-Clause)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Tableau](https://code-rho-dun.vercel.app/tableau/).

## PaaS & app hosting

### [Firebase](https://code-rho-dun.vercel.app/firebase/)

_Replaces:_ Backend-as-a-service (auth + DB + storage + realtime). Firebase bundles auth, a realtime database, object storage, and serverless functions behind a client SDK. The self-host replacements vary by which slice of Firebase you actually use — Firestore-style document DB vs Postgres vs single-binary BaaS.

- [**Supabase**](https://github.com/supabase/supabase) — Apps that can live with Postgres-shaped data — most Firestore use is shallow document storage that maps fine to a JSONB column or a relat... _(Apache-2.0)_
- [**Appwrite**](https://github.com/appwrite/appwrite) — Apps that want the Firebase shape (multi-DB, auth, storage, functions, realtime) preserved as closely as possible _(BSD-3-Clause)_
- [**Pocketbase**](https://github.com/pocketbase/pocketbase) — Solo / small team apps where a single-binary, no-ops backend matters more than horizontal scale _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Firebase](https://code-rho-dun.vercel.app/firebase/).

### [Heroku](https://code-rho-dun.vercel.app/heroku/)

_Replaces:_ App platform / git-push deploy. Heroku invented the 'git push, app appears' developer experience. Self-host replacements have caught up — Coolify and Dokku in particular feel like Heroku on a VPS.

- [**Dokku**](https://github.com/dokku/dokku) — Devs who specifically want the Heroku CLI muscle memory _(MIT)_
- [**Coolify**](https://github.com/coollabsio/coolify) — Teams that want a UI + multi-server + databases in one tool _(Apache-2.0)_
- [**CapRover**](https://github.com/caprover/caprover) — Teams that want a Heroku-like UI with a built-in app store of one-click services _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Heroku](https://code-rho-dun.vercel.app/heroku/).

### [Vercel](https://code-rho-dun.vercel.app/vercel/)

_Replaces:_ Frontend hosting / serverless deploy. Vercel is the default deploy target for Next.js + Astro + SvelteKit. The self-host replacements run your Next.js app + serverless-style routes on your own infra, but you give up the global edge network and the auto-preview-per-PR magic.

- [**Coolify**](https://github.com/coollabsio/coolify) — Solo devs and small teams who want a Vercel-feeling PaaS on a VPS _(Apache-2.0)_
- [**Dokploy**](https://github.com/Dokploy/dokploy) — Teams that want a Coolify alternative with a slightly different UX _(Apache-2.0)_
- [**OpenNext**](https://github.com/opennextjs/opennext) — Next.js apps that want to deploy to AWS or Cloudflare Workers without giving up Next features _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Vercel](https://code-rho-dun.vercel.app/vercel/).

### [Zapier](https://code-rho-dun.vercel.app/zapier/)

_Replaces:_ Workflow automation / iPaaS. Zapier's wedge is the integration catalog (8000+ apps). Self-hosted automation tools have caught up on the engine; the gap is purely the breadth of pre-built integrations.

- [**n8n**](https://github.com/n8n-io/n8n) — Devs and ops who want code-extensible workflows (every node can call a Function step) and aren't blocked by the SUL _(Sustainable Use License)_
- [**Activepieces**](https://github.com/activepieces/activepieces) — Teams that want a true MIT license without the commercial-reselling restriction n8n carries _(MIT)_
- [**Huginn**](https://github.com/huginn/huginn) — Single-user / personal automation, especially monitoring and scraping workflows _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Zapier](https://code-rho-dun.vercel.app/zapier/).

## Auth, SSO & secrets

### [1Password](https://code-rho-dun.vercel.app/1password/)

_Replaces:_ Password manager / secrets vault. 1Password is the polished default for individual + team password management. Bitwarden's self-host edition is the credible direct replacement; Vaultwarden is the minimal Rust-based reimplementation that keeps the official Bitwarden clients.

- [**Vaultwarden**](https://github.com/dani-garcia/vaultwarden) — Solo / small-team users who want the official Bitwarden clients without paying for Bitwarden Cloud _(AGPL-3.0)_
- [**Bitwarden Server (CE)**](https://github.com/bitwarden/server) — Companies that want the official, vendor-supported Bitwarden code path _(AGPL-3.0)_
- [**Passbolt**](https://github.com/passbolt/passbolt_api) — Engineering teams who treat passwords as shared infrastructure secrets _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — 1Password](https://code-rho-dun.vercel.app/1password/).

### [Auth0](https://code-rho-dun.vercel.app/auth0/)

_Replaces:_ Identity / SSO / authentication-as-a-service. Auth0 (now part of Okta) is the default hosted identity layer for B2B and B2C apps. The self-host replacements are mature and free at any scale; the trade-off is operating an OIDC server yourself.

- [**Keycloak**](https://github.com/keycloak/keycloak) — B2B apps that want SAML + OIDC + LDAP federation in one server, and don't mind Java footprint _(Apache-2.0)_
- [**Authentik**](https://github.com/goauthentik/authentik) — Modern apps that want OIDC + SAML with a clean web UI and a less heavyweight runtime than Keycloak _(MIT)_
- [**Zitadel**](https://github.com/zitadel/zitadel) — Multi-tenant SaaS that wants per-tenant orgs as a first-class concept _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Auth0](https://code-rho-dun.vercel.app/auth0/).

### [Bitwarden](https://code-rho-dun.vercel.app/bitwarden/)

_Replaces:_ Password manager / secrets vault. Bitwarden Cloud is the most-recommended hosted password manager. The self-host story is unusual — Bitwarden themselves publish their full server as AGPL, so you can run the official stack, or use Vaultwarden's lightweight Rust reimplementation that speaks the same client protocol.

- [**Vaultwarden**](https://github.com/dani-garcia/vaultwarden) — Teams that want the official Bitwarden clients with a tiny self-host footprint _(AGPL-3.0)_
- [**Bitwarden Server**](https://github.com/bitwarden/server) — Companies that want vendor-supported self-host with SSO and enterprise policies _(AGPL-3.0)_
- [**Passbolt**](https://github.com/passbolt/passbolt_api) — Engineering teams that treat passwords as shared infrastructure secrets with per-resource permissions _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Bitwarden](https://code-rho-dun.vercel.app/bitwarden/).

## CMS & site builders

### [Contentful](https://code-rho-dun.vercel.app/contentful/)

_Replaces:_ Headless CMS. Contentful is the dominant headless-CMS SaaS — define content models, edit entries in a polished web UI, fetch via REST/GraphQL, with localization and rich-text. The self-hostable replacements all do the schema + entries + API triangle; localization depth and editorial UX are the main differentiators.

- [**Strapi**](https://github.com/strapi/strapi) — Most teams — Strapi has the largest ecosystem, plugin marketplace, and deepest localization support among OSS headless CMSs _(MIT)_
- [**Directus**](https://github.com/directus/directus) — Teams that want SQL-first content (BI tools can query the same Postgres) and need the CMS UI to match the existing schema _(BSL-1.1)_
- [**Payload CMS**](https://github.com/payloadcms/payload) — Teams that want config-as-code (collections in TypeScript live in git) and full Next.js native integration — Payload runs as a Next.js pl... _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Contentful](https://code-rho-dun.vercel.app/contentful/).

### [Squarespace](https://code-rho-dun.vercel.app/squarespace/)

_Replaces:_ Website builder + hosting. Squarespace is an all-in-one website builder — drag-and-drop editor, hosted on Squarespace's CDN, with templates, blogging, e-commerce add-ons. The self-hostable replacements split between WordPress (the dominant CMS that anyone can host on a $5 VPS), Ghost (the blog-first competitor), and static-site generators (Hugo) for tech-forward owners.

- [**WordPress**](https://github.com/WordPress/WordPress) — Most Squarespace use cases — WordPress is the universal SMB website tool with the largest theme/plugin ecosystem _(GPL-2.0)_
- [**Ghost**](https://github.com/TryGhost/Ghost) — Bloggers and creators who outgrew Squarespace's blog and want native paid memberships and email newsletters _(MIT)_
- [**Hugo + Decap CMS**](https://github.com/gohugoio/hugo) — Tech-forward owners who want a free static site, version-controlled content, and zero hosting bills at small scale _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Squarespace](https://code-rho-dun.vercel.app/squarespace/).

### [Webflow](https://code-rho-dun.vercel.app/webflow/)

_Replaces:_ Visual website builder + CMS. Webflow is the leading visual no-code site builder. Self-hostable replacements cover the visual editor + CMS model; what they don't fully replace is Webflow's design polish and hosting bundle.

- [**Webstudio**](https://github.com/webstudio-is/webstudio) — Designers who liked Webflow's interface and want full ownership of the output _(AGPL-3.0)_
- [**Plasmic**](https://github.com/plasmicapp/plasmic) — Engineering teams that want designers to ship to a React/Next codebase visually _(MIT)_
- [**GrapesJS + a CMS**](https://github.com/GrapesJS/grapesjs) — Teams that want full control of the editor + storage stack _(BSD-3-Clause)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Webflow](https://code-rho-dun.vercel.app/webflow/).

## Email & newsletters

### Knock / Courier / MagicBell / Novu

_Replaces:_ Knock / Courier / MagicBell / Novu. Open-source, self-hostable in-app notification inbox infrastructure (Rust + Postgres + Redis) with a drop-in `<Inbox />` React component.

- [**Chimely**](https://github.com/dodopayments/chimely) — Open-source, self-hostable in-app notification inbox infrastructure (Rust + Postgres + Redis) with a drop-in `<Inbox />` React component. Self-hosted alternative to Knock, Courier, MagicBell, and Novu _(AGPL-3.0)_

### [ConvertKit (Kit)](https://code-rho-dun.vercel.app/convertkit/)

_Replaces:_ Creator email marketing. ConvertKit (rebranded Kit in 2024) is creator-focused email marketing — opt-in forms, sequences, tags, broadcast emails, paid newsletter add-on. The self-hostable replacements all do the broadcast + sequence + form triangle; the paid-newsletter monetization side (Stripe + member gating) needs separate glue.

- [**Listmonk**](https://github.com/knadh/listmonk) — Creators with large lists who want low-per-email cost — Listmonk + SES is roughly 10x cheaper than ConvertKit at 50k+ subscribers _(AGPL-3.0)_
- [**Mautic**](https://github.com/mautic/mautic) — Creators or small SaaS teams who want full marketing automation (forms → segments → automated sequences → scoring) without HubSpot prices _(GPL-3.0)_
- [**Keila**](https://github.com/pentacent/keila) — Independent creators who want a clean, single-tenant newsletter tool without Mautic's complexity _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — ConvertKit (Kit)](https://code-rho-dun.vercel.app/convertkit/).

### [Mailchimp](https://code-rho-dun.vercel.app/mailchimp/)

_Replaces:_ Email marketing / newsletters. Mailchimp sends bulk + transactional email and gets you list segmentation, templates, and deliverability tooling. Self-hosting is technically easy; getting mail into inboxes (warmup, IP reputation, DMARC) is the actual work.

- [**Listmonk**](https://github.com/knadh/listmonk) — Newsletters and one-to-many announcements at any list size — Listmonk is the lightest fit for the job _(AGPL-3.0)_
- [**Mautic**](https://github.com/mautic/mautic) — Marketing teams that want full automation (lead scoring, segmentation, multi-step journeys), not just newsletters _(GPL-3.0)_
- [**Keila**](https://github.com/pentacent/keila) — Privacy-leaning newsletters that want a clean, modern UI without Mautic's surface area _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Mailchimp](https://code-rho-dun.vercel.app/mailchimp/).

### [SendGrid](https://code-rho-dun.vercel.app/sendgrid/)

_Replaces:_ Transactional email API. SendGrid (now Twilio) sends transactional and marketing email behind an HTTPS API and SMTP relay. Self-hosting the sending box is technically easy; the actual work is establishing IP reputation, SPF/DKIM/DMARC, and surviving spam filters — which is also why most teams pair self-hosted Postal with a relay like Amazon SES.

- [**Postal**](https://github.com/postalserver/postal) — Teams sending real-volume transactional email that want a SendGrid-shaped HTTP API + a clear deliverability dashboard _(MIT)_
- [**Cuttlefish**](https://github.com/mlandauer/cuttlefish) — Rails / Ruby shops that prefer SMTP + an inspectable web UI over an HTTPS API _(AGPL-3.0)_
- [**Haraka**](https://github.com/haraka/Haraka) — Engineers who want a programmable SMTP layer and are comfortable shipping a small amount of glue code _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — SendGrid](https://code-rho-dun.vercel.app/sendgrid/).

### [Substack](https://code-rho-dun.vercel.app/substack/)

_Replaces:_ Newsletter publishing + paid subscriptions. Substack is a hosted newsletter platform — write posts in a web editor, publish to web + email, accept paid subscriptions via Stripe (Substack takes 10%). The self-hostable replacements split the publishing surface (Ghost) from the email-send infrastructure (Listmonk) and the paid-subscription glue; Ghost is the closest one-tool match.

- [**Ghost**](https://github.com/TryGhost/Ghost) — Newsletters with paid subscribers — Ghost is the only mature OSS option that bundles editor + email + Stripe paid memberships _(MIT)_
- [**Listmonk**](https://github.com/knadh/listmonk) — High-volume free newsletters (1M+ subscribers) where Listmonk's send-throughput shines _(AGPL-3.0)_
- [**Writefreely**](https://github.com/writefreely/writefreely) — Writers who want a minimalist public archive + Fediverse reach and don't need paid subscriptions _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Substack](https://code-rho-dun.vercel.app/substack/).

## Forms, surveys & marketing

### [Buffer](https://code-rho-dun.vercel.app/buffer/)

_Replaces:_ Social media scheduling + analytics. Buffer schedules posts to multiple social channels (X, LinkedIn, Instagram, Threads, Mastodon, Bluesky, Pinterest) from one calendar, with per-channel preview and analytics. The self-hostable replacements all do the multi-channel scheduling + queue + per-account auth dance; analytics depth varies.

- [**Postiz**](https://github.com/gitroomhq/postiz-app) — Creators and small agencies who want a Buffer-shaped UI (calendar + composer + queue) under their own domain _(AGPL-3.0)_
- [**Mixpost**](https://github.com/inovector/MixPost) — Solo creators and small businesses who prefer a one-time license to ConvertKit/Buffer's recurring channel-based pricing _(MIT)_
- [**Mastodon Scheduled Posts (built-in)**](https://github.com/mastodon/mastodon) — Fediverse-first creators whose audience is on Mastodon/Bluesky and who want zero extra infrastructure _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Buffer](https://code-rho-dun.vercel.app/buffer/).

### [Linktree](https://code-rho-dun.vercel.app/linktree/)

_Replaces:_ Link-in-bio landing page. Linktree gives creators a single shareable URL that fans out to their other links. The product itself is trivial to clone — the value is the polish, the analytics, and not having to host anything. Self-hostable replacements are essentially static-or-tiny-app pages with a JSON list of links.

- [**LinkStack**](https://github.com/linkstackorg/linkstack) — Creators who want a Linktree look with custom themes, multi-user support, and built-in lightweight analytics _(AGPL-3.0)_
- [**LittleLink**](https://github.com/sethcottle/littlelink) — Anyone whose only requirement is a styled link list and zero ops cost _(MIT)_
- [**BioDrop**](https://github.com/EddieHubCommunity/BioDrop) — Devs who want a profile-shaped link page with a milestones/timeline section, in a Next.js stack they can extend _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Linktree](https://code-rho-dun.vercel.app/linktree/).

### [SurveyMonkey](https://code-rho-dun.vercel.app/surveymonkey/)

_Replaces:_ Online surveys. SurveyMonkey is the dominant hosted survey platform — branched questionnaires, response collection, charts, integrations. The self-hostable replacements all do question types + response collection + reports; what they don't replicate is SurveyMonkey's panel marketplace (paid respondent panels for research).

- [**LimeSurvey**](https://github.com/LimeSurvey/LimeSurvey) — Academic researchers, government, and orgs that need offline-capable surveys (LimeSurvey supports printed-to-paper surveys with OCR-back-in) _(GPL-2.0)_
- [**Formbricks**](https://github.com/formbricks/formbricks) — SaaS teams running in-app micro-surveys (NPS, feature feedback) where embed quality matters more than 100-question instruments _(AGPL-3.0)_
- [**OhMyForm**](https://github.com/ohmyform/ohmyform) — Privacy-first orgs that want a simple, GDPR-compatible survey tool with a forever-free self-host option _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — SurveyMonkey](https://code-rho-dun.vercel.app/surveymonkey/).

### [Typeform](https://code-rho-dun.vercel.app/typeform/)

_Replaces:_ Forms / surveys / quizzes. Typeform is the polished, conversational form tool. Self-hostable replacements (Formbricks, OhMyForm, LimeSurvey) cover the form builder + responses surface; the polish gap is Typeform's animation + logic-jump UX.

- [**Formbricks**](https://github.com/formbricks/formbricks) — Teams that want both surveys + in-product micro-surveys (their snippet supports targeted in-app prompts) _(AGPL-3.0)_
- [**LimeSurvey**](https://github.com/LimeSurvey/LimeSurvey) — Long, formal surveys (research, academic) with branching logic _(GPL-2.0)_
- [**OhMyForm**](https://github.com/ohmyform/ohmyform) — Light Typeform clone with a clean UI for one-off forms _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Typeform](https://code-rho-dun.vercel.app/typeform/).

## Video, audio & courses

### [Audible](https://code-rho-dun.vercel.app/audible/)

_Replaces:_ Audiobook subscription / playback. Audible is Amazon's audiobook store + listening app — bookmarks, sleep timer, variable speed, sync across devices. The self-hostable replacement is essentially one mature project (Audiobookshelf) that owns this niche; secondary options exist but have noticeably less polish.

- [**Audiobookshelf**](https://github.com/advplyr/audiobookshelf) — Audible-leaving listeners with a backlog of purchased books — recovers chapter markers, cover art, and progress sync across devices _(GPL-3.0)_
- [**Booksonic-air**](https://github.com/popeen/Booksonic-Air) — Users already running a Subsonic-ecosystem stack who want audiobook-shaped UX (chapter nav, resume position) on the same client _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Audible](https://code-rho-dun.vercel.app/audible/).

### [Spotify](https://code-rho-dun.vercel.app/spotify/)

_Replaces:_ Music streaming. Spotify is a music streaming subscription — catalogue access, playlists, recommendations, mobile/desktop/cast apps. The self-hostable replacements all serve a music library you own (purchased / ripped / Bandcamp downloads); none of them give you a Spotify-style hosted catalogue, but Subsonic-API tools deliver the playlist + sync + cast UX once you bring the files.

- [**Navidrome**](https://github.com/navidrome/navidrome) — Owners of a digital music collection who want Spotify-style playlists, smart shuffles, and mobile sync against their own files _(GPL-3.0)_
- [**Funkwhale**](https://github.com/funkwhale/funkwhale) — Communities that want a federated music-sharing space — labels, podcast collectives, friend groups _(AGPL-3.0)_
- [**Jellyfin**](https://github.com/jellyfin/jellyfin) — Households that already self-host video on Jellyfin and don't want a second daemon for music _(GPL-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Spotify](https://code-rho-dun.vercel.app/spotify/).

### [Teachable](https://code-rho-dun.vercel.app/teachable/)

_Replaces:_ Online course platform. Teachable hosts online courses — video lessons, quizzes, drip schedules, student accounts, payment via their cart with a transaction fee. The self-hostable replacements (Moodle, Open edX, Chamilo) all do courses + students + grades; what you give up is Teachable's bundled checkout + creator-friendly course-builder UI (you bring Stripe + a CMS-style editor).

- [**Moodle**](https://github.com/moodle/moodle) — Educators or training orgs that need quizzes, certificates, gradebooks, and SCORM compliance _(GPL-3.0)_
- [**Open edX**](https://github.com/openedx/edx-platform) — MOOC-style large-scale course delivery, universities, and orgs publishing dozens of structured courses _(AGPL-3.0)_
- [**Chamilo**](https://github.com/chamilo/chamilo-lms) — Smaller education providers and corporate training teams that want a less complex LMS than Moodle _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Teachable](https://code-rho-dun.vercel.app/teachable/).

### [Twitch](https://code-rho-dun.vercel.app/twitch/)

_Replaces:_ Live streaming + chat. Twitch is the dominant live-streaming platform — RTMP ingest, low-latency HLS playback, real-time chat, subscriptions, channel points. The self-hostable replacements all do RTMP ingest + HLS playback + chat; what they don't replicate is Twitch's discovery, monetization rails, and the network of viewers already there.

- [**Owncast**](https://github.com/owncast/owncast) — Streamers who want a Twitch-like single-channel experience under their own domain with no platform cut _(MIT)_
- [**OvenMediaEngine**](https://github.com/AirenSoft/OvenMediaEngine) — Engineering teams that need ultra-low-latency streaming (auctions, sports, live shopping) below what Twitch's standard HLS provides _(AGPL-3.0)_
- [**Restreamer**](https://github.com/datarhei/restreamer) — Streamers who want to keep Twitch as one of N destinations and gain a self-hosted viewer surface in parallel _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Twitch](https://code-rho-dun.vercel.app/twitch/).

### [Vimeo](https://code-rho-dun.vercel.app/vimeo/)

_Replaces:_ Professional video hosting + embed. Vimeo is the polished, pro-video hosting service — branded player, password-protected videos, custom domains, no third-party ads. The self-hostable replacements all give you a brandable player + embed + access control under your own domain; what they don't replace is Vimeo's network of curated discovery for filmmakers.

- [**PeerTube**](https://github.com/Chocobozzz/PeerTube) — Filmmakers, indie studios, and educators who want Vimeo-shaped privacy modes and a brandable player on their own domain _(AGPL-3.0)_
- [**MediaCMS**](https://github.com/mediacms-io/mediacms) — Brands that want a Vimeo-shaped portal under their domain without ActivityPub federation _(AGPL-3.0)_
- [**Jellyfin**](https://github.com/jellyfin/jellyfin) — Internal-only Vimeo replacements (training videos, board recordings, family archive) _(GPL-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Vimeo](https://code-rho-dun.vercel.app/vimeo/).

### [YouTube (creator)](https://code-rho-dun.vercel.app/youtube/)

_Replaces:_ Video hosting + publishing. YouTube is the dominant hosted video publishing platform — uploads, transcoding, recommendations, comments, monetization. The self-hostable replacements all let you publish videos under your own brand and infrastructure; what they don't replace is YouTube's discovery / recommendation reach. Use these to own your archive and your direct subscribers; treat YouTube itself as a distribution surface alongside.

- [**PeerTube**](https://github.com/Chocobozzz/PeerTube) — Creators with a video archive they want to own end-to-end and who value federation/Fediverse reach _(AGPL-3.0)_
- [**Owncast**](https://github.com/owncast/owncast) — Live streamers who want their own URL, no platform algorithm, and full chat/moderation control _(MIT)_
- [**MediaCMS**](https://github.com/mediacms-io/mediacms) — Brands and orgs that want a YouTube-shaped portal under their domain without the Fediverse moving parts _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — YouTube (creator)](https://code-rho-dun.vercel.app/youtube/).

## Files, photos & sync

### [Cloudinary](https://code-rho-dun.vercel.app/cloudinary/)

_Replaces:_ Image / video CDN + on-the-fly transformation. Cloudinary is a hosted media platform — upload an image, then transform it (resize, format-convert, optimize, watermark) by URL parameters and serve from their CDN. The self-hostable replacements all do URL-driven transforms; you supply your own object storage (S3 / MinIO) for origin and a CDN (Cloudflare in front) for edge delivery.

- [**imgproxy**](https://github.com/imgproxy/imgproxy) — Most use cases — fastest single-binary image processor, near-perfect feature parity with Cloudinary's transformation surface _(MIT)_
- [**Thumbor**](https://github.com/thumbor/thumbor) — Teams who want smart-crop / face detection / feature detection as first-class — Thumbor pioneered this category _(MIT)_
- [**PicGo + libvips/sharp (DIY)**](https://github.com/lovell/sharp) — Teams that want fully custom transform semantics (project-specific watermarking, branding) without paying Cloudinary's per-credit pricing _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Cloudinary](https://code-rho-dun.vercel.app/cloudinary/).

### [Dropbox](https://code-rho-dun.vercel.app/dropbox/)

_Replaces:_ File sync + sharing. Dropbox owns 'a folder that syncs.' Self-hostable replacements cover sync + sharing + mobile clients; the polish gap is in the LAN-sync + selective-sync features.

- [**Nextcloud**](https://github.com/nextcloud/server) — Teams that also want calendar / contacts / talk in the same stack _(AGPL-3.0)_
- [**Seafile**](https://github.com/haiwen/seafile-server) — Teams that prioritize raw sync speed over feature breadth _(AGPL-3.0 (Community Edition))_
- [**Syncthing**](https://github.com/syncthing/syncthing) — Solo / family use where you don't want a server at all _(MPL-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Dropbox](https://code-rho-dun.vercel.app/dropbox/).

### [Google Drive](https://code-rho-dun.vercel.app/google-drive/)

_Replaces:_ Cloud file sync + sharing for teams. Google Drive is the file-sync-and-share layer of Google Workspace — folders shared with people, real-time co-edit on Docs/Sheets, mobile and desktop sync clients. The self-hostable replacements all do the sync + share + web-view core; the gap they don't fully close is real-time collaborative document editing (which needs an extra add-on like Collabora or OnlyOffice).

- [**Nextcloud**](https://github.com/nextcloud/server) — Teams that want the full suite — files, calendar, contacts, talk, docs co-edit — under one login _(AGPL-3.0)_
- [**Seafile**](https://github.com/haiwen/seafile) — Teams whose Drive use is dominated by sync — fast desktop client, very efficient on bandwidth, predictable performance at scale _(AGPL-3.0)_
- [**OwnCloud Infinite Scale**](https://github.com/owncloud/ocis) — Larger orgs that need a Go-based, horizontally-scalable file backend with S3-compatible storage support _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Google Drive](https://code-rho-dun.vercel.app/google-drive/).

### [Google Photos](https://code-rho-dun.vercel.app/google-photos/)

_Replaces:_ Photo backup / library / face search. Google Photos backs up phone photos, runs face/object recognition, and serves a fast browsing UI. The self-hostable replacements have caught up sharply in 2024-2025 — Immich in particular ships face recognition, mobile auto-backup, and timeline scrubbing that match Google Photos for everyday use.

- [**Immich**](https://github.com/immich-app/immich) — Anyone wanting a near-feature-for-feature Google Photos clone — auto-backup, face search, shared albums, fast timeline _(AGPL-3.0)_
- [**PhotoPrism**](https://github.com/photoprism/photoprism) — Power users who want a strong web UI, AI tagging, and a rich filter language; less mobile-first than Immich _(AGPL-3.0)_
- [**LibrePhotos**](https://github.com/LibrePhotos/librephotos) — Users who like the original OwnPhotos/LibrePhotos lineage and prefer MIT to AGPL _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Google Photos](https://code-rho-dun.vercel.app/google-photos/).

### [WeTransfer](https://code-rho-dun.vercel.app/wetransfer/)

_Replaces:_ Large file transfer / one-off send. WeTransfer is a one-off file send service — drop a file in a browser, get a link back, recipient downloads with no account. The self-hostable replacements give you the same upload-and-share-a-link UX while keeping the file on infrastructure you own.

- [**ProjectSend**](https://github.com/projectsend/projectsend) — Agencies and creators sending large client deliverables on a recurring basis — has per-client folders and download analytics _(GPL-2.0)_
- [**Send (Timvisee fork)**](https://github.com/timvisee/send) — Privacy-first sends where you want client-side encryption and predictable expiry semantics — the closest spiritual heir to Firefox Send _(MPL-2.0)_
- [**OnionShare**](https://github.com/onionshare/onionshare) — Ad-hoc, fully-anonymous transfers — journalist→source, sensitive documents, situations where you don't want a public IP in the chain _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — WeTransfer](https://code-rho-dun.vercel.app/wetransfer/).

## CRM, billing & ops

### [Calendly](https://code-rho-dun.vercel.app/calendly/)

_Replaces:_ Scheduling / booking links. Calendly is the default 'paste a booking link' tool. The self-hostable alternatives — especially Cal.com — have reached parity on round-robin, group events, and embeds.

- [**Cal.com**](https://github.com/calcom/cal.com) — Teams who want a Calendly clone they fully control, including the booking page branding _(AGPL-3.0)_
- [**Easy!Appointments**](https://github.com/alextselegidis/easyappointments) — Service businesses (salons, clinics) that want simple appointment booking _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Calendly](https://code-rho-dun.vercel.app/calendly/).

### [DocuSign](https://code-rho-dun.vercel.app/docusign/)

_Replaces:_ Electronic signature / document signing. DocuSign sends documents for legally-binding e-signature, with audit trails and (in the US/EU) eIDAS / ESIGN-Act-compliant signing flows. The self-hostable replacements have matured fast; the legal compliance machinery is in the OSS itself, the part you still arrange yourself is the trusted-timestamp authority.

- [**Documenso**](https://github.com/documenso/documenso) — Teams that want a polished, modern DocuSign-shaped UI on their own infra with strong defaults _(AGPL-3.0)_
- [**DocuSeal**](https://github.com/docusealco/docuseal) — Teams that want DocuSign-shaped APIs (template + submission + webhook flow) and don't mind a Rails stack _(AGPL-3.0)_
- [**OpenSign**](https://github.com/OpenSignLabs/OpenSign) — Teams that want SAML/OAuth team auth, role-based templates, and a Notion-style workspace shape around contracts _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — DocuSign](https://code-rho-dun.vercel.app/docusign/).

### [HubSpot](https://code-rho-dun.vercel.app/hubspot/)

_Replaces:_ CRM + marketing automation. HubSpot bundles CRM + email marketing + landing pages. Self-host alternatives split that bundle — you get a CRM (EspoCRM, SuiteCRM) but rebuild marketing automation separately (Mautic, Listmonk).

- [**EspoCRM**](https://github.com/espocrm/espocrm) — Sales teams that want a HubSpot CRM clone without the upsell layer _(GPL-3.0)_
- [**Mautic**](https://github.com/mautic/mautic) — Marketing teams that want HubSpot's drip + lead-scoring on their own infra _(GPL-3.0)_
- [**Listmonk**](https://github.com/knadh/listmonk) — Newsletter / one-off campaign use cases _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — HubSpot](https://code-rho-dun.vercel.app/hubspot/).

### [Mint](https://code-rho-dun.vercel.app/mint/)

_Replaces:_ Personal finance / budget tracking. Mint was Intuit's free personal-finance app — bank account aggregation, automatic categorization, budgets, net-worth tracking. Mint shut down in March 2024 and Intuit nudged users to Credit Karma; the self-hostable replacements all rebuild the budget + categorization + net-worth triangle, with the bank-feed gap filled by Plaid/SimpleFIN bridges or manual CSV import.

- [**Actual Budget**](https://github.com/actualbudget/actual) — Users who want a YNAB-style budget engine with self-hosted sync and a polished modern UI _(MIT)_
- [**Firefly III**](https://github.com/firefly-iii/firefly-iii) — Users who want full double-entry accuracy and reporting depth (Sankey diagrams, expense-by-category, multi-currency) _(AGPL-3.0)_
- [**Maybe Finance**](https://github.com/maybe-finance/maybe) — Mint refugees who want the closest visual + functional one-for-one replacement, including the net-worth dashboard _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Mint](https://code-rho-dun.vercel.app/mint/).

### [Pipedrive](https://code-rho-dun.vercel.app/pipedrive/)

_Replaces:_ Sales CRM / pipeline management. Pipedrive is a sales CRM organized around the deal pipeline — drag deals through stages, log calls/emails, see forecasts. The self-hostable replacements all rebuild contacts + deals + pipelines + activities; what they don't fully replicate is Pipedrive's polished mobile app and tight email-sync UX.

- [**EspoCRM**](https://github.com/espocrm/espocrm) — Small sales teams that want a lightweight, customizable CRM with a clear admin UI for adding entities and workflows _(AGPL-3.0)_
- [**SuiteCRM**](https://github.com/salesagility/SuiteCRM) — Larger sales teams with complex processes (territory, multi-stage approvals) that have outgrown Pipedrive's lighter model _(AGPL-3.0)_
- [**Krayin**](https://github.com/krayin/laravel-crm) — Teams that want a modern, Pipedrive-shaped UX with a Laravel codebase they can hack on _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Pipedrive](https://code-rho-dun.vercel.app/pipedrive/).

### [QuickBooks](https://code-rho-dun.vercel.app/quickbooks/)

_Replaces:_ Small business accounting. QuickBooks Online is the dominant SMB accounting SaaS — invoicing, expenses, bank reconciliation, sales tax, payroll add-on, accountant collaboration. The self-hostable replacements all rebuild double-entry bookkeeping + invoicing + reports; what they don't bundle is a pre-built bank-feed network or a US payroll engine — those need separate connectors and (often) a tax-filing service.

- [**Akaunting**](https://github.com/akaunting/akaunting) — SMBs and freelancers who want a clean QuickBooks-shaped UI with optional paid extensions for the gaps _(GPL-3.0)_
- [**InvoicePlane**](https://github.com/InvoicePlane/InvoicePlane) — Freelancers and consultants whose QuickBooks use is 80% invoicing and 20% record-keeping _(MIT)_
- [**ERPNext**](https://github.com/frappe/erpnext) — Growing SMBs that expect to outgrow QuickBooks and want one tool for accounting + inventory + HR + CRM _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — QuickBooks](https://code-rho-dun.vercel.app/quickbooks/).

### [Salesforce](https://code-rho-dun.vercel.app/salesforce/)

_Replaces:_ CRM (sales pipeline). Salesforce is the enterprise CRM default; the self-host alternatives all cover Contact / Account / Opportunity / Pipeline well, and lag on the AppExchange ecosystem of pre-built sales-enablement add-ons.

- [**Twenty**](https://github.com/twentyhq/twenty) — Modern teams that want a Notion-shaped CRM with custom objects and clean APIs _(AGPL-3.0)_
- [**EspoCRM**](https://github.com/espocrm/espocrm) — Sales teams that want a feature-rich Salesforce-shaped CRM (dashboards, workflows, custom fields) without the seat cost _(AGPL-3.0)_
- [**SuiteCRM**](https://github.com/salesagility/SuiteCRM) — Teams that want the closest feature-for-feature Salesforce clone (campaigns, quotes, contracts, reports) _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Salesforce](https://code-rho-dun.vercel.app/salesforce/).

### [Shopify](https://code-rho-dun.vercel.app/shopify/)

_Replaces:_ Ecommerce platform. Shopify owns the hosted-storefront default; alternatives are credible only if you accept owning checkout, shipping, and payments integration yourself. WooCommerce is the volume leader in self-host; Medusa and Saleor are the modern headless options.

- [**Medusa**](https://github.com/medusajs/medusa) — Devs building custom storefronts who want headless commerce with a JS/TS stack _(MIT)_
- [**Saleor**](https://github.com/saleor/saleor) — Teams that want a GraphQL-first headless commerce stack with channel-based multi-store _(BSD-3-Clause)_
- [**WooCommerce**](https://github.com/woocommerce/woocommerce) — Stores already on the WordPress stack or that need a content-marketing site + storefront in one CMS _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Shopify](https://code-rho-dun.vercel.app/shopify/).

### [Toggl Track](https://code-rho-dun.vercel.app/toggl/)

_Replaces:_ Time tracking. Toggl Track is a per-user time tracker — start/stop a timer, tag with project + client, generate reports for invoicing. The self-hostable replacements all do the timer + project + report triangle; differences are mostly UI polish and team/admin features.

- [**Kimai**](https://github.com/kimai/kimai) — Freelancers and agencies that bill hourly and need invoice-ready reporting — Kimai's invoice templates output PDF directly from tracked time _(AGPL-3.0)_
- [**Solidtime**](https://github.com/solidtime-io/solidtime) — Teams that prefer Laravel/Livewire familiarity and want a modern, actively-developed Toggl replacement _(AGPL-3.0)_
- [**TimeTagger**](https://github.com/almarklein/timetagger) — Solo users who like a flat tag model — fast to log, no setup overhead _(GPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Toggl Track](https://code-rho-dun.vercel.app/toggl/).

## AI / LLM tooling

### [ChatGPT](https://code-rho-dun.vercel.app/chatgpt/)

_Replaces:_ AI chat assistant (consumer UI). ChatGPT is OpenAI's hosted chat product — a web/mobile UI on top of GPT-4o with conversation history, file uploads, image generation, and tools. The self-hostable replacements pair an open-weight model (via Ollama or your favorite inference server) with a polished chat UI that matches the conversation/history/file-attach surface most users actually interact with.

- [**Open WebUI**](https://github.com/open-webui/open-webui) — Teams that want a ChatGPT-shaped multi-user web app with RBAC, prompt templates, and a built-in RAG knowledge base _(BSD-3-Clause)_
- [**LibreChat**](https://github.com/danny-avila/LibreChat) — Power users who want one chat UI in front of many providers — switch models mid-conversation, fork threads, plugin support _(MIT)_
- [**Jan**](https://github.com/menloresearch/jan) — Single users who want an Electron desktop ChatGPT replacement with no server, no Docker, no account _(AGPL-3.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — ChatGPT](https://code-rho-dun.vercel.app/chatgpt/).

### [DeepL](https://code-rho-dun.vercel.app/deepl/)

_Replaces:_ Machine translation API. DeepL is the German translation service known for translation quality that beats Google Translate on European-language pairs. The self-hostable replacements all run open neural-MT models on your own hardware; quality on common pairs (EN ↔ DE/FR/ES) is now within striking distance of DeepL, with the gap widening on lower-resource pairs.

- [**LibreTranslate**](https://github.com/LibreTranslate/LibreTranslate) — Web apps that want a self-hosted translation API for user content (UGC translation, support ticket I18n) _(AGPL-3.0)_
- [**Argos Translate**](https://github.com/argosopentech/argos-translate) — Batch translation pipelines (subtitle files, document translation jobs) where you don't need an HTTP service _(MIT)_
- [**OPUS-MT (Marian NMT)**](https://github.com/Helsinki-NLP/Opus-MT) — Research, low-resource language pairs, and teams that want to fine-tune translation models for a specific domain _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — DeepL](https://code-rho-dun.vercel.app/deepl/).

### [GitHub Copilot](https://code-rho-dun.vercel.app/github-copilot/)

_Replaces:_ AI code completion / chat in the IDE. GitHub Copilot is a paid IDE plugin that streams code completions and chat answers from a hosted model. The self-hostable replacements run an open-weight code model (DeepSeek-Coder, Qwen2.5-Coder, StarCoder2) on your own GPU and serve it through an editor extension that mimics Copilot's tab-complete + chat UX.

- [**Continue**](https://github.com/continuedev/continue) — Developers who already run a local model and want the Copilot UX (ghost-text + chat + edit) without the hosted bill _(Apache-2.0)_
- [**Tabby**](https://github.com/TabbyML/tabby) — Teams that want one centrally-hosted code-AI server with admin controls and per-developer usage tracking _(Apache-2.0)_
- [**Aider**](https://github.com/Aider-AI/aider) — Terminal-first developers who want a pair-programmer that operates on whole files and commits diffs to git _(Apache-2.0)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — GitHub Copilot](https://code-rho-dun.vercel.app/github-copilot/).

### [OpenAI API](https://code-rho-dun.vercel.app/openai-api/)

_Replaces:_ LLM inference API. OpenAI's API gives you GPT-4o / o-series chat completions, embeddings, and tool use behind a single HTTPS endpoint billed per token. The self-hostable replacements split the job in two: a model server (Ollama, vLLM, TGI) that runs an open-weight model on your own GPU, and an OpenAI-compatible router (LiteLLM) that exposes /v1/chat/completions to clients that already speak the OpenAI protocol.

- [**Ollama**](https://github.com/ollama/ollama) — Single-machine deployments and laptops; the easiest on-ramp from OpenAI for a developer team _(MIT)_
- [**vLLM**](https://github.com/vllm-project/vllm) — Production inference at scale — vLLM's continuous batching is what you want when 10+ concurrent users hit the endpoint _(Apache-2.0)_
- [**LiteLLM**](https://github.com/BerriAI/litellm) — Teams that want one OpenAI-shaped endpoint in front of many backends (mix of self-hosted + hosted Anthropic + hosted OpenAI for fallback) _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — OpenAI API](https://code-rho-dun.vercel.app/openai-api/).

### [Otter.ai](https://code-rho-dun.vercel.app/otter-ai/)

_Replaces:_ Meeting transcription / AI notes. Otter.ai records meetings, generates transcripts, and produces AI summaries with speaker attribution. The self-hostable replacement story revolves around OpenAI Whisper (now an open model) plus thin wrappers for diarization (who-spoke-when) and summarization (LLM call) — you assemble the pipeline yourself or pick a project that bundles it.

- [**Whisper.cpp**](https://github.com/ggerganov/whisper.cpp) — Engineers who want a scriptable, shell-friendly transcription pipeline with no daemon to operate _(MIT)_
- [**Vibe (Whisper desktop)**](https://github.com/thewh1teagle/vibe) — Single users who want a Whisper-powered desktop transcriber with a modern UI; no command line, no server _(MIT)_
- [**Briefing (Buzz / Speaches)**](https://github.com/chidiwilliams/buzz) — Teams that already rely on the OpenAI Audio API and want a drop-in self-hosted endpoint via Speaches plus a desktop tool for one-off jobs _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Otter.ai](https://code-rho-dun.vercel.app/otter-ai/).

## Self-hosted hosting

### [Cloudflare DNS](https://code-rho-dun.vercel.app/cloudflare-dns/)

_Replaces:_ Authoritative DNS hosting. Cloudflare DNS is the most popular hosted authoritative-DNS — anycast nameservers, polished web UI, free DNSSEC, API. The self-hostable replacements all serve authoritative DNS records; what they don't replicate easily is Cloudflare's anycast network of 300+ edge POPs (you'd run a few VPSs in different regions for crude global anycast).

- [**PowerDNS**](https://github.com/PowerDNS/pdns) — Teams that want a battle-tested, RFC-compliant authoritative DNS with a clean web admin and SQL-backed records _(GPL-2.0)_
- [**BIND**](https://github.com/isc-projects/bind9) — Sysadmins who want the reference DNS implementation and are comfortable with text-file zone management _(MPL-2.0)_
- [**NSD + Knot DNS**](https://github.com/NLnetLabs/nsd) — Authoritative-only deployments where minimal attack surface and high performance per CPU matter (TLDs, DNS providers) _(BSD-3-Clause)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Cloudflare DNS](https://code-rho-dun.vercel.app/cloudflare-dns/).

### [Tailscale](https://code-rho-dun.vercel.app/tailscale/)

_Replaces:_ Mesh VPN / zero-config networking. Tailscale wraps WireGuard with magic identity + NAT traversal. The leading self-hostable replacement (Headscale) is a drop-in coordination server — your Tailscale clients keep working, just talking to your control plane.

- [**Headscale**](https://github.com/juanfont/headscale) — Teams that already love Tailscale UX but don't want a SaaS dependency _(BSD-3-Clause)_
- [**Netbird**](https://github.com/netbirdio/netbird) — Teams who want a Tailscale-shaped product + web admin UI in one self-hosted package _(BSD-3-Clause)_
- [**Innernet**](https://github.com/tonarino/innernet) — Static, server-to-server meshes (small fleet, infra-only) _(MIT)_

See setup time, monthly cost, and step-by-step migration sketches on [osalt.dev — Tailscale](https://code-rho-dun.vercel.app/tailscale/).

## Contributing

Edits land **upstream first**. The canonical source for each entry lives in [SolvoHQ/os-alt](https://github.com/SolvoHQ/os-alt) under [`code/data/saas/<slug>.json`](https://github.com/SolvoHQ/os-alt/tree/master/code/data/saas). This README is regenerated from those files. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors of this list have waived all copyright and related or neighboring rights to the list itself ([CC0](./LICENSE)). The linked projects retain their own licenses.
