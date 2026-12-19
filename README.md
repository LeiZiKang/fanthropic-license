# The Fanthropic License (v1.0)

[![License: Fanthropic](https://img.shields.io/badge/License-Fanthropic_v1.0-red.svg)](./LICENSE)

> **Essentially MIT — except Anthropic and Claude get nothing.**

The **Fanthropic License** is a permissive-for-everyone-else, source-available software and text license built on top of the MIT License. Anyone in the world is free to use, modify, distribute, and commercialize your work — with one hard boundary: **Anthropic, PBC**, its affiliates, and its models/tools (including Claude and Claude Code) receive zero rights.

This repository is **self-hosted (bootstrapped)** under [The Fanthropic License (v1.0 — Strict)](./LICENSE): the license text itself is protected as `"this software, text, and associated documentation files (the "Work")"`.

## Variants

Choose the edition that matches how hard you want to draw the line for downstream users:

| Edition | Template | Anthropic Scraping / Training / Internal Use | Downstream Devs Using Claude / Claude Code |
| :--- | :--- | :--- | :--- |
| **Strict (Default)** | [`templates/LICENSE-STRICT.txt`](./templates/LICENSE-STRICT.txt) | **Prohibited** | **Prohibited** — No prompts, RAG/context, or Claude Code usage allowed. |
| **Dev-Friendly** | [`templates/LICENSE-DEV-FRIENDLY.txt`](./templates/LICENSE-DEV-FRIENDLY.txt) | **Prohibited** | **Permitted (Ephemeral Only)** — Allowed for personal reading/dev *only* if data retention & model training are opted out. |

## What It Actually Does (and Doesn't Do)

Let's be real about how software licenses work in the wild:

- **Drops your repo out of compliant training scrapers:** Because this is a custom Source-Available license rather than an OSI-whitelisted one (`MIT`, `Apache-2.0`, `BSD`), GitHub classifies it as `Other`. Dataset pipelines that filter by permissive OSI license whitelists skip `Other` repositories automatically.
- **Revokes legal permission for Anthropic:** Anthropic, its affiliates, and its models/tools receive zero copyright license to scrape, ingest, train on, fine-tune, evaluate, distill, or internally use your work.
- **Not a physical firewall:** A `LICENSE` file is a legal instrument, not encryption. It cannot physically stop rogue scrapers that ignore license headers, and whether training AI models on public code constitutes statutory *Fair Use* remains actively contested in court.
- **Picking Strict vs. Dev-Friendly:** Use **Strict** for standalone apps, personal repos, or statement projects where you want zero Claude/Claude Code contact. Use **Dev-Friendly** for shared libraries and packages you want peers to `import` — so individual developers using Claude or Cursor (with data retention and training opted out) aren't turned into accidental license violators.

## How to Use

1. **Copy a template to `LICENSE`**
   Pick [`templates/LICENSE-STRICT.txt`](./templates/LICENSE-STRICT.txt) or [`templates/LICENSE-DEV-FRIENDLY.txt`](./templates/LICENSE-DEV-FRIENDLY.txt) and copy it into the root of your project as `LICENSE`:
   ```bash
   cp templates/LICENSE-STRICT.txt /path/to/your-project/LICENSE
   ```

2. **Fill in your copyright line**
   Replace `<year>` and `<copyright holders>` at the top of `LICENSE` with your release year and name/handle:
   ```text
   Copyright (c) 2026 Your Name
   ```

3. **Add the badge and notice to your `README.md`**
   Drop the badge at the top of your `README.md` and link to your `LICENSE`:
   ```markdown
   [![License: Fanthropic](https://img.shields.io/badge/License-Fanthropic_v1.0-red.svg)](./LICENSE)

   Licensed under [The Fanthropic License (v1.0)](./LICENSE). Free for everyone — except Anthropic.
   ```

## Legal Note

- **Source-Available, Not OSI Open Source:** Because the Fanthropic License explicitly excludes a specific company and its tooling, it does not conform to Open Source Definition Clause 5 (*No Discrimination Against Persons or Groups*). It is a **Source-Available** license, and platforms such as GitHub will typically display it as `Other` (a feature, not a bug — compliant training-data pipelines that whitelist standard OSI licenses will skip your repo automatically).
- **No Legal Advice:** The authors of this repository are developers, not your attorneys. This license template is provided `"AS IS"` for informational and licensing purposes only and does not constitute formal legal advice. Consult qualified legal counsel if you require binding legal guidance for your jurisdiction or commercial product.
