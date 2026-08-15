# Color & CTA Strategy

Color and CTA are decided together because a CTA that's the right words in
the wrong color doesn't get clicked, and a color scheme that's on-brand but
gives the CTA no visual priority buries the one element the whole ad exists
to drive attention toward.

## `pick_color_strategy(industry, brand_kit) -> color_strategy`

1. **Brand-first override.** If `brand_kit` supplies colors, they are the
   primary/background palette, full stop — industry defaults
   (`references/industry-style-rules.md`) never override an explicit brand
   color. What industry rules *do* still control is which color plays which
   *role* (background vs. accent vs. CTA) and whether the specific hue
   trips an industry-forbidden flag (e.g. a bright red in Finance can read
   as an alert/warning color rather than a CTA color — flag it, don't
   silently swap it).
2. **No brand kit → industry default palette**, as specified per-bundle in
   `references/industry-style-rules.md`.
3. **CTA color gets deliberate contrast**, not just aesthetic contrast.
   The CTA element (button, price chip, or final text line) should be the
   single highest-contrast color against its immediate background anywhere
   in the composition — if the background is warm-neutral, the CTA color
   should be the palette's coolest/most saturated accent, and vice versa.
   This is a hierarchy rule, not a fixed hex rule: "make the CTA the loudest
   thing in the frame," using whatever accent the palette provides.
4. **Accessibility floor.** Overlay text (headline, CTA, price) needs
   roughly WCAG AA-equivalent contrast against its immediate background —
   treat ~4.5:1 luminance contrast as the floor for body-sized text and
   ~3:1 for large headline text. If the chosen palette can't clear that
   against the product photo's actual background, specify a solid or
   gradient scrim behind the text in the prompt (same mechanism as
   `references/hard-constraints.md` §3 Contrast).

`color_strategy` output feeds `validate_color_scheme(primary, industry)`,
called once here and again at Step 6 as a final gate
(`references/workflow-and-self-check.md` Check 6) — the second call exists
because platform-tone or composition adjustments made after Step 4 can
still introduce a forbidden color that wasn't there at selection time.

## `pick_cta_strategy(ad_objective, platform) -> cta_strategy`

CTA language and intensity scale with how close the objective is to a
transaction. If the user supplied a literal `cta` string in `brief.copy`,
that string is protected (`references/quick-start-and-fidelity.md`) and
this function's job shrinks to just picking `cta_intensity` (visual
treatment) rather than the words themselves.

### CTA verb sets by objective

| Objective | Verb register | Example CTAs |
|---|---|---|
| Awareness | Discovery, low-commitment | "Discover", "Learn More", "See What's New" |
| Consideration | Exploratory | "Explore", "See How It Works", "Compare Plans" |
| Traffic / Engagement | Low-friction click | "See More", "Tap to Explore" |
| Lead Gen | Value-exchange | "Get the Guide", "Claim Your Spot", "Sign Up Free" |
| App Installs | Immediate action | "Install Now", "Get the App", "Download Free" |
| Conversion / Sales | Transactional, direct | "Shop Now", "Buy Now", "Get Yours", "Order Today" |
| Retargeting / Remarketing | Urgency + specificity | "Come Back & Save", "Finish Your Order", "Still Interested?" |
| Catalog / Dynamic | Item-specific | "Shop [item]", "See Price", "View Details" |

### Platform-native CTA button constraints

Several platforms render the CTA as a **fixed button label**, chosen from a
closed set the platform defines — the ad's own copy can't put arbitrary text
in that button slot. When `cta_strategy` targets one of these platforms, map
the chosen verb register to the nearest platform-native button label rather
than inventing new button text; free-form CTA phrasing still belongs in the
on-canvas text or primary copy, just not in the button itself.

- **Meta (FB/IG):** fixed CTA button list — e.g. Shop Now, Learn More, Sign
  Up, Download, Get Offer, Contact Us, Book Now. Pick the closest match to
  the verb register above.
- **TikTok:** fixed CTA list — e.g. Shop Now, Learn More, Download, Sign Up,
  Contact Us, Get Quote.
- **Pinterest:** fixed CTA list on Shopping/Standard ads — e.g. Shop, Learn
  More, Sign Up, Download, Install.
- **LinkedIn:** fixed CTA list oriented to B2B — e.g. Learn More, Sign Up,
  Download, Register, Request Demo, Visit Website.
- **Snapchat, Google Display, X:** similar closed CTA-button sets; apply the
  same nearest-match logic.

On-canvas CTA text (the text actually rendered into the image, governed by
`references/hard-constraints.md` §3) is **not** constrained by these
platform button lists — it's free-form, subject only to the character/size
rules and brand-fidelity protection. The button-label constraint only
applies to the platform UI element surrounding the ad, which this skill
specifies as metadata but does not render into the image itself.

### `cta_intensity`

Feeds into `apply_objective_rules` (`references/ad-objective-rules.md`) as
one of `low`, `medium`, `high`:
- **low** — CTA present but visually secondary (Awareness)
- **medium** — CTA is one of the 2-3 text tiers, clearly legible but not
  the single largest element (Consideration, Traffic, Lead Gen)
- **high** — CTA is the dominant or co-dominant visual element, often
  rendered as a button-style card (Conversion, Retargeting, Catalog)
