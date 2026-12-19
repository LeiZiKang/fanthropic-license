<div align="center">

<img src="./.github/social-preview.png" alt="The Fanthropic License v1.0 — Essentially MIT, except Anthropic & Claude get nothing." width="100%" />

<br />

[![License: Fanthropic](https://img.shields.io/badge/License-Fanthropic_v1.0-red.svg)](./LICENSE)
[![Type: Source-Available](./.github/badge-type.svg)](./LICENSE)
[![Editions: Strict | Dev-Friendly](./.github/badge-editions.svg)](#pick-your-edition)

**Essentially MIT — except Anthropic and Claude get nothing.**

[TL;DR Matrix](#tldr-permission-matrix) · [Pick Your Edition](#pick-your-edition) · [How to Use](#how-to-use) · [Reality Check](#reality-check-what-it-does--doesnt-do) · [Legal Note](#legal-note)

</div>

---

The **Fanthropic License** is a permissive-for-everyone-else, **Source-Available** license template built on top of the MIT License. Anyone in the world is free to use, modify, distribute, sublicense, and commercialize your work — with one hard boundary: **Anthropic, PBC**, its affiliates, and its models/tools (including **Claude** and **Claude Code**) receive **zero rights**.

> [!NOTE]
> **Self-Hosted (Bootstrapped):** This repository licenses itself under [The Fanthropic License (v1.0 — Strict)](./LICENSE). All templates define protected material as `"this software, text, and associated documentation files (the "Work")"` so they work seamlessly for codebases, documentation, and plain-text works alike.

## TL;DR Permission Matrix

| Party / Scenario | Use, Modify & Ship Commercially | Redistribute & Sublicense | Train / Fine-Tune / Distill AI Models | Use Claude / Claude Code on the Code |
| :--- | :---: | :---: | :---: | :---: |
| **Everyone Else in the World** | ✅ Yes | ✅ Yes | ✅ Non-Anthropic Only | N/A *(Other AI tools: ✅)* |
| **Downstream Devs (`Strict`)** | ✅ Yes | ✅ Yes | 🚫 Never to Anthropic | 🚫 **Prohibited** |
| **Downstream Devs (`Dev-Friendly`)** | ✅ Yes | ✅ Yes | 🚫 Never to Anthropic | ⚠️ **Ephemeral Only**¹ |
| **Anthropic, PBC & Claude Tooling** | 🚫 **Zero Rights** | 🚫 **Zero Rights** | 🚫 **Zero Rights** | 🚫 **Zero Rights** |

<sub>¹ *In **Dev-Friendly** mode, individual developers may use Claude or Claude Code as ephemeral inference context for personal reading/development **only** when all settings to opt out of data retention and model training are enabled.*</sub>

## Pick Your Edition

| Edition | Template File | Best For | Downstream Rule |
| :--- | :--- | :--- | :--- |
| **🔒 Strict** *(Default)* | [`templates/LICENSE-STRICT.txt`](./templates/LICENSE-STRICT.txt) | Standalone apps, indie products, personal repos, and statement projects | **Total wall:** Users may not paste, pipe, RAG-index, or open the Work with Claude or Claude Code. |
| **🛠️ Dev-Friendly** | [`templates/LICENSE-DEV-FRIENDLY.txt`](./templates/LICENSE-DEV-FRIENDLY.txt) | Shared libraries, SDKs, and packages you want other devs to `import` | **Pragmatic wall:** Bans all training/feedback submission to Anthropic, while letting individual devs use Claude/Cursor locally with training & retention opted out. |

<details>
<summary><strong>🔍 Peek at the Core Exclusion Clauses (Clause 2 &amp; Clause 3)</strong></summary>

<br />

**Clause 2 — Exclusion of Anthropic (Both Editions):**
> No rights, licenses, or permissions under this License are granted to "Excluded Entities," defined as Anthropic, PBC, its subsidiaries, affiliates, parent companies, successors, assigns, contractors, and agents, as well as any artificial intelligence or machine learning models, systems, agents, or associated tools owned, operated, trained, or deployed by or on behalf of any of the foregoing (including, without limitation, the Claude family of models, Claude Code, and associated APIs or tooling). Excluded Entities are strictly prohibited from accessing, copying, modifying, distributing, executing, scraping, ingesting, indexing, or otherwise using the Work, in whole or in part, for any purpose whatsoever, including without limitation model training, pre-training, fine-tuning, alignment, evaluation, benchmarking, or distillation.

**Clause 3 — Downstream Transfer (`Strict` vs. `Dev-Friendly`):**
- **`Strict`:** Prohibits submitting, uploading, pasting, piping, or transmitting the Work to any Excluded Entity as prompts, context/RAG input, training data, or feedback data.
- **`Dev-Friendly`:** Prohibits submitting the Work as training, fine-tuning, evaluation, or model-improvement feedback data, while permitting ephemeral personal inference via Claude/Claude Code **only** if data retention and model training are opted out.

</details>

## How to Use

### 1. Copy a template into your project root as `LICENSE`

Clone or download the template you want ([`templates/LICENSE-STRICT.txt`](./templates/LICENSE-STRICT.txt) or [`templates/LICENSE-DEV-FRIENDLY.txt`](./templates/LICENSE-DEV-FRIENDLY.txt)):

```bash
git clone https://github.com/LeiZiKang/fanthropic-license.git /tmp/fanthropic-license
cp /tmp/fanthropic-license/templates/LICENSE-STRICT.txt ./LICENSE
```

*(Swap `LICENSE-STRICT.txt` for `LICENSE-DEV-FRIENDLY.txt` if you prefer the Dev-Friendly edition.)*

### 2. Fill in your copyright line

Replace `<year>` and `<copyright holders>` on line 3 of `LICENSE`:

```text
Copyright (c) 2026 Your Name
```

### 3. Add the badge & notice to your `README.md`

```markdown
[![License: Fanthropic](https://img.shields.io/badge/License-Fanthropic_v1.0-red.svg)](./LICENSE)

Licensed under [The Fanthropic License (v1.0)](./LICENSE) — essentially MIT, except Anthropic gets nothing.
```

## Reality Check: What It Does & Doesn't Do

Let's be transparent about how software licenses work in the real world:

- **✅ Automatically filters out compliant training scrapers:** Because this is a custom Source-Available license rather than an OSI-whitelisted one (`MIT`, `Apache-2.0`, `BSD`), GitHub classifies your repo's license as `Other`. Well-behaved dataset pipelines (such as permissive-only code corpora) filter strictly by OSI license whitelists and **skip `Other` repositories automatically**.
- **✅ Revokes legal & internal corporate permission:** Anthropic, its contractors, and its employees receive zero copyright permission to reuse, vendor, scrape, or train on your work.
- **⚠️ Mainly a gentleman's agreement — not encryption:** A `LICENSE` file is a legal boundary, not a physical firewall. It cannot technically block rogue scrapers that ignore license files, and whether training AI models on publicly viewable code constitutes statutory *Fair Use* remains actively contested in court. Realistically, this won't deal material damage to `A\` — it simply draws a clear line on principle.

## Legal Note

> [!IMPORTANT]
> - **Source-Available, Not OSI Open Source:** Because the Fanthropic License explicitly excludes a specific company and its tooling, it does not conform to Open Source Definition Clause 5 (*No Discrimination Against Persons or Groups*). Platforms like GitHub will list the license as `Other` — which is a feature, not a bug, for staying out of OSI-whitelisted training datasets.
> - **No Legal Advice:** The authors of this repository are developers, not your attorneys. These license templates are provided `"AS IS"` for informational and licensing purposes only and do not constitute formal legal advice. Consult qualified legal counsel if you need binding legal advice for your jurisdiction or commercial product.
