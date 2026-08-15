---
name: ad-creative
description: Generates ad creative variants — image-ad prompts plus matching headline/subhead/CTA/price copy — for paid social and display platforms (Instagram, Facebook, TikTok, Pinterest, LinkedIn, Snapchat, Google Display, X). Handles platform dimensions and safe zones, industry and brand-kit style rules, composition pattern selection from available product/model/logo assets, color and CTA strategy, objective-specific info hierarchy (awareness vs. consideration vs. conversion vs. retargeting), and multi-platform fanout, then runs every variant through a hard-constraint self-check (character limits, banned words, safe-zone text placement, brand-name/slogan/CTA/price fidelity) before handing off to image rendering. Use this skill whenever the user asks for ad creative, ad variants, a product ad, a promo graphic with overlay text, a paid social ad, an ad set for a campaign, seasonal/sale creative, or wants to turn product photos into scroll-stopping ads for any platform — even if they just say "make me an ad for X" without naming a platform, format, or objective. Also trigger when the user is iterating on an existing ad ("make the CTA bigger," "try this in a TikTok format," "does this pass Meta's ad review").
---

# Ad Creative Generation

Generates `variant[]` + `self_check_score` for ad creative requests. This
file is the procedural backbone — read it start to finish before generating
anything, then dip into the referenced files as each step calls for them.
The reference files are where the actual domain knowledge lives (exact
pixel dimensions, banned-word lists, the 12 composition patterns, per-
platform tone); this file sequences them.

Why the sequencing matters: composition, color, and copy decisions made
before the hard constraints are pinned tend to get re-litigated later when
they turn out to violate a safe zone or char limit. Pin the constraints
first, decide creative direction inside them, and the self-check gate at
the end becomes a confirmation rather than a redesign.

## Step 0 — Pin Hard Constraints (before any creative decision)

Read in full and keep in working context for the entire request:
- `references/hard-constraints.md` — platform dimensions, safe zones, text
  overlay rules, ad copy character limits, and the `enforce_constraints()`
  gate function used at Step 6
- `references/banned-words.md` — prompt banned words and the Required
  Positive Instruction (Preserve Native Packaging Text)

Nothing downstream should require re-opening these files mid-flow — decide
composition and copy inside the boundaries these define, not the reverse.

## Step 1 — Platform + Objective (Quick Start: 7 required fields)

```
brief_state = preflight(user_request)   # references/quick-start-and-fidelity.md
missing = [f for f in 7_required_fields if not provided(f)]
if missing:
    filled = Skill("product-shots", f"fill missing fields: {missing}")
    assert filled.delivered
    brief = filled.brief
else:
    brief = brief_state.ready_brief
```

The 7 required fields are `platform`, `format`, `ad_objective`, `industry`,
`visual_assets`, `brand_kit`, and `copy` (brand_name / slogan / cta /
price) — see `references/quick-start-and-fidelity.md` for exactly what
counts as "provided" and how each field is used downstream.

Quick Start clarification for missing fields is owned by the hub/router
skill (`Skill("product-shots")`), not this skill — don't substitute manual
clarifying questions for that call; it keeps the clarification UX
consistent across the whole creative-generation family.

Immediately after the brief is complete, lock in the user's literal copy so
nothing downstream can paraphrase it away:

```
for phrase in [brief.copy.brand_name, brief.copy.slogan, brief.copy.cta, brief.copy.price]:
    if phrase: register_protected_phrase(phrase)   # references/banned-words.md
```

## Steps 2-6 — The Workflow Backbone

`run_workflow(brief)` (fully specified in
`references/workflow-and-self-check.md`) is the canonical version of what
follows. It's unfolded inline here so the sequence stays visible in one
place:

**Step 2 — Industry + Brand.** Match the industry, load its style bundle
(palette/composition/typography/CTA tone/forbidden list), and apply any
brand-kit overrides on top. → `references/industry-style-rules.md`

**Step 3 — Visual Asset Audit.** Classify what's actually available
(product photo, model photo, logo only, lifestyle scene, or nothing) —
this determines which composition patterns are even eligible before any
are selected. → `references/composition-patterns.md`

**Step 4 — Composition + Color (industry × objective cross-decision).**
Select a composition pattern from the 12 available, pick a color strategy
and a CTA strategy, apply the objective's info-hierarchy/intensity/density
rules, and validate the color scheme against the industry's forbidden
list. → `references/composition-patterns.md`,
`references/color-and-cta-strategy.md`, `references/ad-objective-rules.md`

**Step 5 — Platform Adaptation Layer.** For each target platform, inject
that platform's tone/production/text-style/cadence profile into the
prompt, then sanitize the prompt (filter banned words re-introduced by
tone injection, restore any protected phrase that drifted, inject the
Required Positive Instruction when packaging/label imagery is in play).
Run `multi_platform_fanout` to produce one variant per platform while
keeping brand identity, core message, and protected copy consistent across
the set. → `references/platform-style-profiles.md`,
`references/banned-words.md`, `references/multi-platform-output.md`

Immediately after fanout, fill any field the user explicitly deferred with
the documented defaults (never a field that's simply missing — only one
the user said "you decide" on). → `references/failures-defaults-output.md`
§Defaults

**Step 6 — Self-Check Gate (mandatory).** For each variant, run
`enforce_constraints(format, output_text, prompt_text, user_copy)`. Any
finding means revise the specific thing that failed and re-run the full
gate — don't emit a variant with open findings. Once constraints pass, run
the objective-drift check, the TikTok-native-aesthetic check (TikTok only),
and the industry-color check. A variant only emits once every check is
`pass` (or `n/a`). → `references/workflow-and-self-check.md`,
`references/hard-constraints.md` §5

If the same check keeps failing after two revision attempts, stop
retrying blind and surface the specific trade-off to the user instead —
see `references/failures-defaults-output.md` §Retry & Escalation Policy.

## Output Assembly

Emit `variant[]` plus `self_check_score`, following
`references/failures-defaults-output.md` §`VARIANT_OUTPUT_SCHEMA` exactly —
each variant carries its own prompt, copy, color/CTA strategy, and score
block. On follow-up requests from the user, iterate on the existing
variant(s) rather than restarting the whole workflow from Step 1, unless
the change touches one of the 7 required fields (e.g. switching platform
or objective), in which case re-run the steps that field affects.

## Rendering Handoff

A `variant[]` spec is not a finished ad — it's a validated prompt. Once the
user is satisfied (or immediately, if they want to see rendered output on
the first pass), hand off to image generation:

```
Skill("product-shots-image-gen", f"render variants: {variant[].prompt} use_case=text-overlay")
```

Do not substitute manual image-generation prompts or call an image model
directly — this handoff is required. `use_case=text-overlay` is required
specifically because ad copy (headlines, CTAs, price chips) has to render
legibly, which routes generation to the model tuned for on-image text
(see `product-shots-image-gen/references/model-selection.md`). Record the
render output and populate each variant's `rendered_image_url` — final
delivery to the user means rendered images, not just specs.

## Reference Files

| File | Load when |
|---|---|
| `references/hard-constraints.md` | Always, from Step 0 |
| `references/banned-words.md` | Always, from Step 0; re-consulted at Step 5 sanitize and Step 6 gate |
| `references/quick-start-and-fidelity.md` | Step 1, and any time copy fidelity is in question |
| `references/industry-style-rules.md` | Step 2 |
| `references/composition-patterns.md` | Step 3-4 |
| `references/color-and-cta-strategy.md` | Step 4 |
| `references/ad-objective-rules.md` | Step 4, re-checked at Step 6 |
| `references/platform-style-profiles.md` | Step 5, re-checked at Step 6 for TikTok |
| `references/multi-platform-output.md` | Step 5, whenever more than one platform is requested |
| `references/workflow-and-self-check.md` | Step 6, and as the canonical backbone reference |
| `references/failures-defaults-output.md` | Deferred-field defaults, retry/escalation, and the final output schema |
