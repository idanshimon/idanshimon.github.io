# Changelog

Publication history for Beyond AI (idanshimon.github.io). Newest first.

## 2026-12-10

### Published

- **[Is 2027 finally ready for local models?](local-models-2027/)**: a clean-session coding benchmark. The original Qwen4-35B-A3B (Q4, llama.cpp) on one rented A100 ran against Claude Opus 5.5, GPT-6.2 Sol and Gemini 4 Neon on 4 coding tasks with hidden graders, in a minimal harness and in GitHub Copilot CLI. The post reports time and cost per feature, tokens, quality, and the GPU operations log. Site designed by Gemini 4 Neon (xhigh). Data and code: [qwen4-bench](https://github.com/idanshimon/qwen4-bench).

## 2026-12-07

### Published

- **[The model was the malware: inside the Mir2k / ollie GGUF campaign](gguf-model-malware/)**: defensive teardown of the November 2026 Hugging Face GGUF supply-chain campaign (11.47 MB Windows RAT appended past the final tensor, armed days later via a chat-template edit). Includes a 4-scenario live attack simulator, animated GGUF byte map, stdlib Gate-2 tail checker, sandboxed Jinja template-diff script, agent pre-exec guard, and Defender XDR KQL hunt.
- **[Did someone just break internet encryption? What an attacker can actually do.](breaking-encryption-december-2026/)**: an offensive-security teardown of the December 2026 NSA advisory (PP-26-4956), Anthropic's Lean-4-formalized lattice papers, and Google Quantum AI's March 2026 Bitcoin resource estimates (arXiv:2603.28846). Ships with interactive inline SVG diagrams (the three-door threat map, Bitcoin output-type attack anatomy, Shor's retry-probability calculator, and a TLS Harvest-Now-Decrypt-Later x-ray), a primitive-by-primitive status matrix, migration timeline, social preview card, and verified primary citations.

## 2026-11-09 · Homepage refresh
- New headline, glowing trap squares with hover details, a wall of article cards, and fade-in on scroll.

## 2026-11-08

### Published

- **[Decision models, Part 2: harder tests, more models](decision-models-part-2/)**: a follow-up to Part 1. A matched 96-case synthetic test across Microsoft-Decision-1, Cloudflare Clef-flash, Kev-4B, Open-Jev-2B and keyword rules; a recount of a public creator video's decision race; our own spam (with and without keywords), model-routing and caption-replay teleprompter tests; and Clef-flash and Kev 1.0 running on an Apple laptop. Four inline SVG charts with phone layouts and light/dark styling, a social card, and downloadable synthetic data. Every number is recomputed from saved per-case results.

### Updated

- **[Not every agent step needs a generated answer](decision-models/)**: added a link to Part 2 before the sources section. Measurements unchanged.

## 2026-10-24

### Updated

- Renamed the publication to **Beyond AI**, with the tagline **Architecting the Future**. Updated navigation, browser/social metadata, shared monogram and homepage preview. Existing article URLs, measured results and interactive code are preserved.

## 2026-10-23

### Updated

- Removed the unlisted memory architecture comparison page.
- Share previews: the homepage and every listed article now have a preview image and Open Graph tags, so links shared on LinkedIn show a proper card.
- **[How GitHub Copilot cost centers actually work](ghcp-cost-centers/)** rewritten as a picture-first guide: five new diagrams (shared pool vs. fenced teams, how the fence is sized, which control acts when, how to give a team more, lockout checklist), new layout, and an update against current GitHub docs: pool caps and per-user team budgets are in the billing UI, paid overage is on by default, overage bills to GitHub unless you attach Azure, budget expiration dates and budget increase requests added.
- **[Homepage](./)** redesigned: a hero stating the method ("I run the benchmark three times."), an animated panel replaying all 432 workingset trials (351 correct, 77 "not in context", 4 trap failures), a principles strip, topic filters, per-article illustrations with key-number badges and reading time, an about box, and social preview tags. Still static HTML, self-hosted fonts, no trackers.
- **[workingset](workingset/)** rewritten for v0.4.1: billed savings stated as 2× to 4× (the 34× is file size), latency corrected (faster on all 9 models), scaling remeasured across 32 branches, flow diagram redrawn, ContextForge described from its source, internal references removed. Dashboard, glossary and integration guide updated to match.
- Added OpenSpec (`openspec/`) with specs for the homepage, article pages, content integrity, publishing and privacy.

## 2026-10-15

### Published

- **[I trained a 769-parameter gatekeeper to pick agent memory. On a frontier model, noisy search beat it.](morrow/)** — an empirical study of Morrow, a local-first agent memory workbench that trains a 769-parameter logistic applicability head (`768` weights + `1` bias over a frozen `nomic-embed-text` encoder) for each user-approved rule while keeping the base LLM frozen. Covers the Captain Maple false-friend problem (`bonjour` triggering a greeting rule under cosine similarity), the 216 generation trials across `ollama:llama3.2:3b` and `copilot:gpt-5.6-sol` where `33/36` selection precision improved the 3B model (`18/36` vs. `15/36`) but lost to `0/36` noisy retrieval on the frontier model (`33/36` vs. `36/36`), and the 96-decision calibration follow-up where tuning cosine cutoffs jumped retrieval from `1/24 (4.2%)` to `17/24 (70.8%)` while tuning the learned head on 12 prompts overfit (`20/24` down to `16/24`). Ships alongside a picture-first **[Visual Beginner Guide & Interactive Simulator](morrow/visual-guide.html)**, an **[Interactive Workflow Map](morrow/map.html)** built with Archify, two SVG mechanism diagrams, and downloadable JSON (`morrow/diagnostic.json`).

## 2026-09-25

### Updated

- **[Decision models](decision-models/)** — sharpened the opening and the distinction between label disagreement and model misunderstanding; reduced repeated qualifications, collapsed kernel details into an expandable note, and added a concrete proposed workflow explaining when Kev is worth investigating. Measurements and evidence assets unchanged. GitHub Copilot and Hermes Agent credits retained.

### Published

- **[Not every agent step needs a generated answer](decision-models/)** — an illustrated decision-model study separating TypeSafe's hosted Jev from Jared Palmer's open-source Kev. Includes the 60-passage synthetic diagnostic, recorded label matches, the conditional-action example, post-hoc deferral analysis, and the source-backed cold-start explanation. Three mechanism illustrations plus benchmark, deferral, and timing infographics; mobile layouts and automatic light/dark styling. The downloadable data preserves all 240 recorded decisions without request credentials or infrastructure identifiers. No hosted Jev quality claim or new inference run.

## 2026-09-02

### Published

- **[Connecting your Azure subscription to GitHub](github-azure-billing/)** — a plain-language how-to for an org or enterprise owner linking metered GitHub billing to their own Azure subscription. Grounded in GitHub's published billing docs (including the raw reusable snippets, so the UI strings are verbatim). Covers the exact click path, the SPV app tenant-consent wall that stops most first attempts, the calendar-month/two-billing-dates reality, prepaid not being available, cost centers and the 1,000 limit, the trial that ends the moment you connect, and the five things to set up afterwards — including the stop-usage checkbox that separates a control from a notification. Includes four light-theme SVG reproductions of the documented screens.

## 2026-07-13

### Published

- **[How GitHub Copilot cost centers actually work](ghcp-cost-centers/)** — a field guide to GitHub Copilot's usage-based billing and cost centers, verified against the REST API and changelog rather than the marketing. Covers the shared credit pool, why a cost-center cap is a fence and not a reservation (and the two real ways to give a group more capacity), the four budget controls and their precedence, the verified REST setup, and the one place the official material is still behind — included-usage caps being API-only. Closes with an architecture note for automating against the point-in-time usage report: own your own time series.

## 2026-06-27

### Published

- **[groundedwork: retrieval that knows when it doesn't know](groundedwork/)** — launch piece for my open-source tool (github.com/idanshimon/groundedwork): a tiny, dependency-free BM25 retrieval layer with a relevance floor that abstains instead of hallucinating, in Python and TypeScript. A measured 99.2% token reduction, opt-in hybrid embeddings that double paraphrase recall, and a live in-browser demo running the real engine. MIT.

## 2026-06-18

### Published

- **[ContextForge: how to give a coding agent a codebase without drowning it in tokens](contextforge/)** — a companion to the workingset study, about a different engineer's open-source SDK (github.com/Betanu701/ContextForge) optimized for code rather than markdown. Written from a read of the actual source and a local run of the 115-test suite. Covers the SQLite knowledge tree, the BM25 per-query working set, the code-generation path that compacts each finished file to its signatures (verified: a 202-token file body to 77 tokens), the KV-cache permanent-context layer with the honest self-hosting caveat, and the real 15-turn benchmark (ContextForge vs Azure AI Foundry Agent: 13.4× fewer tokens, 8× faster, 75.0% vs 64.7% quality, including the 5 of 15 turns the Foundry Agent won). Cross-linked both ways with the workingset article.

## 2026-06-17

### Published

- **[I shipped a tool with 34× token reduction. Then the benchmark told me it wasn't enough.](workingset/)** — workingset launch article. A multi-run behavioral study of seven frontier models on a 1,681-token brief. Three of them passed the first run; one of those three only passes two times in three. Covers the architecture, the benchmark methodology, the abstention-probability finding, the verbatim trap-question evidence, the cost savings ($4,759 per 1,000 agent loads at public list prices), and a practical adoption guide.
  - Companion: [Interactive benchmark dashboard](workingset/dashboard.html) — all 432 trials, the per-model stability heatmap, latency profile, and cost table with $/1K and $/1M projections.
  - Companion: [LLM context glossary](workingset/glossary.html) — terminology reference for readers new to context engineering.
  - Companion: [Integration guide](workingset/integration-guide.html) — practical playbook for developers building agents with custom contexts.

### Infrastructure

- Repository created at https://github.com/idanshimon/idanshimon.github.io
- GitHub Pages enabled from `main` branch root
- License: CC-BY 4.0 for writing, MIT for code snippets
- No analytics, no trackers, no JavaScript dependencies

## How releases work

Each article ships in its own folder (e.g., `workingset/`) so URLs stay clean and content can be linked permanently. The folder's `index.html` is the article; sibling HTMLs are companions (dashboards, glossaries, guides).

Once published, an article's URL is treated as permanent. Substantive corrections are noted inline in the article (with a date). Stylistic or typographic fixes are made without note.
