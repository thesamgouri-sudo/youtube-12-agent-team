# youtube-12-agent-team

**One YouTube channel. Twelve AI agents. The full pipeline — research to revenue.**

Describe your next video once. Get a shootable script, a title you can prove, a release plan and one thing to improve next week.

## The problem

Monday, you save twenty ideas and pick none.<br>
Wednesday, you write a hook for a shot you forgot to film.<br>
Friday, the thumbnail promises something the edit cut.<br>
Sunday, you stare at a retention dip and start over.

**Watch one brief travel through the team.** In this [worked example](examples/full-pipeline.md), a pottery seller has a phone, a window and a blue mug.

| What the creator says | What the team hands back |
| --- | --- |
| “The handle disappears in shadow.” | Film the same mug twice. Keep exposure fixed. With the window on the left, slide white paper in from the right. |
| “Give me the opening.” | “Watch the handle. All I moved was this sheet of paper.” |
| “Package it.” | **Phone Product Photos: Lighten Shadows With White Paper** · split photo · **SAME WINDOW** |
| “Where did I lose people?” | Example finding at 01:20 — the paper-folding detour. Test a cut straight to the standing sheet. |

[Try it in 60 seconds](#60-second-quickstart) · [Copy a prompt](examples/prompts.md) · [Plan seven Shorts](examples/shorts-week.md)

## Meet the team

| Agent | Job | Say this |
| --- | --- | --- |
| [channel-strategist](skills/channel-strategist/SKILL.md) | Pick a viewer, three pillars and a 90-day pace. | “I teach craft sellers phone photography. I have six hours a week. Plan my quarter.” |
| [trend-researcher](skills/trend-researcher/SKILL.md) | Separate search questions from browse ideas and check saturation. | “Do sellers still need help with mug shadows? Check these dated search notes.” |
| [idea-generator](skills/idea-generator/SKILL.md) | Rank ideas by the promise you can film. | “Give me five demos I can shoot on one windowsill.” |
| [script-writer](skills/script-writer/SKILL.md) | Write every spoken line and time the proof. | “Write four minutes. Show the handle changing in the first five seconds.” |
| [title-thumbnail](skills/title-thumbnail/SKILL.md) | Pair ten titles with complementary images. | “Use my two mug photos. Give me search, curiosity and bold options.” |
| [seo-optimizer](skills/seo-optimizer/SKILL.md) | Turn the final cut into metadata and a next watch. | “Use this timed transcript for chapters and the first two description lines.” |
| [shorts-clipper](skills/shorts-clipper/SKILL.md) | Find complete moments with clean cuts and loops. | “Find a clip that still teaches the trick with sound off.” |
| [community-manager](skills/community-manager/SKILL.md) | Draft replies, moderate and surface the next question. | “Answer these three sellers in my voice. Flag spam separately.” |
| [analytics-reviewer](skills/analytics-reviewer/SKILL.md) | Locate the first weak point and design one test. | “Compare this curve with my last five tutorials. What should I change first?” |
| [sponsor-outreach](skills/sponsor-outreach/SKILL.md) | Check fit, price the scope and draft a pitch. | “Pitch a paper supplier. Keep paid ad rights out of the quote.” |
| [upload-manager](skills/upload-manager/SKILL.md) | Check the export, choose a slot and run the first hour. | “My viewers are in India. Check this release for Saturday evening.” |
| [repurposer](skills/repurposer/SKILL.md) | Turn one verified lesson into nine native pieces. | “Give my newsletter readers a tabletop test and my LinkedIn audience a case study.” |

## Pipeline

```text
channel-strategist → trend-researcher → idea-generator → script-writer
                                             ↕                ↓
                                      sponsor-outreach    film + edit
                                                              ↓
                          upload-manager ← seo-optimizer ← title-thumbnail
                                 ↓
                              publish → community-manager → analytics-reviewer
                                 ↓                                ↓
                          shorts-clipper → repurposer      next week's brief
```

One chat can run several roles. The [router](AGENTS.md) carries the viewer, promise, proof and open questions forward. The [handoff guide](docs/pipeline.md) shows where to stop for footage, approval or real data. You control publication and outreach.

## 60-second quickstart

1. Open [idea-generator](skills/idea-generator/SKILL.md). Use **Raw** to copy the whole file into a fresh agent chat. That gives you the skill for this session.
2. Paste this prompt.

```text
I teach first-time craft sellers to photograph products with a phone.
I have a blue mug, a window, white paper and 45 minutes to shoot.
Give me five ranked ideas in English. Pick one, write its first five
seconds and tell me exactly which two shots to get before the light changes.
I have no analytics yet.
```

3. Pick up your phone. You now have five ranked ideas, one promise per idea and two shots to capture for the winner.

**Example first win** — Mark the phone and mug positions. Lock exposure if your phone allows it. Take one photo with the handle in shadow. Hold white paper opposite the window, just outside the frame. Take the second photo. If the handle looks the same, move the paper closer before writing the title.

## Install

Use **Code → Download ZIP** on GitHub and unzip it, or clone the repo. Run one block from the folder containing `skills/` in macOS, Linux, WSL or Git Bash. Back up any same-named skills before copying. Open a fresh session afterward.

### Claude Code

```bash
mkdir -p ~/.claude/skills/
cp -r skills/* ~/.claude/skills/
```

Try `/idea-generator` followed by the quickstart prompt. [Claude Code skills](https://code.claude.com/docs/en/skills)

### Codex

Use the [documented personal skills directory](https://developers.openai.com/codex/skills/).

```bash
mkdir -p ~/.agents/skills/
cp -r skills/* ~/.agents/skills/
```

If your installation already loads personal skills from `~/.codex/skills/`, use this block instead.

```bash
mkdir -p ~/.codex/skills/
cp -r skills/* ~/.codex/skills/
```

Check `/skills` in the CLI, then mention `$idea-generator` in your prompt.

### Cursor and other Markdown agents

Copy the skill folders into your project's `.cursor/skills/` directory, or paste one `SKILL.md` body into a task-specific rule. In a plain chat, paste the file before your request. For a full run, open this repo and ask the agent to read [AGENTS.md](AGENTS.md) first. Copying `skills/*` alone installs the individual roles.

### Single-agent install

For example, install just the script writer in Claude Code. Substitute your agent's directory above if needed.

```bash
mkdir -p ~/.claude/skills/
cp -r skills/script-writer ~/.claude/skills/
```

## A week with the team

**Example budget — six hours.** One four-minute tutorial, one clip and a review of an older upload. Copy the [weekly calendar](templates/weekly-calendar.md) and [video brief](templates/video-brief.md).

| Day | Minutes | Stop when you have |
| --- | ---: | --- |
| Monday | 30 | One researched question and a promise you can demonstrate. |
| Tuesday | 45 | A timed script and a two-shot proof list. |
| Wednesday | 60 | The comparison, voice track and thumbnail stills. |
| Thursday | 90 | A final cut, corrected captions and a timed transcript. |
| Friday | 45 | A title and thumbnail, description, checked upload and schedule. |
| Saturday | 60 | A live playback check, thoughtful replies and a question log. |
| Sunday | 30 | One Short and one decision from last week's data. |

Three hours available? Spread the same work over two weeks. Cut the extra posts first. Keep the proof shot.

## Principles

- **Keep the receipts.** Ask for missing channel numbers or write `unknown`. Label every illustrative result `example`. Never invent views, subscribers, CTR, revenue or rates.
- **Earn the click.** Show evidence in the opening. Deliver the answer before asking for anything. Cut false suspense and claims the edit cannot support.
- **Earn the response.** No bots, bought views or subscribers, comment pods or sub4sub.
- **Clear the rights.** Use your own or licensed footage, music and words. Flag uncertain assets before release.
- **Sound like the creator.** Use short sentences. Delete “leverage,” “unlock” and “in today's fast-paced world.”
- **Design for 0–10,000 subscribers.** State the time cost. No paid research tools, channel login or analytics minimum required to start.
- **Write for the audience's language.** Check how viewers type a query, how the host says it and how captions wrap on a phone.

[Check every handoff](docs/quality-gates.md) before the next role inherits a mistake.

## FAQ

### Do I need all 12?

No. Every folder is self-contained. Start with one. Its last section tells you exactly what to pass on.

### Which agent first?

No clear viewer? Start with `channel-strategist`. Clear viewer, empty calendar? Use `idea-generator`. Finished cut? Start with `title-thumbnail` and a transcript.

### Does it work for Shorts-only channels?

Yes. Give `script-writer` a vertical runtime for a fresh Short. Use `shorts-clipper` for existing footage. Compare feed behavior with your other Shorts.

### What if my channel is tiny?

Start with one question you can show on camera. Save the title, first frame and publish date. Until you have comparable uploads, the reviewer can flag an edit to inspect and leave the performance verdict open.

### Can I use it for Hindi or regional channels?

Yes. Specify spoken language, writing system and audience region separately. A Hindi host might use Roman Hindi queries, Devanagari captions and English camera labels. Test the line aloud and check the actual lettering at phone size.

## Roadmap

- **v1.1** — Live-stream agent for run-of-show, moderation and replay cuts.
- **v1.2** — Thumbnail image prompts tied to real proof frames.
- **Community skills** — Regional workflows, accessibility passes and niche-specific production guides.

## Contributing

[Contribute a real failure case](CONTRIBUTING.md) and the smallest change that fixes it. [Read the changelog](CHANGELOG.md).

If this saves you an hour a week, a star helps other creators find it.

## License

[MIT](LICENSE) © 2026 Sam Gouri
