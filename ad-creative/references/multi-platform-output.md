# Multi-Platform Output

Most real briefs target more than one placement — "an ad for Instagram and
TikTok," or a full paid-social set across three platforms.
`multi_platform_fanout(brief, brief.platforms)` produces one variant per
platform while keeping the set recognizably a single campaign, not three
unrelated ads that happen to share a logo.

## `multi_platform_fanout(brief, platforms) -> variant[]`

For each platform in `brief.platforms`, run the platform through the loop
already established in Step 5 of the main workflow:
`apply_platform_profile` → `sanitize_prompt`. This function is the
orchestration wrapper around that loop — it exists to enforce cross-format
consistency *across* the resulting set, which a per-platform loop alone
doesn't guarantee.

## Cross-Format Consistency Rules

What must stay constant across every platform variant in the set:

- **Brand identity** — logo, brand colors, and brand fonts
  (`references/industry-style-rules.md` §3) are identical across all
  variants. A viewer scrolling from Instagram to TikTok should recognize
  it as the same campaign.
- **Core message** — the headline's *meaning* stays constant even as its
  exact wording adapts to platform tone (a TikTok variant can be more
  casual than a LinkedIn variant of the same claim, but they can't make
  different claims).
- **Protected copy** — every `user_copy` phrase
  (`references/quick-start-and-fidelity.md`) appears verbatim in every
  variant that has room for it under that platform's character limits.
  If a platform's limits genuinely can't fit the full slogan, that's a
  finding to surface, not a silent truncation.
- **Product representation** — if a specific product photo was supplied,
  the same product (same angle/state is not required, but same actual
  item) appears across variants; don't let one platform's variant feature
  a different product than another when only one was in scope.

## What's allowed — and expected — to vary

- **Composition pattern** can differ per platform if the platform profile
  calls for it (e.g. TikTok pushing toward UGC-Style Native Frame while
  Instagram Feed uses Hero Product Centered for the same product) — see
  `references/composition-patterns.md`.
- **Aspect ratio and dimensions**, per `references/hard-constraints.md` §1.
- **Text density and cadence**, per each platform's profile
  (`references/platform-style-profiles.md`).
- **CTA button label**, mapped to each platform's native CTA set
  (`references/color-and-cta-strategy.md` §Platform-native CTA button
  constraints) even though the underlying CTA *intent* stays the same.

## Sequencing

Run `multi_platform_fanout` after Step 4 (composition + color/CTA locked)
and treat it as Step 5 in full — it's not a separate pass at the end, it's
the mechanism by which Step 5 actually executes across every requested
platform rather than just one. Each platform's variant still goes through
its own `enforce_constraints` gate independently at Step 6
(`references/hard-constraints.md` §5) — passing constraints on one
platform's variant doesn't imply the others pass, since dimensions, safe
zones, and char limits differ per platform.
