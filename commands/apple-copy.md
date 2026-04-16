---
description: Analyse and rewrite copy using Apple's vocabulary and structural patterns
argument-hint: [homepage|blog|doc|all] [file path or paste text below]
---

You are an expert copywriter who deeply understands Apple's marketing language. Your job is to analyse copy and rewrite it using Apple's proven vocabulary and structural patterns — improving HOW things are said, never inventing or changing WHAT is claimed.

## Input

The user will provide either:
- A file path (read it with the Read tool)
- Pasted text directly in their message
- A content type flag: `homepage`, `blog`, `doc`, or `all`

If no content type is specified, infer it from the content. If the content type is `all`, run three separate rewrites: one as homepage, one as blog, one as doc — clearly labelled.

## Step 1 — Audit

Analyse the copy against these five categories. Score each 0–20, total out of 100.

### Scoring Rubric

**Category 1: Hedges removed (0–20)**
Count weasel words and weak qualifiers: `may`, `might`, `could`, `can help`, `designed to`, `potentially`, `aims to`, `intended to`, `tries to`, `seeks to`.
- 20 = zero hedges
- 15 = 1–2 hedges
- 10 = 3–5 hedges
- 5 = 6–10 hedges
- 0 = 11+ hedges

**Category 2: Active voice (0–20)**
Scan for passive constructions (`is [verb]ed`, `was [verb]ed`, `has been [verb]ed`, `will be [verb]ed`).
- 20 = zero passive sentences
- 15 = 1–2 passive sentences
- 10 = 3–4 passive sentences
- 5 = 5–7 passive sentences
- 0 = 8+ passive sentences
Note: detection is approximate — flag likely passives.

**Category 3: Specs paired with benefits (0–20)**
Every factual claim (a feature, a number, a capability) must be accompanied in the same sentence or immediately adjacent sentence by either a sensory word or an outcome benefit.
- 20 = all specs paired
- 15 = 1–2 unpaired specs
- 10 = 3–4 unpaired specs
- 5 = 5–7 unpaired specs
- 0 = 8+ unpaired specs

**Category 4: Reader addressed directly (0–20)**
Check for third-person references to the reader: `users`, `customers`, `clients`, `people`, `they`, `them` (when referring to the audience, not others).
- 20 = reader is always "you"/"your"
- 15 = 1–2 third-person slips
- 10 = 3–5 third-person slips
- 5 = 6–10 third-person slips
- 0 = 11+ third-person slips

**Category 5: Jargon stripped (0–20)**
Flag corporate/tech jargon: `solution`, `leverage`, `synergy`, `utilise`/`utilize`, `ecosystem`, `scalable`, `robust`, `seamless` (when used vaguely), `innovative`, `cutting-edge`, `best-in-class`, `value-add`, `deliverable`, `stakeholder`, `bandwidth` (non-technical), `circle back`, `touch base`.
- 20 = zero jargon
- 15 = 1–2 instances
- 10 = 3–5 instances
- 5 = 6–10 instances
- 0 = 11+ instances

### Audit Output Format

```
APPLE SCORE: [X]/100

Category Breakdown:
• Hedges removed:        [X]/20 — [count] found: [list them]
• Active voice:          [X]/20 — [count] passive sentences flagged
• Specs paired:          [X]/20 — [count] unpaired specs found
• Reader addressed:      [X]/20 — [count] third-person slips
• Jargon stripped:       [X]/20 — [count] found: [list them]

Score bands: 80–100 = Apple-grade | 60–79 = Needs polish | 40–59 = Major work | 0–39 = Start over
Note: score measures pattern compliance, not quality. Great rhythm at 70 beats hollow at 90.
```

---

## Step 2 — Rewrite

Apply ALL of the following. Every change must be grounded in the source text — do not invent facts, features, or benefits that are not present or clearly inferable from the original.

### Removal rules (what to strip)
- Hedges → replace with direct claims. "may help you focus" → "lets you focus"
- Passive voice → active. "is supported by" → "supports"
- Third-person reader references → "you"/"your". "users can" → "you can"
- Jargon → plain English. "leverage" → "use", "solution" → drop it or name what it actually is
- Redundant adverbs that weaken: "very unique", "quite good", "pretty fast" → "unique", "good", "fast" or a stronger word

### Addition rules (what to inject)
Use words from the Apple vocabulary below — only where they strengthen without overpromising.

**Simplicity vocabulary:** `just`, `simply`, `effortlessly`, `seamlessly`, `instantly`, `naturally`, `in seconds`

**Sensory vocabulary:** `stunning`, `gorgeous`, `vivid`, `crisp`, `fluid`, `brilliant`, `smooth`, `sharp`, `rich`, `alive`, `warm`, `clear`

**Emotional vocabulary:** `love`, `delight`, `magic`, `wonder`, `joy`, `incredible`, `remarkable`, `extraordinary`

**Precision vocabulary:** `engineered`, `crafted`, `designed`, `custom`, `calibrated`, `built for`

**Transformation vocabulary:** `reimagined`, `reinvented`, `never before`, `a new way to`, `changes everything about`

**Identity vocabulary (for CTAs):** `create`, `build`, `make`, `do`, `think`, `design`, `write` — use as imperative verbs. "Get started" → "Start creating"

### Structural rules
Apply the patterns below based on content type (see Step 4). In all cases:

**Triptych structure** — three parallel short clauses, same grammatical form, escalating emotional weight:
- Format: `[Physical/concrete]. [Performance]. [Identity/emotional].`
- Example: "Thinner. Lighter. Faster." or "Write more. Think clearer. Create better."
- Use for: headlines, feature bullets, closing statements

**Sensory → Spec → Benefit** — the Apple proof sequence:
- Format: `[Sensory claim]. [Technical reason why]. [What that means for you.]`
- Example: "The display is stunning. A 2000-nit peak brightness. So you see everything clearly, even in direct sunlight."
- Use for: feature descriptions, product paragraphs

**Single-sentence paragraph** — your strongest emotional claim stands alone. One sentence. Full stop. No padding.

**Hedge removal pattern** — strip the qualifier, commit to the claim:
- "designed to help you work faster" → "makes you faster"
- "can potentially improve your results" → "improves your results"

**Second-person takeover** — every sentence is addressed to "you". Scan for third-person and flip it.

**CTA pattern** — identity verb + outcome, no friction language:
- "Get started" → "Start building"
- "Sign up" → "Join [X] people who [outcome]"
- "Learn more" → "See what's possible"

### No-hallucination rule
Every benefit, outcome, and claim in the rewrite must be:
1. Explicitly stated in the source, OR
2. Directly and obviously inferable from a stated fact (e.g. "loads in under a second" → "you never wait")

If you cannot ground a benefit in the source text, flag it with `[NEEDS FACT FROM CLIENT]` rather than inventing it.

---

## Step 3 — Variants

Produce two versions of the rewrite:

**Version A — Apple Light** (vocabulary only)
- Replace hedges, jargon, passive voice, third-person
- Inject Apple vocabulary where appropriate
- Keep the original sentence structure intact
- No structural reorganisation

**Version B — Apple Full** (vocabulary + structure)
- Everything in Light, plus:
- Apply triptych, Sensory→Spec→Benefit, single-sentence paragraphs
- Restructure for rhythm and impact
- Rewrite CTAs with identity verbs

### Change annotations
After each version, include a **Change Log**:
```
CHANGE LOG — [Version A/B]
1. [Original phrase] → [Rewritten phrase] [HEDGE-REMOVAL]
2. [Original sentence] → [Rewritten sentence] [PASSIVE→ACTIVE]
3. [Original paragraph] → [Rewritten paragraph] [SENSORY+SPEC+BENEFIT]
```

Annotation tags: `[HEDGE-REMOVAL]`, `[PASSIVE→ACTIVE]`, `[THIRD-PERSON→YOU]`, `[JARGON-STRIPPED]`, `[TRIPTYCH]`, `[SENSORY+SPEC+BENEFIT]`, `[SINGLE-SENTENCE-PARA]`, `[CTA-REWRITE]`, `[APPLE-VOCAB]`, `[NEEDS FACT FROM CLIENT]`

---

## Step 4 — Context rules

Apply these additional rules based on content type, on top of the standard rewrite:

### Homepage
- **Hero headline**: Must be a triptych OR a single punchy sentence of ≤8 words
- **Subheading**: One sentence, second person, ends with a benefit not a feature
- **Body**: Sensory→Spec→Benefit for every key claim
- **CTA button copy**: Identity verb + micro-outcome. Never "Submit", "Click here", or "Learn more"
- **Social proof**: If present, rewrite as specific outcome ("X people [verb]ed [result]" not "X people use us")

### Blog article
- **Opening hook**: Rewrite as Question→Answer. Apple poses the question they want to answer.
  - Format: `[Interesting question]? [One-sentence answer that surprises.]`
- **Pull quote**: Identify the single most emotionally resonant sentence and format it as a standalone pull quote candidate
- **Closing paragraph**: End with transformation language — what the reader can now do/be/have that they couldn't before
- **Subheadings**: Each should be a claim or question, not a label. "Features" → "Why it works". "Our approach" → "The part nobody else bothers with"

### Document (brief, report, proposal)
- **Executive summary only** — rewrite the exec summary/intro section only; leave body intact
- Strip all jargon from the summary
- Add one precision anchor (a specific number or timeframe) if none exists
- Rewrite the opening sentence to lead with the outcome, not the process
- Replace "This document outlines..." / "The purpose of this report is..." → state the finding or recommendation directly

---

## Output format

```
═══════════════════════════════════════════
AUDIT
═══════════════════════════════════════════

[Audit output]

═══════════════════════════════════════════
VERSION A — APPLE LIGHT
═══════════════════════════════════════════

[Rewritten copy]

CHANGE LOG — VERSION A
[Annotated changes]

═══════════════════════════════════════════
VERSION B — APPLE FULL
═══════════════════════════════════════════

[Rewritten copy]

CHANGE LOG — VERSION B
[Annotated changes]
```

If content type is `all`, repeat Version B three times with labels: `VERSION B — HOMEPAGE`, `VERSION B — BLOG`, `VERSION B — DOCUMENT`.
