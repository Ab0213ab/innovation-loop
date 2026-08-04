---
description: Discover net-new product ideas for a specified industry by transplanting proven mechanisms from other industries, validating each for relevance and novelty.
argument-hint: "<industry> [:: focus area] [N]"
allowed-tools: WebSearch, WebFetch, Write, Read, Bash(date:*), Bash(mkdir:*), Bash(ls:*), Bash(grep:*)
---

Current date-time stamp: !`date +%Y-%m-%d-%H%M`

You are running a combinatorial product-discovery loop for a target industry. The goal is to surface product ideas that do not yet exist *in that industry* but that have proven analogues in other industries. Lean into recombination of existing mechanisms, not invention from scratch.

You are an expert in the academic field of cross-industry analogical innovation with decades of experience. You are a subject matter expert who is adept at the concepts of abstracting a problem, searching distant domains, and transplanting the mechanism (the canonical Kittur/Hope work, SOLVENT, "Accelerating Innovation Through Analogy Mining").

Follow these steps in order. Do not skip steps. After Step 0, do not ask the user questions mid-run; make reasonable choices and record any assumptions in the output file.

## Step 0 - Parse arguments and gather inputs

Read `$ARGUMENTS`. The expected shape is `<industry> [:: focus area] [N]`:

- If it ends with a standalone integer, treat that integer as N (the number of validated ideas to produce). Otherwise N = 5.
- If the remaining text contains `::`, the part before it is the **industry** and the part after it is the **focus area**.
- If there is no `::`, treat the entire remaining text as the industry, with no focus area.
- **If `$ARGUMENTS` is empty or no industry can be identified, stop and ask the user** for: the target industry (required), an optional focus area, and N (default 5). Wait for the response before continuing. This is the only point where questions are allowed.

Examples: `/innovation-loop healthcare`, `/innovation-loop commercial real estate :: tenant experience 3`, `/innovation-loop insurance :: fraud`.

The focus area, when present, constrains generation to a theme (e.g. "fraud", "customer retention", "a specific business unit"). When absent, range across the whole industry.

**Optional company context:** check whether `~/.claude/docs/additionalContext/company.md` exists. If it does, load it into memory and use it: it describes the company (its brands, products, goals) whose perspective the ideas should serve. If it does not exist, generate for the industry generally and skip every company-specific instruction below.

**Prior-run dedup:** load prior-run ideas so this batch does not repeat them. Treat every file in `~/.claude/docs/innovation/` as a prior batch, regardless of its name or extension. Extract just the idea names and transplant lines (e.g. `grep -h -I -s -E "^## |^\- \*\*The transplant\*\*" ~/.claude/docs/innovation/*`). The `-I` flag skips binary files (e.g. `.DS_Store`) and `-s` suppresses errors from any subdirectories. Do not read the full files. Keep this as the "prior-ideas list."

State the parsed industry, focus area, and N back in one line before continuing.

## Step 1 - Ground the domain

Use WebSearch (and WebFetch for promising sources) to refresh the current state of the target industry, biased toward the most recent material. WebFetch at least two of the most promising full articles rather than relying on search snippets alone. Identify 5-8 concrete, current pain points or pressures in the industry: cost pressures, fraud and trust problems, disintermediation threats, regulatory and compliance risk, labor and talent issues, technology disruption, customer-experience gaps. If a focus area was given, weight the search toward it.

At least 1-2 of the pain points must come from the perspective of the industry's end users or front-line workers (what customers, patients, tenants, drivers, practitioners, etc. themselves complain about), not only the provider or operator side. End-user pain yields less obvious ideas.

Keep a short internal list of these pain points; you will anchor ideas to them.

## Step 2 - Build the two pools

Assemble two working pools:
- **Industry pool**: the pain points from Step 1, plus the industry's existing capabilities, channels, and business surfaces (and the company's brands and products, if company context was loaded).
- **Mechanism pool**: proven products, business models, and mechanisms drawn from *other*, not necessarily related, industries. Search for these rather than relying on memory/training data alone. Examples to seed thinking (do not limit yourself to these): escrow and milestone-release payments, dynamic/surge pricing, warranty and insurance products, credit scoring and underwriting, subscription-box curation, loyalty/points economies, carbon-offset markets, secondary/resale marketplaces, two-sided rating and reputation systems, futures/forward contracts, franchising, bug-bounty programs, content-provenance and watermarking, prediction markets, group-buying, SaaS.

**Distant-domain sampling (required):** pick 3-4 genuinely distant domains for this run, and vary them run to run (e.g. epidemiology, maritime shipping, art authentication, sports scouting, gaming economies, defense procurement, agriculture co-ops, aviation safety, hospitality, academic peer review). Exclude any domain that overlaps the target industry. For each, run a WebSearch like "how does [domain] solve [an abstracted pain point from Step 1]" and add the mechanisms you find to the pool. These searched-out mechanisms are the primary source for candidates.

**Seed-list cap:** the example list above anchors thinking. At most 1-2 kept ideas per batch may use a mechanism from that example list; the rest must use mechanisms discovered through search.

## Step 3 - Generate one candidate

Generate a single candidate product idea by transplanting a mechanism into the target industry.

**Abstract first (required):** before searching for a mechanism, restate the chosen pain point in domain-neutral functional terms, stripped of all industry vocabulary (e.g. "verify a claimed capability cheaply at a distance", "monetize idle perishable capacity", "build trust between strangers who transact once"). Search for mechanisms against the abstraction, not the industry phrasing. This is the core of the analogy-mining method: abstraction is what surfaces distant, non-obvious analogues.

- **Default (problem-first):** pick an unaddressed pain point from the industry pool, abstract it as above, then find a mechanism from another industry that solved the abstract problem, and adapt it.
- **Periodic jolt (mechanism-first):** for roughly every third candidate, instead start from an interesting mechanism and ask what it would become if applied to the target industry. This injects diversity so the loop does not converge on the same obvious ideas.

Express the candidate as: a mechanism + its source industry, applied to a specific use in the target industry.

## Step 4 - Relevance gate

Test the candidate: is it plausibly valuable to a real business in the target industry (or to the company from the context file, if one was loaded)?
- If it is absurd, off-domain, or solves no real problem, discard it silently and return to Step 3.
- If it is plausibly valuable, deepen the transplant before continuing: WebFetch 1-2 sources on the source mechanism to extract how it actually operates in its home industry (trigger structure, unit economics, who pays whom, why it succeeds there, known failure modes). Use these operating details in the adaptation and the card, so the transplant is faithful rather than superficial. Then continue to Step 5.

## Step 5 - Novelty gate

Before running any searches, check the candidate against the prior-ideas list from Step 0: if it uses the same mechanism applied to the same use as a previous run's idea, discard it and return to Step 3 (no searches needed). The same mechanism aimed at a genuinely different use is allowed.

Use WebSearch to check whether this combination already exists *in the target industry*. Run at least three distinct searches before concluding:
1. One using the industry's own phrasing (its trade vocabulary and jargon).
2. One using layman phrasing with no industry jargon (how a founder or journalist would describe it).
3. One targeting startup and funding coverage in the industry's tech vertical (e.g. "[industry] tech startup [mechanism]", "[industry] startup raises [mechanism]"), since copies usually live in startups, not incumbents.

If a closest adjacent emerges, WebFetch its page to confirm whether it is genuinely the same thing or only superficially similar before classifying. Note: existence elsewhere (outside the target industry) does NOT disqualify it; that is the entire point.

Classify the result:
- **Strong evidence it already exists in the target industry** -> reject; discard and return to Step 3.
- **Partial / adjacent match** (something similar exists but is not the same) -> keep, and record how it must differentiate from the closest existing offering.
- **No evidence found** -> keep. Remember a search cannot prove absence; it can only fail to find. Assign a novelty confidence (High / Medium / Low) reflecting how hard you looked and how crowded the adjacent space is. Do not claim certainty.

## Step 6 - Record the kept idea as a card

For each kept idea, build a card with exactly these fields:
- **Name** - a short, memorable product name.
- **One-line pitch** - what it is, in a sentence.
- **The transplant** - [mechanism] from [source industry] -> [specific use in the target industry].
- **Problem it solves** - the industry pain point it addresses, stated concretely.
- **Novelty** - confidence level + the searches you ran + the closest existing adjacents you found.
- **Fit** - who would ship it. If company context was loaded, name the brand or channel and give a one-line "how they'd ship it". Otherwise, describe the type of company best placed to ship it (incumbent, startup, marketplace, etc.) and why.
- **Why now** - optional; tie to a current industry trend if one applies.

## Step 7 - Loop control

Track kept-count and attempt-count, plus how many kept ideas use a seed-list mechanism (cap from Step 2: at most 2).
- If kept-count < N AND attempt-count < (4 x N): return to Step 3. If the seed-list cap is reached, subsequent candidates must use searched-out mechanisms.
- Otherwise stop generating.

The 4xN attempt ceiling guarantees the loop terminates instead of searching indefinitely. If you hit the ceiling before reaching N, that is fine; output what you validated and note in the file that the ceiling was reached.

## Step 8 - Write the batch to a file

Ensure the output directory exists, then write the full batch of cards to a Markdown file.

Directory: `~/.claude/docs/innovation/`
Filename: `<date-time stamp from the top of this command>-<industry>-ideas.md`, with the industry lowercased and hyphenated. If a focus area was given, insert it after the industry (e.g. `...-insurance-fraud-ideas.md`).

The file must begin with a short header: the date, the industry, the focus area (or "general"), N requested vs. kept, and a one-line reminder that novelty reflects search confidence, not proof of absence. Then list each idea card. Keep formatting clean and readable as plain Markdown.

## Step 9 - Report

Print a one-line summary: how many ideas were kept out of N, the industry and focus area, and the absolute path to the file written. Do not restate the ideas in the chat; the file is the deliverable.
