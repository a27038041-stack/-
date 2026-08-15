# Workflow Backbone & Self-Check Gate

`run_workflow(brief)` is the canonical procedural backbone this skill
executes for every request. `SKILL.md` unfolds it inline as Steps 2-6 so
the entry point stays readable in a single pass; this file is the formal
reference version, plus the full detail on the Step 6 self-check gate that
SKILL.md only summarizes.

## The Backbone, Formally

```
run_workflow(brief):
    industry, bundle       = match_industry + load_industry_bundle      # references/industry-style-rules.md
    bundle                 = apply_brand_kit_overrides(bundle, brief)   # references/industry-style-rules.md
    classified_assets      = classify(brief.visual_assets)              # references/composition-patterns.md
    composition             = select_composition_pattern(...)            # references/composition-patterns.md
    color_strategy          = pick_color_strategy(...)                   # references/color-and-cta-strategy.md
    cta_strategy            = pick_cta_strategy(...)                     # references/color-and-cta-strategy.md
    apply_objective_rules(creative, brief.ad_objective)                  # references/ad-objective-rules.md
    validate_color_scheme(color_strategy.primary, industry)              # references/color-and-cta-strategy.md
    variant[] = multi_platform_fanout(brief, brief.platforms)            # references/multi-platform-output.md
    for field in required_fields not provided and deferred:
        use DEFAULTS[field]                                              # references/failures-defaults-output.md
    for each variant:
        gate_result = self_check(variant)                                # this file, below
        if gate_result.pass: emit variant
    return variant[], self_check_score
```

Every named call has a matching definition in the reference module named in
the comment. This file's job is the last stage: `self_check`.

## The Self-Check Gate (Step 6)

Run this on every variant before it's eligible to ship. It is not a single
check — it's an ordered sequence, and a failure at any point means the
variant gets revised and re-run through the *entire* sequence again (a fix
for one check can reintroduce a failure in an earlier one, e.g. shortening
text to fix a char-limit finding can move a CTA out of its safe-zone
placement).

```
for each variant:
    findings = enforce_constraints(format, output_text, prompt_text, user_copy)
    # references/hard-constraints.md §5 — dimensions, safe zones, text
    # overlay, char limits, banned words, Required Positive Instruction,
    # brand/copy fidelity
    if findings:
        revise prompt and regenerate
        continue

    apply_objective_rules(variant, ad_objective)      # Check 10 — references/ad-objective-rules.md
    validate_tiktok_native_aesthetic(variant)         # Check 7 — references/platform-style-profiles.md (tiktok only)
    validate_color_scheme(dominant_colors, industry)  # Check 6 — references/color-and-cta-strategy.md

    if all pass: emit variant
```

## `self_check_score` Output Block

Every emitted variant carries a score block recording what passed, so the
user (and any downstream automation) can see the gate actually ran rather
than trusting an unstated "looks good":

```yaml
self_check_score:
  dimension_check: pass
  safe_zone_check: pass
  text_overlay_check: pass
  char_limit_check: pass
  banned_words_check: pass
  brand_fidelity_check: pass
  industry_color_check: pass       # Check 6
  platform_tone_check: pass        # Check 7 — "n/a" when platform != tiktok
  objective_check: pass            # Check 10
  overall: pass
  notes: []                        # any near-miss worth flagging to the user even though it passed
```

`overall` is `pass` only if every individual check is `pass` (or `n/a`).
`notes` is for judgment calls that passed but are worth surfacing — e.g. a
variant that cleared the char limit by a single character, or a color
choice that's technically within the industry palette but unusually bold
for the category. This keeps the self-check honest: a gate that only ever
reports binary pass/fail hides the borderline cases a human reviewer would
actually want to know about.

See `references/failures-defaults-output.md` for what happens when a
variant keeps failing the same check after revision (the retry/escalation
policy), and for the full output schema this score block is embedded in.
