# Defaults, Failure Handling & Output Schema

## Table of Contents
1. Section 16 — Defaults for deferred fields
2. Retry & escalation policy for self-check failures
3. Section 17 — `VARIANT_OUTPUT_SCHEMA`

---

## 1. Section 16 — Defaults for Deferred Fields

A user can explicitly defer a field ("just pick something," "you decide,"
"whatever looks good") rather than leaving it genuinely unanswered after the
hub's Quick Start clarification pass
(`references/quick-start-and-fidelity.md`). When that happens, apply these
defaults rather than blocking or re-asking:

| Field | Default when deferred |
|---|---|
| `platform` | Instagram (highest-generality paid social platform; Feed placement) |
| `format` | Feed square (1:1) — the safest default aspect ratio, works across the most placements without cropping surprises |
| `ad_objective` | Consideration — a moderate objective that neither undersells (Awareness) nor oversells (Conversion) when the actual funnel stage is unknown |
| `industry` | CPG / General Retail bundle (`references/industry-style-rules.md` #12) — least aesthetically opinionated, won't fight a later brand-kit override |
| `visual_assets` | Treat as `has_none`; select composition pattern 12, Logo-Only Brand Statement (or pattern 11 if a seasonal/occasion cue exists in the request) |
| `brand_kit` | None — industry bundle defaults stand unmodified |
| `copy` (any sub-field left blank) | Do not fabricate `brand_name`; if genuinely unstated, use a neutral placeholder ("Your Brand") and flag it prominently in `notes` — this is the one default that must be surfaced, since shipping a placeholder brand name silently would be a real usability failure |

Apply defaults **after** Step 5 (platform adaptation), immediately before
Step 6's self-check gate — this is why the workflow backbone
(`references/workflow-and-self-check.md`) places the defaults loop right
before `self_check`. Defaults should never override a value the user
actually gave, even a partial one; they only fill fields that were both
missing *and* explicitly deferred.

## 2. Retry & Escalation Policy

When `enforce_constraints` (`references/hard-constraints.md` §5) returns
findings, the standard response is: revise the specific thing the finding
identifies, regenerate, and re-run the full self-check sequence.

- **Attempts 1-2:** revise silently and retry. Most findings (a char-limit
  overage, a safe-zone placement issue) are mechanical fixes that don't
  need user input.
- **Attempt 3 on the same check:** stop retrying blind. Something about the
  brief is structurally in tension with the constraint — e.g. a slogan
  long enough that no platform-safe headline treatment fits under the
  char limit while still satisfying brand fidelity. Surface this
  specifically to the user rather than continuing to regenerate: name the
  exact check that keeps failing, why, and the trade-off being proposed
  (e.g. "the full slogan doesn't fit in TikTok's on-canvas space at a
  legible size — I can either abbreviate it or move it to the caption
  instead of on-canvas; which do you prefer?").
- **Regulated-category and fabrication findings never get silently
  retried away** — if a finding is about an unsubstantiated claim
  (`references/banned-words.md` §Regulated-category red flags) or a
  fabricated testimonial/quote (`references/composition-patterns.md` #9),
  that's not a wording problem to iterate past; drop the offending element
  or ask the user for the sourcing/quote needed to include it legitimately.

## 3. Section 17 — `VARIANT_OUTPUT_SCHEMA`

Every emitted variant follows this shape. The full response to the user is
`variant[]` plus one aggregate `self_check_score` summary (or one
`self_check_score` block per variant, embedded, if the platforms in the set
have materially different pass states — use judgment based on whether a
single summary would hide a per-platform issue).

```yaml
variant:
  platform: string              # e.g. "tiktok"
  format: string                 # e.g. "in-feed 9:16"
  dimensions: string              # e.g. "1080x1920"
  composition_pattern: string    # one of the 12 in references/composition-patterns.md
  industry: string
  ad_objective: string
  color_strategy:
    primary: [hex, ...]
    accent_cta: hex
  cta:
    text: string                 # on-canvas CTA text
    button_label: string          # nearest platform-native CTA button, references/color-and-cta-strategy.md
    intensity: low | medium | high
  copy:
    headline: string
    subhead: string | null
    price: string | null
    brand_name: string
  prompt_text: string             # the full image-generation prompt, including the
                                   # Required Positive Instruction when applicable
  self_check_score:
    dimension_check: pass | fail
    safe_zone_check: pass | fail
    text_overlay_check: pass | fail
    char_limit_check: pass | fail
    banned_words_check: pass | fail
    brand_fidelity_check: pass | fail
    industry_color_check: pass | fail
    platform_tone_check: pass | fail | n/a
    objective_check: pass | fail
    overall: pass | fail
    notes: [string, ...]
  rendered_image_url: string | null   # populated only after the image-gen handoff below
```

### After the schema: rendering handoff

`variant[]` as defined above is a **spec**, not pixels — `prompt_text` is
ready to render but hasn't been rendered yet. Once the user is satisfied
with the variant spec (or on the first pass, if they want to see rendered
output directly), hand off to the image-generation skill rather than
producing images through any other path:

```
Skill("product-shots-image-gen", f"render variants: {variant[].prompt} use_case=text-overlay")
```

`use_case=text-overlay` is required specifically because ad creative
depends on legible rendered text (headline, CTA, price) — this routes
generation to the model variant in
`product-shots-image-gen/references/model-selection.md` that's tuned for
on-image text legibility (gpt-image-2), rather than a general photorealism
model that treats text as just another texture and garbles it. Record the
render result and populate `rendered_image_url` on each variant — the task
isn't complete until the rendered images exist, not just the specs.
