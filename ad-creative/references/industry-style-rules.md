# Industry + Brand Style Rules

Industry sets the *default* aesthetic; brand kit, when present, overrides
it. Neither is optional to consider — an ad that ignores category norms
looks off-platform even if it's technically well-composed (a fintech ad in
neon gradients reads as a scam page; a kids' toy ad in muted minimalist
tones reads as boring, not premium).

## Table of Contents
1. `match_industry()`
2. `load_industry_bundle()` — the 12 industry bundles
3. Brand kit parsing and override rules

---

## 1. `match_industry(user_request) -> industry`

Match on explicit category words first ("skincare," "SaaS," "restaurant"),
then on product-noun inference (a "serum" or "moisturizer" implies Beauty &
Skincare even if the user never says the category name). If nothing matches
confidently, default to **CPG / General Retail** (bundle 12) — it's the
least aesthetically opinionated bundle and won't fight a brand kit override.

## 2. Industry Bundles

Each bundle defines: **palette** (default colors absent a brand kit),
**composition** (which patterns from `references/composition-patterns.md`
this category leans on), **typography** (weight/style tendency), **CTA
tone** (register — see `references/color-and-cta-strategy.md` for the
literal CTA word lists), and **forbidden** (colors/imagery/claims that read
wrong or are compliance-sensitive for the category).

### 1. Fashion & Apparel
- Palette: high-contrast neutrals (black/white/stone) + one seasonal accent
- Composition: Lifestyle-in-Use, Hero Product Centered, Flat Lay Grid
- Typography: condensed sans, editorial, generous tracking on headlines
- CTA tone: confident, minimal ("Shop the Look", "New In")
- Forbidden: cluttered busy backgrounds that compete with garment detail

### 2. Beauty & Skincare
- Palette: soft neutrals, blush/sand tones, one glossy accent color
- Composition: Hero Product Centered, Ingredient/Feature Explosion,
  Testimonial/Review Quote Card
- Typography: light-weight serif or clean sans, lowercase headlines read
  as premium in this category
- CTA tone: gentle, benefit-led ("Discover Your Glow", "Shop Now")
- Forbidden: unverified efficacy claims (see `references/banned-words.md`),
  before/after body-transformation framing unless FDA/regulatory-cleared
  copy is supplied by the user

### 3. Food & Beverage
- Palette: warm, saturated, appetite-driving (reds, oranges, deep greens)
- Composition: Hero Product Centered, Lifestyle-in-Use, Seasonal/Occasion
  Themed Scene
- Typography: friendly rounded sans or hand-lettered accent on headline only
- CTA tone: sensory, immediate ("Order Now", "Taste It Today")
- Forbidden: health/nutrition claims not supplied by the user; imagery
  implying alcohol content for non-alcoholic products

### 4. Health, Wellness & Supplements *(regulated — extra caution)*
- Palette: clinical-clean whites/greens or calm earth tones
- Composition: Ingredient/Feature Explosion, Testimonial/Review Quote Card
- Typography: clean sans, restrained, low visual noise
- CTA tone: measured, never absolute ("Learn More", "See the Research")
- Forbidden: cure/treat/prevent disease language, guaranteed-outcome
  claims, before/after body imagery — see
  `references/banned-words.md` §Regulated-category red flags; escalate
  ambiguous claims to the user rather than generate them

### 5. Tech & SaaS
- Palette: brand-primary + neutral gray/white canvas, one accent for CTA
- Composition: Comparison Table Overlay, Price/Offer Callout Card,
  Testimonial/Review Quote Card
- Typography: geometric sans, tight line-height, UI-native feel (real
  product screenshots read as more credible than illustration)
- CTA tone: direct, low-friction ("Start Free Trial", "Get a Demo")
- Forbidden: stock-photo "business handshake" cliché imagery; overstated
  metrics not supplied by the user

### 6. Home & Furniture
- Palette: warm neutrals, wood tones, one saturated accent per room style
- Composition: Lifestyle-in-Use (styled room scene), Hero Product Centered
- Typography: editorial serif or warm sans, generous whitespace
- CTA tone: aspirational, unhurried ("Shop the Collection")
- Forbidden: cluttered staging that obscures the product silhouette

### 7. Fitness & Athletic
- Palette: high-energy contrast — black/white + one electric accent
  (lime, orange, cobalt)
- Composition: Lifestyle-in-Use (action shot), Before/After Split (used
  carefully — see composition-patterns #4 for restrictions)
- Typography: bold condensed sans, all-caps headlines read as energetic
  here specifically
- CTA tone: motivational, urgent ("Start Today", "Join Now")
- Forbidden: unrealistic body-transformation timelines/claims

### 8. Finance & Fintech *(regulated — extra caution)*
- Palette: trust-signaling — navy, deep green, or brand-primary on white;
  avoid neon/gradient-heavy treatments that read as scam ads
- Composition: Comparison Table Overlay, Price/Offer Callout Card
- Typography: conservative sans-serif, high legibility over personality
- CTA tone: clear, no false urgency ("Get Started", "See Your Rate")
- Forbidden: guaranteed-return language, fabricated urgency/scarcity —
  see `references/banned-words.md`; escalate specific APR/return claims
  to the user for sourcing

### 9. Real Estate
- Palette: neutral architectural tones, natural light, one brand accent
  for CTA/price chip
- Composition: Hero Product Centered (property exterior/interior),
  Price/Offer Callout Card
- Typography: clean serif or sans, address/price treated as key info
  hierarchy, not decoration
- CTA tone: informative, low-pressure ("Schedule a Tour", "View Listing")
- Forbidden: any implied fair-housing-sensitive targeting language

### 10. Automotive
- Palette: high-contrast, metallic accents, dramatic lighting cues in
  the prompt (not literal color but a lighting/composition instruction)
- Composition: Hero Product Centered (3/4 angle), Lifestyle-in-Use
- Typography: bold industrial sans
- CTA tone: performance-driven ("Build Yours", "Book a Test Drive")
- Forbidden: speed/safety claims not supplied by the user

### 11. Travel & Hospitality
- Palette: destination-driven — sun-warm tones or crisp coastal blues
  depending on the specific destination in the brief
- Composition: Lifestyle-in-Use, Seasonal/Occasion Themed Scene
- Typography: relaxed serif or script accent on headline, clean sans body
- CTA tone: inviting, sensory ("Book Your Escape", "Explore Rates")
- Forbidden: fabricated price/availability claims

### 12. CPG / General Retail *(default fallback)*
- Palette: brand-primary if a brand kit exists, otherwise a neutral
  editorial palette (white/black/one accent)
- Composition: Hero Product Centered, Bundle/Collection Grid
- Typography: clean sans, no strong category-specific lean
- CTA tone: standard, objective-driven — defer entirely to
  `references/ad-objective-rules.md` and
  `references/color-and-cta-strategy.md`
- Forbidden: none category-specific; still subject to
  `references/banned-words.md` globally

## 3. Brand Kit Parsing and Overrides

```
kit = parse_brand_kit(brief.brand_kit)
apply_brand_kit_overrides(bundle, kit)
```

`parse_brand_kit` extracts whatever the user actually supplied — this is
frequently partial (just a logo, or just hex codes with no fonts). Only
override what's present; do not fill the gaps with invented brand assets.

- **Brand colors → primary palette.** Replace the industry bundle's default
  palette with the brand's colors as the primary/background/accent set.
  Keep the industry's *palette structure* (e.g. "one saturated accent for
  CTA") even when the literal colors change — re-run
  `validate_color_scheme` (`references/color-and-cta-strategy.md`) against
  the industry's forbidden list, since a brand color can still land on a
  forbidden hue for a regulated category.
- **Brand fonts → headlines.** Replace the bundle's typography guidance for
  on-canvas headline/CTA text. Body/description copy in the surrounding
  platform post is plain text and isn't affected by this (platforms render
  their own system font for post copy regardless).
- **Brand logo → composed per platform safe-zone rules.** Place the logo
  inside the safe zone for the target format
  (`references/hard-constraints.md` §2), sized consistently across every
  variant in a multi-platform fanout
  (`references/multi-platform-output.md`) so the brand mark reads the same
  size relative to canvas everywhere it appears.

If no `brand_kit` was supplied, skip this step entirely — the industry
bundle's defaults stand as-is, and that's a legitimate, common case (many
requests come from someone without a formal brand kit yet).
