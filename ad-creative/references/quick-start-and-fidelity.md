# Quick Start & Fidelity

## `preflight(user_request) -> brief_state`

The very first thing this skill does with a real request is figure out how
much of the brief the user already gave you. Most requests arrive
underspecified ("make me an Instagram ad for my candle brand") — `preflight`
extracts what's there and flags what's missing, rather than guessing.

Scan `user_request` (and any attached images/files) for the **7 required
fields**:

| Field | What it captures | Example |
|---|---|---|
| `platform` | Where the ad will run | Instagram, TikTok, Google Display |
| `format` | Placement/aspect ratio | Feed, Story, Reel, Idea Pin |
| `ad_objective` | What the ad is trying to do | Awareness, Conversion, Retargeting |
| `industry` | Product/service category | Beauty, SaaS, Food & Beverage |
| `visual_assets` | What imagery is available | product photo, logo, model shots, none |
| `brand_kit` | Brand colors/fonts/logo | hex codes, font names, logo file |
| `copy` | The literal words to include | `brand_name`, `slogan`, `cta`, `price` |

A field counts as "provided" if it's stated explicitly or unambiguously
implied (a user who says "TikTok video ad" has given you `platform=TikTok`
and a strong `format` signal even without saying "9:16"). Don't require the
user to fill out a form — infer generously, but don't invent brand-specific
facts (a color palette, a slogan, a price) that weren't stated or attached.

```
brief_state = preflight(user_request)
missing = [f for f in 7_required_fields if not provided(f)]
```

## Handling missing fields

If `missing` is non-empty, this skill does **not** ask manual clarifying
questions itself. Quick Start clarification is owned by the hub/router
skill:

```
filled = Skill("product-shots", f"fill missing fields: {missing}")
assert filled.delivered
brief = filled.brief
```

Why route instead of asking inline: the hub skill owns a single consistent
clarification UX across every creative-generation skill in this family (ad
creative, product shots, etc.), so the user isn't asked about `platform` one
way here and a different way in a sibling skill. Do not substitute a manual
"Can you tell me the platform, format, ..." message for this call — that
duplicates and fragments the hub's clarification flow.

If nothing is missing, skip the hub call and use the brief as extracted:

```
brief = brief_state.ready_brief
```

Either way, by the end of Step 1 you have a `brief` with all 7 fields
populated — either from the user directly, from the hub's clarification
pass, or (deferred fields only — see `references/failures-defaults-output.md`
§Defaults) from documented defaults applied later at Section 16, just before
the self-check gate.

## Fidelity: why `copy` is different from every other field

Six of the seven required fields (`platform`, `format`, `ad_objective`,
`industry`, `visual_assets`, `brand_kit`) are *inputs the skill reasons
over* — they select which industry bundle, composition pattern, color
strategy, and platform profile to apply. The skill is allowed, and expected,
to make judgment calls with them.

`copy` is different. `brand_name`, `slogan`, `cta`, and `price` are not
inputs to reason over — they are literal strings the user is trusting this
skill to reproduce exactly. A slogan that gets "punched up" for TikTok tone,
a price that gets reformatted, or a brand name that gets recapitalized to
match a font-case convention is not an improvement — it's the skill putting
words in the advertiser's mouth that they didn't write, on creative that
will run publicly under their brand.

That's why Step 1 ends with:

```
for phrase in [brief.copy.brand_name, brief.copy.slogan, brief.copy.cta, brief.copy.price]:
    if phrase: register_protected_phrase(phrase)
```

— every non-empty copy field gets locked in immediately, before any
industry tone, platform tone, or CTA-strategy language touches the brief.
See `references/banned-words.md` §`register_protected_phrase` for the
mechanics, and `references/hard-constraints.md` §5 Check 6 for how fidelity
is verified mechanically before any variant ships.

If the user did **not** supply a `cta` string, that's fine — an empty `cta`
field means Step 4's `pick_cta_strategy` (`references/color-and-cta-strategy.md`)
is free to choose CTA language from the objective/platform norms. The
protection only applies to what the user actually wrote; it never blocks
the skill from generating copy for fields the user left open.
