# Platform Style Profiles

Same brand, same product, same objective — but an ad that looks native to
TikTok looks like an ad-review rejection waiting to happen on LinkedIn, and
vice versa. `apply_platform_profile(prompt, target_platform)` injects the
platform-specific tone, production quality, text style, and cadence
language into the prompt, once per platform in a multi-platform fanout
(`references/multi-platform-output.md`).

This runs *after* composition and color/CTA strategy are locked (Steps 2-4)
— platform adaptation is a stylistic layer on top of the creative decision,
not a replacement for it. The product, headline meaning, and brand
identity stay constant; production polish and register shift per platform.

## Table of Contents
1. Platform profiles
2. `validate_tiktok_native_aesthetic()` — Check 7

---

## Platform Profiles

**Instagram (Feed)**
- Tone: polished, aspirational, editorial
- Production: high-gloss studio or well-lit lifestyle photography feel
- Text style: minimal, elegant typography, generous negative space
- Cadence: static single-image energy — one clean idea per frame

**Instagram (Stories / Reels)**
- Tone: casual-premium — more immediate than Feed, still polished
- Production: slightly looser framing than Feed, vertical-native
  composition (subject centered in the middle safe band)
- Text style: can be slightly bolder/larger than Feed given the smaller
  effective viewing area and faster scroll speed
- Cadence: designed to be glanced at in under a second — front-load the
  hero visual and headline

**Facebook (Feed)**
- Tone: straightforward, benefit-forward — Facebook's audience skews
  toward wanting the value proposition stated plainly
- Production: clean product/lifestyle photography, less editorial than
  Instagram
- Text style: headline can carry more of the value prop directly (less
  reliance on implied meaning than Instagram's editorial style)
- Cadence: static, information-forward

**TikTok**
- Tone: native, unpolished-on-purpose, entertainment-first — an ad that
  looks like an ad underperforms here specifically
- Production: UGC-style, natural lighting, handheld-camera feel even in a
  static image (avoid studio-perfect gradients and stock-photo polish)
- Text style: bold, high-contrast captions mimicking in-app caption
  styling; casual tone, contractions, lowercase is often more native than
  formal capitalization
- Cadence: front-load the hook — whatever's most visually surprising or
  benefit-dense goes in the first glance, not built up to
- See Check 7 below — this is the platform profile most likely to be
  violated by a default "clean studio ad" composition carried over from
  another platform

**Pinterest**
- Tone: aspirational, planning-oriented — users are here to save ideas for
  later, not to be sold to immediately
- Production: bright, clean, well-composed vertical photography; Pinterest
  rewards genuinely useful/inspirational-looking pins over hard-sell ads
- Text style: a clear, informative title works better than a punchy CTA-led
  headline — think "how-to" or "idea" framing even for product ads
- Cadence: static, vertical (2:3 or 9:16), designed to be saved not just
  clicked

**LinkedIn**
- Tone: professional, credible, benefit-and-proof-led
- Production: clean, corporate-appropriate — real product/UI screenshots
  read better than lifestyle imagery here
- Text style: direct, low on cleverness, headline states the business
  value plainly
- Cadence: static, information-dense is more tolerated here than on
  consumer platforms, but still respect the character limits in
  `references/hard-constraints.md` §4

**Snapchat**
- Tone: playful, immediate, native to the camera-first context
- Production: vertical, full-bleed, casual energy similar to TikTok but
  with Snapchat's own visual language (bold color blocking is native here)
- Text style: short, punchy, large type
- Cadence: instant-read, single idea per frame

**Google Display**
- Tone: neutral, functional — Display ads run across a huge range of
  contexts (news sites, blogs, apps), so the safest tone is clean and
  legible rather than platform-native-quirky
- Production: simple, high-contrast, works at small banner sizes as well
  as larger ones
- Text style: must be legible at small sizes (some Display placements
  render quite small) — keep headline text large relative to canvas even
  more aggressively than the general minimums in
  `references/hard-constraints.md` §3
- Cadence: static, clarity over cleverness

## `validate_tiktok_native_aesthetic()` — Check 7

Run this at Step 6 whenever `platform == tiktok`. It's a targeted re-check
because TikTok is the platform where a technically-correct ad (right
dimensions, right safe zones, right CTA) most often still *fails* the
platform's actual performance bar by looking too polished. Flag as a
finding if the variant's prompt describes:
- Studio-quality gradient or seamless-backdrop lighting (native TikTok
  content is shot in real rooms/spaces)
- Perfectly centered, symmetrical composition (native content has slight
  handheld asymmetry)
- Formal typography treatments (serif fonts, heavy tracking) instead of
  bold caption-style text
- Stock-photography-style posed models rather than candid, mid-action
  framing

If any of these are present, revise the composition toward the UGC-Style
Native Frame pattern (`references/composition-patterns.md` #5) rather than
carrying over a pattern chosen for a different platform in the same
multi-platform fanout.
