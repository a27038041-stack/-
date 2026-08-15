# Banned Words & Required Positive Instruction

Two failure modes this file guards against:

1. **The image-generation prompt asks for something that gets the ad
   rejected** — unsubstantiated claims, prohibited-category language, or
   phrasing that trips platform ad-review filters (Meta, TikTok, Google, and
   Pinterest all auto-scan ad text and creative for this).
2. **The image model "fixes" the user's actual copy** — repainting a
   product's real packaging text, silently rewording a slogan into
   something more generic, or dropping a price because it looked like a
   placeholder. This is a fidelity bug, not a style choice, and it's
   surprisingly common: diffusion-based image models like to *regenerate*
   text they see in reference photos rather than preserve it.

Both are checked mechanically in `enforce_constraints()`
(`references/hard-constraints.md` §5), but the fix has to happen upstream,
at prompt-construction time — that's what this file governs.

## Prompt Banned Words

Do not let these appear in `prompt_text` or in on-canvas `output_text`
unless the user's own verbatim `user_copy` explicitly contains them (verbatim
user copy is always preserved — see Brand Fidelity in
`references/hard-constraints.md` §5 — this list restricts what *the skill*
generates, not what the user asked for).

**Absolute/superlative claims** (unsubstantiated, high ad-rejection risk):
`guaranteed`, `#1`, `best in the world`, `world's best`, `miracle`,
`instant results`, `risk-free`, `100% effective`, `proven cure`,
`no side effects`, `clinically proven` (unless the brief supplies a citation
to include), `doctor recommended` (unless sourced).

**Regulated-category red flags** — escalate to the user rather than
generate silently if the industry bundle (`references/industry-style-rules.md`)
is health/wellness, supplements, finance, or alcohol, and the request
implies any of: specific weight-loss amounts ("lose 20 lbs"), disease
treatment/cure claims, guaranteed financial returns, or targeting minors.

**Before/after body-transformation language** — `before and after`,
`transform your body`, `flat belly in days` — these trigger both ad-policy
review and platform content restrictions. If the composition genuinely calls
for a before/after pattern (see `references/composition-patterns.md` #4),
keep the visual pattern but avoid absolute-outcome copy.

**Urgency/scarcity dark patterns** — don't invent fake urgency the brief
didn't supply: `only 2 left`, `selling out fast`, `price goes up at
midnight` unless `user_copy` or the brief explicitly states real scarcity.
CTA urgency should come from `references/color-and-cta-strategy.md`'s
objective-driven intensity, not fabricated claims.

**Prompt words that break image-gen text rendering** — avoid asking the
image model to "write," "type," or "design" text freehand for anything
other than the specific headline/CTA/price strings supplied. Open-ended
instructions like "add some catchy text" produce garbled, misspelled
on-canvas text. Always pass the literal string to render, quoted, not a
description of what it should say.

## Required Positive Instruction: Preserve Native Packaging Text

Whenever `classified_assets` (`references/composition-patterns.md`)
includes a real product photo with existing label/packaging text — a can, a
box, a bottle, a tube — the prompt **must** include an explicit positive
instruction protecting that existing text. Without it, image models
routinely "helpfully" regenerate label text and mangle it into
nonsense glyphs, or swap it for generic placeholder copy.

Append this instruction verbatim (adapt the bracketed product noun) to every
prompt that includes packaging/label imagery:

> "Preserve the product's native packaging text and logo exactly as shown in
> the reference image — do not alter, redesign, retype, or regenerate any
> text printed on the [product/bottle/box/label]. Only add new text in the
> designated overlay area for the ad headline, CTA, and price."

This is additive to whatever overlay-placement instructions the prompt
already has — it does not replace them, it protects the parts of the image
the model should leave alone.

## `register_protected_phrase()` and `sanitize_prompt()`

These two functions work together across Steps 1 and 5:

```
register_protected_phrase(phrase)
```
Called in Step 1 for each of `brief.copy.brand_name`, `.slogan`, `.cta`,
`.price` that the user actually provided. Adds `phrase` to a protected-list
carried through the rest of the run. A registered phrase is never
paraphrased, translated, retitled, or "improved" by any later style pass —
industry tone, platform tone, and CTA-strategy language choices
(`references/color-and-cta-strategy.md`) apply everywhere *except* to
registered phrases, which pass through verbatim.

```
sanitize_prompt(prompt, protected_phrases) -> prompt
```
Called once per platform in Step 5, after `apply_platform_profile` has
injected platform-specific tone/style language into the prompt. It:
1. Scans the prompt for any Banned Words (above) that platform-tone
   injection may have introduced (e.g. a punchy TikTok tone pass adding
   "guaranteed results") and strips/rewrites them.
2. Confirms every `protected_phrases` entry still appears verbatim in the
   prompt — if a rewrite step dropped or altered one, restore the original
   user-supplied string exactly.
3. Injects the Required Positive Instruction (above) if the brief's assets
   include packaging/label imagery and the instruction isn't already
   present.

`sanitize_prompt` is a safety net, not the primary control — the real
discipline is not generating banned language or paraphrasing protected
phrases in the first place. Treat a `sanitize_prompt` catch as a signal to
look at why the upstream step introduced the problem.
