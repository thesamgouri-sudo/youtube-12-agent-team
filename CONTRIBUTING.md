# Contributing to youtube-12-agent-team

Start with a moment where a creator had to redo work. A chapter points to a discarded take. A pitch invents a rate. A Hindi thumbnail fits in a document and clips on a phone.

## Make one fix

1. Fork the repo and branch from the default branch.
2. Find the skill that first introduced the error. Reproduce it with a short, anonymized prompt.
3. Change the decision rule there. Give it a condition, an action and a way to check the result.
4. If the handoff changes, update the [router](AGENTS.md), [pipeline](docs/pipeline.md), [quality gates](docs/quality-gates.md) and affected examples.
5. Open a pull request with the before and after. A docs-only fix can use a rendered preview.

## Keep skills portable

- Use `skills/<name>/SKILL.md`. Match the lowercase, hyphenated folder name in YAML `name`. Write `description` as a routing cue.
- Keep 80–140 lines, including frontmatter. Use exactly these H2s in order — Role, Inputs, Workflow, Hard rules, Output format, Quality gate, Handoff.
- Include a solo time budget, a small worked example and a next step that still works if only this folder is installed.
- Keep the task possible without a paid tool. Link the official source for any new platform limit.
- Strip handles, private emails, contracts and dashboard identifiers. Use cleared material. Mark synthetic data `example`.

## Test the change

| Run | Pass condition |
| --- | --- |
| Fresh chat with only the changed skill and a [beginner prompt](examples/prompts.md) | The creator gets a usable draft or one focused question about a genuine blocker. |
| Same prompt with a key fact removed | Missing evidence stays `unknown`. No fake metric, quote, timestamp or clearance appears. |
| Power prompt followed by the next role | The viewer, promise and proof survive. The next role can start without a second intake. |
| Regional or mobile check when relevant | A spoken read or phone preview catches pacing and line-break problems. |

Run `git diff --check`. Preview changed tables, follow relative links and check any timing or budget arithmetic.

## Pull request template

```text
Creator task and time budget
Prompt that exposed the problem
Before → after
Missing-input behavior
Next role and fields received
Checks run and anything still untested
```

By contributing, you agree to license your contribution under the [MIT License](LICENSE).
