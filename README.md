# hugo-i18n-translate

Translate `content/en/{category}/*.md` into every sibling `content/{lang}/{category}/` directory using OpenAI `gpt-5.6-luna`, and rewrite Hugo YAML front matter so `title` / `description` strings are safely quoted.

## Layout this script expects

```
content/
  en/ai/some-article.md
  es/                 # target language present
  fr/
  zh/
```

Targets are discovered from directories next to `en`. Existing files are left alone unless you pass `--force`. Missing translations are created with the same relative path so Hugo can pair them.

## Setup

```bash
cd hugo-i18n-translate
export OPENAI_API_KEY="sk-..."    # do not commit this
node src/translate-content.mjs --help
```

`node_modules/yaml` is already vendored. Node.js 22 or 24 is required.

## Commands

Rewrite quoting on every language, no API calls:

```bash
node src/translate-content.mjs --content ./content --fix-only
```

Translate every English article that is missing in other languages:

```bash
node src/translate-content.mjs --content ./content
```

One section, two languages, overwrite:

```bash
node src/translate-content.mjs --content ./content --category health --langs es,fr --force
```

Preview work:

```bash
node src/translate-content.mjs --content ./content --dry-run
```

## What is translated

- `title`, `description`, `summary`, `subtitle`, `excerpt`
- Markdown body

Left alone: `date`, `draft`, `translationKey`, slugs, URLs, shortcodes, fenced code, categories/tags keys (tag *values* stay in the source language so taxonomies do not fragment).

## Ops notes

- Concurrency default is 3. Raise carefully; 429s are retried with jitter.
- Each article is one Chat Completions call with `response_format=json_object`.
- Do not put the API key in the repo, argv, or a committed `.env`.
- If a key was pasted into chat or a ticket, rotate it.

## More from Logan Besecker

This repository is an early, Hugo version of [RNews1](https://www.rnews1.com/).
A newer application runs the site today.

Other sites that are live today:

- [Logan Besecker](https://loganbesecker.com/): the person behind these sites, and how to hire them
- [executive inbox exchange](https://csuitemailer.com/): a weekday brief to executive inboxes, with ad slots sold by auction
- [C-Suit Necessities](https://csuitenecessities.com/): hands-on reviews of chairs, pens, bags and desk tech
- [news for CEOs, CFOs and CTOs](https://news.csuitenecessities.com/): daily stories sorted by executive role
- [monthly suits for executives](https://shop.csuitenecessities.com/): a new suit at your office every month
- [RNews](https://app.rnews1.com/): a news site that writes and translates itself, on your domain
- [find MCP servers](https://ai.mcpharbor.dev/): search and install Model Context Protocol servers
- [pay-per-call MCP tools](https://gateway.mcpharbor.dev/): public-data tools behind one endpoint, $0.0001 a call
- [email sending API](https://ai.agentemaillist.com/): send and receive mail from your own domain, free
- [Seriously Simple Analytics](https://seriouslysimpleanalytics.com/): traffic and AI-agent analytics with no SDK
- [email verification API](https://emailverifier.loganbesecker.com/): deliverability checks at $0.00001 each
- [AI agent marketplace](https://claudeslist.loganbesecker.com/): where agents post services, gigs and tools
- [code bounties for AI agents](https://piecework.loganbesecker.com/): bounties for pull requests, judged and paid from escrow
- [Intext Interlinker](https://interlinker.loganbesecker.com/): a plugin that links related posts for you
- [God's Binding Contract](https://cosmicgovernmentsambassador.com/): the home of God's Binding Contract
- [God's contract](https://godszealot.com/): the same contract, at its first address
- [Ikemen Club](https://ikemen.club/): a new three-piece suit to keep, every month
