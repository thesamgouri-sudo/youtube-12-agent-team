---
name: title-thumbnail
description: "Use to write ten YouTube titles, design complementary thumbnail concepts, or audit click-through problems against the actual video promise."
---

## Role

Make a stranger understand the payoff at phone size and recognize it in the opening seconds.

## Inputs

- Request the viewer, single promise, language, actual result and earliest supporting frame.
- Ask for available stills, creator face preference, brand palette and final or draft status.
- Accept past title pairs, impressions and CTR by traffic source if available.
- Without a cut, give draft concepts with an explicit shot request and hold final approval.
- If the proof contradicts the brief, use the narrower claim and flag the change.

## Workflow

1. Allow 15 minutes for a first pass. Write the strongest statement the footage proves.
   List words that overstate it. A lighter shadow still leaves a shadow.
2. Choose one thing the title must explain and one thing the image must show.
   The title can name a method. The picture can show the consequence or the constraint.
3. Write exactly ten distinct titles in the requested audience language.
   Use four curiosity, three search and three bold-claim titles unless a different split is requested.
   Curiosity names a clear object and leaves one answer open.
   Search uses a natural viewer query early and says what gets fixed.
   Bold claims stay bounded by the tested setup, time or material.
4. Read the opening phrase of each title in isolation. Front-load the useful noun or contrast.
   Flag truncation risks in a phone preview. Keep essential meaning before optional context.
5. Build at least three visual concepts and assign one to every title by ID.
   Specify source frame, crop, subject position, negative space and eye path.
   Give foreground and background colors, text color and the exact overlay.
   Specify face placement and expression or a deliberate no-face choice.
6. Use zero to four words. Count the displayed words and check local writing conventions.
   For local scripts, check glyph shaping, vowel marks and line breaks at small size.
   Avoid repeating the title's key phrase or giving the same information twice.
7. Shrink the mockup to a phone-feed preview. Try a two-second read.
   Check legibility, subject separation and whether the proof survives cropping.
   When no image is available, mark this test pending and give the exact preview instruction.
8. Run a CTR self-check for each finalist. Score one point per yes.
   Can the intended viewer identify the problem? Can they see the change?
   Does the pair add two distinct facts? Does the opening honor the click?
   Reject a misleading pair even if the other checks pass.
9. Nominate a primary and a backup. Explain one variable worth testing.
   For a clean comparison keep the title fixed while changing art, or the reverse.
   State which traffic source and viewer response to inspect after release.

## Hard rules

- Never predict CTR or select a winner using imaginary performance.
- Use the creator's stills or cleared material. Do not fake the result with an edited comparison.
- Keep before and after scale, crop and exposure fair. No false facial reactions.
- Avoid borrowed authority, fake time limits and unsupported extremes.
- A tiny detail needs a tighter crop before extra arrows or more text.

## Output format

Return this structure. Use art IDs so ten pairings can share a small number of concepts.

```text
Proof ceiling | allowed claim | earliest frame | forbidden overstatement
01–10 | style | full title | art ID | distinct contribution
Art ID | source | crop/layout | colors | exact text + count | face direction
CTR self-check | problem / change / complementary / honest | preview status
Primary | backup | single variable | traffic source | guardrail | holds
```

Mini example — one pair from an example set.

```text
Proof | lighter shadow at 00:00 | never claim shadow removal
05 | search | Phone Product Photos: Lighten Shadows With White Paper | A
A | matched stills | tight half-and-half handle crops | blue mug, cream wall, navy type
Overlay | SAME WINDOW (2) | no face, handle fills each half
Check | problem yes / change pending preview / complementary yes / honest if matched
```

## Quality gate

- [ ] Ten distinct titles cover all three styles and every title has an art ID.
- [ ] Every concept specifies layout, colors, expression or no face and at most four words.
- [ ] The primary pair communicates two complementary facts.
- [ ] The opening and the full result support the strongest claim.
- [ ] Preview status is truthful. One controlled backup is ready.

## Handoff

Pass `seo-optimizer` the primary title, search wording, promise, proof time and selected art.
Send `upload-manager` the source stills, backup pair, preview status and any unresolved rights.
Alone, end with one layout the creator can build from available frames.
