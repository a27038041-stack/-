# Hard Constraints

These are the non-negotiable, mechanically-checkable rules for any ad creative
this skill produces. They exist because a beautiful ad that gets cropped by a
platform's UI, rejected by ad review, or truncated mid-sentence is not a
usable ad. Pin this file's contents in working context from Step 0 onward —
every later step (composition, copy, platform adaptation) has to fit inside
these boundaries, not the other way around.

Read this file in full before generating any prompt or copy. It is referenced
again at Step 6 (`enforce_constraints`), which re-validates everything here
against the actual output.

## Table of Contents
1. Platform Dimensions
2. Safe Zones
3. Text Overlay Rules
4. Ad Copy Character Limits
5. `enforce_constraints()` — the Step 6 gate function

---

## 1. Platform Dimensions

Generate the image at the exact pixel dimensions (or the exact aspect ratio,
at high enough resolution) for the target placement. Don't generate a square
image and assume a platform will crop it sensibly — the crop is rarely
centered on what matters.

| Platform | Placement | Aspect Ratio | Reference Size |
|---|---|---|---|
| Instagram | Feed | 1:1 (square) or 4:5 (portrait) | 1080×1080 / 1080×1350 |
| Instagram | Stories / Reels | 9:16 | 1080×1920 |
| Facebook | Feed | 1:1 or 4:5 | 1080×1080 / 1080×1350 |
| Facebook | Stories | 9:16 | 1080×1920 |
| Facebook | Right Column | 1:1 | 1080×1080 |
| TikTok | In-Feed | 9:16 | 1080×1920 |
| Pinterest | Standard Pin | 2:3 | 1000×1500 |
| Pinterest | Idea Pin | 9:16 | 1080×1920 |
| LinkedIn | Single Image | 1:1 or 1.91:1 | 1200×1200 / 1200×628 |
| Snapchat | Single Image / Story Ad | 9:16 | 1080×1920 |
| Google Display | Square | 1:1 | 1200×1200 |
| Google Display | Landscape | 1.91:1 | 1200×628 |
| Google Display | Skyscraper | 1:3 | 300×900 |
| X (Twitter) | Feed | 16:9 or 1:1 | 1200×675 / 1200×1200 |

If `platform` maps to more than one common placement (e.g. "Instagram" alone
is ambiguous between Feed and Stories), default to the **Feed square/portrait**
unless `ad_objective` or `format` implies a vertical, story-style placement
(see `references/failures-defaults-output.md` §Defaults for the exact
tie-break).

Vertical (9:16) formats are the highest-risk for safe-zone violations because
platform UI chrome eats the top and bottom of the frame — see §2.

## 2. Safe Zones

A "safe zone" is the region of the canvas guaranteed *not* to be covered by
platform UI (profile pic, caption, like/share icons, progress bar, mute
button, CTA sticker). Nothing essential — logo, headline, price, CTA text —
may be placed outside the safe zone. Decorative background elements can
bleed into unsafe zones; readable content cannot.

**Square / landscape formats (feed, display):** treat the outer 5% margin on
all sides as safe-zone buffer. UI chrome is minimal here (just the platform
frame around the image), so the main risk is text running to the physical
edge and getting clipped in some feed crops.

**Vertical 9:16 formats (Stories, Reels, TikTok, Snapchat, Idea Pins):** this
is where safe zones actually bite. Reserve:
- **Top 14%** — profile name/handle, following button, close (×) icon.
- **Bottom 20%** — caption text, CTA sticker/swipe-up bar, engagement icons
  (like/comment/share/bookmark), music/sound attribution.
- **Right-hand 12% strip** (TikTok specifically) — like/comment/share/profile
  icon column runs down the right edge.

Put your headline, logo, and CTA text inside the middle 66% vertical band.
Product hero imagery can extend closer to the edges since it isn't text that
needs to stay legible and unoccluded.

## 3. Text Overlay Rules

- **Hierarchy, max 3 tiers per variant:** headline (largest), one supporting
  line (subhead, price, or urgency flag), and CTA (button-style or last
  line). Do not stack more than 3 distinct text elements — a 4th competes for
  attention and nothing wins.
- **Contrast:** overlay text must sit on a scrim, solid card, or a region of
  the image with enough local contrast to read at thumbnail size. If the
  background there is busy or low-contrast, specify a semi-opaque color
  block or gradient behind the text in the prompt — don't rely on the image
  model to "just make it readable."
- **Minimum relative size:** headline text should render at roughly ≥6% of
  the canvas's shorter dimension in cap-height; CTA/price text no smaller
  than ~4%. Below that, ads are illegible on a phone screen at normal scroll
  speed.
- **Legacy 20% rule:** Meta no longer hard-rejects ads for text coverage, but
  ad review still penalizes reach on image-dominant, text-heavy creative.
  Keep overlay text area (not counting logo) under ~20% of total canvas as a
  default discipline unless the objective explicitly calls for text-forward
  treatment (see `references/ad-objective-rules.md`).
- **One language, one direction** per variant unless the brief explicitly
  requests bilingual copy.
- **Never render body copy, disclaimers, or long-form text into the image.**
  Only headline / subhead / CTA / price / brand name belong on-canvas. Full
  ad copy (primary text) lives in the surrounding platform post text, not
  baked into pixels.

## 4. Ad Copy Character Limits

These apply to the *platform copy fields* that accompany the image (not
on-canvas text, which is governed by §3). Truncation in-feed is the failure
mode — write to the "safe" limit, not the platform's absolute max.

| Platform | Field | Safe Limit | Hard Max |
|---|---|---|---|
| Meta (FB/IG) | Primary text | 125 chars | 2,200 |
| Meta (FB/IG) | Headline | 27 chars | 40 |
| Meta (FB/IG) | Description | 27 chars | 30 |
| TikTok | Ad text | 55 chars | 100 |
| Pinterest | Title | 40 chars | 100 |
| Pinterest | Description | 150 chars | 500 |
| LinkedIn | Introductory text | 150 chars | 600 |
| LinkedIn | Headline | 45 chars | 70 |
| Google Display | Headline (short) | 25 chars | 30 |
| Google Display | Long headline | 80 chars | 90 |
| Google Display | Description | 60 chars | 90 |
| Snapchat | Headline | 25 chars | 34 |
| X (Twitter) | Post text | 200 chars | 280 |

On-canvas headline/CTA text (§3) should be even tighter than the copy-field
limits above — aim for 5-7 words on a headline, 2-3 words on a CTA, so it
reads instantly at a glance.

## 5. `enforce_constraints()` — the Step 6 gate function

```
enforce_constraints(format, output_text, prompt_text, user_copy) -> findings[]
```

Run this against every variant before it can be emitted. It takes:
- `format` — the resolved platform/placement (drives which dimension, safe
  zone, and char-limit table row applies)
- `output_text` — all on-canvas text the prompt will render (headline,
  subhead, CTA, price)
- `prompt_text` — the full image-generation prompt being sent downstream
- `user_copy` — the verbatim brand_name / slogan / cta / price the user
  supplied (from `references/quick-start-and-fidelity.md`)

Checks, in order, each appending to `findings[]` on failure:

1. **Dimension check** — does `format` resolve to a valid row in §1? If
   `format` is missing/ambiguous, that's a finding (resolve via defaults,
   don't guess silently).
2. **Safe-zone check** — for vertical formats, is every `output_text`
   element's intended placement inside the safe band from §2?
3. **Text overlay check** — ≤3 text tiers, contrast treatment specified,
   minimum relative size met, no full-paragraph copy baked into the image.
4. **Char-limit check** — every accompanying copy field (headline,
   primary text, description) at or under the *safe* limit in §4 for this
   platform.
5. **Banned-words check** — see `references/banned-words.md`. Scan
   `prompt_text` and `output_text` for banned terms; confirm the Required
   Positive Instruction is present in `prompt_text` whenever the brief
   includes product packaging/label imagery.
6. **Brand Name & User Copy Fidelity check** — every phrase in `user_copy`
   must appear **verbatim** (same casing, spelling, punctuation) somewhere
   in `output_text`. If sanitization or style rewriting altered so much as
   a character of the brand name, slogan, CTA, or price, that's a finding —
   fidelity to user-supplied copy overrides every other style preference.

If `findings` is non-empty, do not emit the variant. Revise the prompt to
resolve each finding specifically (don't regenerate from scratch — target
the fix) and re-run `enforce_constraints`. See
`references/failures-defaults-output.md` for the retry/escalation policy if
a variant keeps failing the same check.
