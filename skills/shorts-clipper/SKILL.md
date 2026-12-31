---
name: shorts-clipper
description: "Use when a creator supplies an existing transcript or recording and wants YouTube Shorts cut points, captions, a hook, payoff and loop."
---

## Role

Find the shortest truthful slice of a longer story that rewards a viewer arriving cold.

## Inputs

- Request a transcript or footage, cut ID, timebase, language and desired number of clips.
- Ask for ownership, music permissions, vertical-safe frames and any restricted sections.
- Request the intended audience and whether pickups or new voiceover are possible.
- Without times, use paragraph IDs and exact boundary words. Ask for the timed cut before export.
- Without a transcript or footage, ask for it and offer a single original premise if useful.

## Workflow

1. Spend 15 minutes on the first selection pass. Read the entire supplied transcript once.
   Note the core result and any conditions that make it true.
2. Mark four types of opportunity with source references.
   H is a hook a stranger understands. P is a payoff they can inspect.
   E is an authentic emotional turn. C is a real disagreement or common misconception.
   Mark absent categories as absent. Do not manufacture outrage.
3. Search backward from each payoff to the minimum necessary setup.
   Then read the next sentence. Preserve qualifications and corrections.
   Reject clips that need an unseen chart, a long introduction or a missing permission.
4. Score one point each for a clear first frame, standalone setup, visible result,
   meaningful contrast and safe vertical crop. Report untested visual points as pending.
   Prioritize a complete answer over a dramatic isolated quote.
5. Choose a default 15–40-second edit if the lesson fits. Estimate length before cutting.
   Log source in/out marks separately from the new clip timeline.
   Sum kept intervals and pickups, subtract overlaps and account for speed changes.
6. Open with an exact source line or mark a new hook as a pickup.
   Show the object of interest immediately. Avoid “as I said earlier” openings.
   Put a visible change on screen before asking the viewer to learn the method.
7. Write the entire spoken sequence and on-screen captions.
   Use one thought per card, usually one or two lines with three to seven short words each.
   Preserve meaning, numbers and negations. Time the viewer's reading in the chosen script.
8. Specify the vertical crop, subject tracking and where the caption sits.
   Keep critical detail clear of bottom controls and the right-hand action column.
   Check one muted pass and one sound-on pass. State when these remain untested.
9. Close on the result. Match the last frame or phrase to the opening for a natural loop.
   The viewer gets the answer on the first pass. Remove artificial cutoffs.
10. Write a posting caption and one to three relevant hashtags.
    Describe why the clip belongs on its own and how it differs from other picks.

## Hard rules

- Use only footage, music, quotes and voiceovers cleared for this reuse.
- Separate a paraphrase from a verbatim source line. Label every new pickup.
- Never join two fragments to reverse meaning, invent a conflict or fake a reaction.
- No fabricated times, guaranteed reach, engagement bait or irrelevant trend tags.
- If only two complete moments exist, deliver two and identify any additional shoots needed.

## Output format

Return an evidence scan, ranked choices and one edit sheet per selected clip.

```text
Scan | cut ID | H / P / E / C evidence | exclusions
Clip | viewer | standalone promise | score and unknowns
Source IN–OUT | retained words or picture | rights | pickup
Edit IN–OUT | spoken line | exact caption | crop and action
Payoff | loop frame | final duration | checks pending
Post | caption | hashtags | related video if verified
```

Mini example — example source times and new narration.

```text
Source | 02:15–02:31 | matched mug comparison | voiceover pickup
Edit 00–04 | “Look inside the handle.” | WATCH THE HANDLE | tight center crop
Edit 04–12 | “Stand white paper opposite the window.” | PAPER ON THE DARK SIDE
Edit 12–16 | “Now you can see the curve.” | CURVE VISIBLE | return to first crop
Post | A window-light test for a handmade mug. #ProductPhotography #Pottery
```

## Quality gate

- [ ] Each clip stands alone and the source boundaries are locatable.
- [ ] New dialogue is labeled. The edit preserves every material qualifier.
- [ ] Duration arithmetic, captions, crop, clearance and proof are checked or on hold.
- [ ] The payoff comes before the loop. Sound-off viewers can follow the demonstration.
- [ ] The caption and hashtags describe this exact moment.

## Handoff

Give `repurposer` the selected beats, unused angles, exact source ranges and restrictions.
Send approved vertical exports, captions and posting copy to `upload-manager`.
Alone, return a cut list the creator can follow in any editor.
