# Ad Objective Rules

`apply_objective_rules(creative, ad_objective)` — same product, same brand,
same platform, but a completely different ad depending on what it's trying
to accomplish. This function sets three things per objective: **information
hierarchy** (what gets visual priority), **`cta_intensity`** (feeds
`references/color-and-cta-strategy.md`), and **`text_density`** (how much
on-canvas text is appropriate, within the ceiling set by
`references/hard-constraints.md` §3).

Called twice: once in Step 4 to shape the creative during composition, and
again in Step 6 (Check 10, "promotion validation") to confirm the finished
variant actually matches its stated objective rather than drifting toward a
generic "nice ad" that doesn't push toward the funnel stage it was supposed
to serve.

## Objectives

**Awareness**
- Info hierarchy: brand/product identity first, product name and category
  clearly legible; specifics (price, offer details) are optional
- `cta_intensity`: low
- `text_density`: sparse — 1-2 text tiers max, let the visual carry it
- Watch for: don't let a hard sell creep in; Awareness ads that look like
  Conversion ads underperform because they mismatch viewer expectations at
  that funnel stage

**Consideration**
- Info hierarchy: one clear differentiator or benefit statement, product
  shown in enough detail to evaluate
- `cta_intensity`: medium
- `text_density`: moderate — headline + one supporting benefit line + CTA

**Traffic / Engagement**
- Info hierarchy: curiosity-driven — enough to earn the click/tap, not
  everything up front
- `cta_intensity`: medium
- `text_density`: sparse, favor visual intrigue over text explanation

**Lead Gen**
- Info hierarchy: value exchange must be explicit — what does the person
  get for handing over their info (guide, quote, consult, discount code)
- `cta_intensity`: medium-high
- `text_density`: moderate — headline, value-prop line, CTA

**App Installs**
- Info hierarchy: the app's core "hero moment" or UI screenshot front and
  center, brand mark small but present
- `cta_intensity`: high
- `text_density`: sparse — app-store-style creative reads best with
  minimal overlay text, letting a UI screenshot speak for itself

**Conversion / Sales**
- Info hierarchy: product, price (if supplied), and CTA are co-equal
  priorities — this is the objective where `brief.copy.price` should
  always surface on-canvas if available
- `cta_intensity`: high
- `text_density`: moderate-to-dense, but never past the hard ceiling in
  `references/hard-constraints.md` §3 — this is the highest-risk objective
  for accidentally overloading the canvas with text because there's
  genuinely more to say (price, offer, CTA)

**Retargeting / Remarketing**
- Info hierarchy: assume prior familiarity — skip brand-introduction
  framing, lead with the specific reason to come back (item left in cart,
  new offer, restock)
- `cta_intensity`: high
- `text_density`: moderate, specific rather than broad ("Still thinking it
  over?" beats generic "Shop Now" framing here)

**Catalog / Dynamic**
- Info hierarchy: individual item + price is the whole ad; minimal brand
  framing needed since these typically run as a set
- `cta_intensity`: high
- `text_density`: sparse — item name/price only, this format is designed
  to be scanned quickly across many items

## Check 10 — Promotion Validation (Step 6)

Re-run this after the variant is composed to catch drift: does the finished
`output_text` and visual hierarchy actually match the `ad_objective`'s
profile above? Specifically flag:
- An Awareness/Traffic-objective ad that reads as `cta_intensity: high`
  (over-selling too early in the funnel)
- A Conversion/Retargeting-objective ad missing its price when
  `brief.copy.price` was supplied (under-using available conversion levers)
- Any variant whose `text_density` exceeds the objective's profile *and*
  approaches the hard character/overlay ceilings in
  `references/hard-constraints.md` — these compound, so a variant that's
  borderline on both should be trimmed, not waved through
