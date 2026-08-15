# Composition Patterns

"Available assets determine the creative ceiling." A prompt that describes a
gorgeous lifestyle scene is wasted effort if the only asset available is a
logo — the image model will have to invent a product it's never seen, and
the result won't match what the brand actually sells. Classify what's
available first; let that classification constrain which composition
patterns are even eligible.

## `classify(visual_assets) -> classified_assets`

Sort the supplied assets into one or more of:

- `has_product_photo` — a real photo of the actual product (packaging,
  device, garment, etc.)
- `has_model_photo` — a real photo of a person using/wearing the product,
  or a person the brief says to feature
- `has_logo_only` — brand mark exists, no product/model imagery
- `has_lifestyle_scene` — an environment/location photo without the
  product yet composited in
- `has_none` — no usable visual assets at all; everything must be
  generated from the brief's description

An asset set can match multiple categories (e.g. `has_product_photo` +
`has_logo_only`). Composition selection in the main workflow uses this to
narrow the eligible pattern list before `select_composition_pattern` picks
one based on industry + objective.

## The 12 Composition Patterns

Each entry: what it is, which asset classification it requires, and which
industries/objectives it suits best (cross-reference
`references/industry-style-rules.md` and `references/ad-objective-rules.md`).

**1. Hero Product Centered**
Product photographed/rendered large and centered, clean or softly gradient
background, minimal props. Requires `has_product_photo`. Universal default —
works for nearly every industry, strongest for Conversion and Consideration
objectives where the product itself needs to sell.

**2. Lifestyle-in-Use**
A person using, wearing, or interacting with the product in a real
environment. Requires `has_model_photo` (or `has_product_photo` +
`has_lifestyle_scene` composited together). Strong for Fashion, Food &
Beverage, Fitness, Travel, Home — categories where context sells the
product as much as the product itself does. Best for Awareness and
Consideration.

**3. Flat Lay / Overhead Grid**
Product(s) arranged and shot from directly above on a styled surface.
Requires `has_product_photo`. Common in Fashion, Beauty, Food. Reads as
editorial/curated; good for Bundle or multi-SKU messaging.

**4. Before/After Split**
Two-panel comparison. Requires two distinct product-state or result images
(or the user explicitly supplying both states). **Use with restriction**:
only for categories where the outcome claim is substantiated —
Home/Cleaning, DIY, and generic product-transformation categories are fine;
Health/Wellness/Fitness before/after requires the user to supply
sourced/compliant copy (see `references/banned-words.md`
§Before/after body-transformation language). Never generate a fabricated
"after" result.

**5. UGC-Style Native Frame**
Deliberately imperfect, phone-shot aesthetic — natural lighting, casual
framing, no visible studio polish. Requires `has_product_photo` or
`has_model_photo`. This is the TikTok/Reels-native look; pair with
`validate_tiktok_native_aesthetic` in
`references/platform-style-profiles.md` when the target platform is TikTok.

**6. Price/Offer Callout Card**
Product image plus a prominent price or discount chip as a distinct visual
element (not just overlay text — an actual card/badge treatment). Requires
`has_product_photo` or `has_logo_only`. Pairs with Conversion and
Retargeting objectives, and with any brief where `brief.copy.price` is
supplied — an available price the ad doesn't surface is a missed
conversion lever.

**7. Ingredient/Feature Explosion**
Product shown with key components/ingredients visually "exploded" around
it (ingredient icons around a skincare bottle, feature callouts around a
device). Requires `has_product_photo`. Strong for Beauty, Supplements,
Tech/SaaS (feature version) — categories where the "why" behind the
product is the sell.

**8. Comparison Table Overlay**
Product/plan positioned against a simple comparison structure (this vs.
that, tier vs. tier). Requires `has_product_photo` or `has_logo_only`.
Strongest for SaaS, Finance, and any considered-purchase category where
the decision is relative, not absolute.

**9. Testimonial/Review Quote Card**
Product image with a short quote/rating treated as a graphic element.
Requires `has_product_photo` and a real quote supplied in the brief — never
fabricate a customer quote or star rating. If no real testimonial is
supplied, do not select this pattern.

**10. Bundle/Collection Grid**
Multiple products/SKUs arranged in a grid or grouped composition. Requires
`has_product_photo` for at least the anchor item (others can be
described). Good for Retail/CPG, Fashion multi-item promotion, gifting
occasions.

**11. Seasonal/Occasion Themed Scene**
Product or brand mark integrated into a seasonal/holiday/occasion-themed
environment. Works with any asset classification, including `has_none`
(the scene can be generated around a `has_logo_only` brand mark). Fits
Food & Beverage, Travel, Retail seasonal campaigns.

**12. Logo-Only Brand Statement**
Brand mark treated as the hero, typography-forward, minimal or no product
imagery. The fallback pattern for `has_logo_only` or `has_none` asset sets
where no product/lifestyle imagery exists to build a scene around. Honest
rather than inventing a product photo the model has never seen — better to
run a clean brand/typography-forward ad than to hallucinate a product.

## Selection Logic Summary

`select_composition_pattern(industry, ad_objective, classified_assets)`
narrows to patterns whose asset requirement is satisfied by
`classified_assets`, then ranks the remainder by fit against the
industry's composition tendencies (`references/industry-style-rules.md`)
and the objective's info-hierarchy needs
(`references/ad-objective-rules.md`). When `classified_assets` is `has_none`
or `has_logo_only`, patterns 11 and 12 are effectively the only
non-fabricating options — don't force patterns 1-3 or 6-10 onto an asset
set that can't support them.
