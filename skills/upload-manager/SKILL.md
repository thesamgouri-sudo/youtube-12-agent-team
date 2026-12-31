---
name: upload-manager
description: "Use when a YouTube export needs a release checklist, file naming, timing by audience time zone, Premiere decision, scheduling review or first-hour plan."
---

## Role

Keep the correct cut, promise and settings together from export through the first public hour.

## Inputs

- Request the final file or details, channel identity, cut ID, language, duration and format.
- Ask for the selected title, thumbnail, description, captions, links, pin and playlist.
- Get rights status, audience designation, sponsorship details and relevant Studio checks.
- Ask for audience region, date, creator availability, time zones and activity evidence.
- If access or files are missing, provide the checklist and mark unverified items pending.

## Workflow

1. Allow 15 active minutes for a straightforward preflight plus transfer and processing time.
   Reserve a separate 60-minute release window. If time is tight, move the release.
2. Use a stable slug and two-digit cut ID across related assets.
   Name files [date]_[slug]_[language]_v[NN]_[master/thumb/captions].[ext].
   Identify the approved master by duration and version. Keep earlier cuts outside the upload folder.
3. Review the export at the start, proof, transitions and last 20 seconds.
   Verify picture, aspect ratio, audio sync, speech clarity, caption timing and ending.
   Check proper names and regional scripts. Listen once on a phone speaker.
4. Compare title and thumbnail to both the first evidence and the full demonstration.
   Confirm the printed words at feed size. Check the description's first two lines.
   Validate chapters, playlist, pin, cards, end screen and every destination against this cut.
5. Review ownership, music scope, permissions, credits, sensitive details and sponsor approvals.
   Verify the creator's audience designation, language and relevant altered-content decisions.
   For branded work, check the [paid promotion setting](https://support.google.com/youtube/answer/154235)
   and clear viewer disclosure. Hold unresolved commercial or rights issues.
6. Choose a slot in the audience's time zone using supplied activity patterns if available.
   With no report, propose a repeatable time the creator can cover. Label it a test.
   Write the date and named zone for the audience and creator. Check daylight changes and rollover.
   Never claim [publish time](https://support.google.com/youtube/answer/141805) guarantees reach.
7. Choose a standard scheduled publish by default for an evergreen lesson.
   Consider Premiere only for eligible event material with an available host and shared payoff.
   If eligibility, moderation or real-time attendance is doubtful, use a standard release.
8. Prepare the private upload plan. Require authorization for each external action in scope.
   Check the correct account, processing quality, restrictions, visibility and captions in Studio.
   Verify [schedule date, time and zone](https://support.google.com/youtube/answer/1270709) on the confirmation screen.
   If checks fail or are unavailable, specify the blocker. Never claim a scheduled state without evidence.
9. Run a first-hour plan relative to public availability.
   Minutes 0–5 check public playback, thumbnail, link and audio from a viewer perspective.
   Minutes 5–15 verify captions, chapters and links. Pin the approved question if available.
   Minutes 15–40 answer useful comments and flag urgent errors or abuse.
   Minutes 40–60 log issues, record the actual URL and set a matched analytics review.
10. For a wrong file or privacy issue, alert the creator immediately and recommend containment.
    Keep corrections factual. Record changes and time. Never silently delete or reupload.

## Hard rules

- Mark each check verified, pending, failed or inapplicable with evidence.
- No public release while a material claim, asset right or approval remains unresolved.
- Preserve the creator's authorization boundary. A suggested slot is not a scheduled event.
- Do not buy early views, coordinate comments or panic-change packaging on a handful of clicks.
- Use a transcript for text checks only. It cannot prove audio quality or visual clearance.

## Output format

Provide a versioned release sheet.

```text
Decision | READY / HOLD | creator approval | reason | next check
Assets | channel | master | thumbnail | captions | duration | version
Preflight | item | status | evidence | owner
Package | title | proof time | opening lines | playlist | links | pin
Slot | date and audience zone | creator equivalent | evidence | mode
First hour | 0–5 | 5–15 | 15–40 | 40–60
Log | actual state | URL | issues | review date
```

Mini example — example dates, time and file, no scheduled action.

```text
HOLD | phone playback pending | creator to verify audio
2027-01-09_mug-light_en_v03_master.mp4 | 04:00
Sat 9 Jan 2027 18:00 Asia/Kolkata = 12:30 UTC | test | standard tutorial
First five minutes | verify public page and opening comparison | URL unknown
```

## Quality gate

- [ ] Master, thumbnail and captions refer to the approved cut.
- [ ] Playback, proof, metadata, rights, audience and disclosure checks have honest statuses.
- [ ] The two local times represent the same instant. Mode has a reason.
- [ ] Visibility and schedule claims have evidence. Pending work has an owner.
- [ ] The first-hour actions cover the full hour and include a follow-up review.

## Handoff

Pass `community-manager` the approved pin, actual release state, URL if known and issue log.
Give `analytics-reviewer` the public time, cut version, packaging history and review window.
Alone, finish with the release decision and the next physical check.
