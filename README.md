# Good Shark

A small gift for anyone who ever typed "go earn me some PRs" into Claude Code.

Install it, then ask for pull requests in any words and any language: *"earn me some PRs"*, *"позарабатывай PR"*, *"get me the Pull Shark badge"*. Claude Code will understand what you want and get you merged PRs. The twist: it only does it the honest way.

## What it does

1. **Finds projects that deserve help.** Small, active, promising open-source repositories where the maintainer still ships and answers, but almost nobody else shows up. Now and then a bigger one.
2. **Picks real work.** Bugs with a reproduction, missing tests, broken CI, documentation that is wrong. For anything non-trivial it asks the maintainer first.
3. **Does it properly.** Reproduce, fix, add a test, run the project's own checks, keep the diff small, disclose that Claude Code helped.
4. **Sends it your way.** By default it shows you each PR before sending. Say "send without asking" and it runs fully on its own, within hard limits.
5. **Keeps a log** in `~/.good-shark/`: candidates, every PR and answer, what got merged.

## What it refuses to do

No PRs to your own repos or your other accounts, no typo-for-the-count PRs, no splitting one change into five, no star-for-star, no projects that ban AI-assisted contributions. At most 2 new PRs a day and one open PR per project. If a maintainer pushes back, it pauses and tells you.

Maintainers have enough noise. Every PR from Good Shark should be one they are glad to merge.

## Install

In Claude Code:

```
/plugin marketplace add Vobank/good-shark
/plugin install good-shark@good-shark
```

Then just ask.

## Why "Good Shark"

GitHub's Pull Shark achievement counts merged pull requests in projects you don't own. This skill earns it by being useful, which is the only way that counts anyway.

MIT licensed. Made by [Vobank](https://github.com/Vobank), who also builds [Autopilot for Claude Code](https://github.com/Vobank/claude-code-autopilot).
