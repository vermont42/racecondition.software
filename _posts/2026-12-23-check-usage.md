---
layout: post
title: "Before the Last Straw"
subtitle: "A Claude Code Skill That Checks the Usage Window Before Each Wave of Subagents"
---

The first time my subagents blew past my Claude subscription's five-hour usage window, I got a big bill, for about $50. The bill sent me looking for a way for a Claude Code session to see that limit coming, and there is one: a session can read its own usage, with a command that uses no tokens. For five months, I copied that trick from project to project, and two misconceptions traveled with it. Now it lives in a skill called `check-usage`, which is one short file. This post quotes the file in full, so that anyone who runs subagents on a subscription plan can copy it, and explains why it is built the way it is.

<!--excerpt-->

{% include random_image.html
    file1="checkUsage/camel-gpt-image.webp"
    alt1="A glossy 3D cartoon, in golden desert light, of a humanoid camel overseeing the construction of a pyramid. He stands upright at the left in black sunglasses, a white linen robe, a broad turquoise-and-gold Egyptian collar, and a gold sash, with a stalk of straw in his smiling mouth. In one hand he holds up a brass hourglass that has little sand left in its upper bulb, and he holds out his other hand, palm forward. Behind him, three four-legged camels in rope harnesses pull a huge limestone block on a wooden sledge up an earthen ramp toward a half-built stepped pyramid with wooden scaffolding. At the right, three more camels rest around a large clay jar with a brass spigot. One drinks from a clay cup on the ground, one tells a story with its mouth open and a foreleg raised, and one dozes with a smile. A second block waits on its sledge behind them, and the pyramid’s pointed capstone sits on the ground beside a blue-and-white striped umbrella."
    caption1="The overseer is the orchestrating session, and the camels on the ropes are his subagents. The next team waits at the water cooler until he has checked the hourglass. The last straw stays in his mouth and off everyone’s back. Real camels did not build the pyramids, because camels became common in Egypt only long afterward. GPT Image drew this overseer, and corrections removed two humps: his own and one that belonged to no visible camel. Reload the page, and you may meet Gemini’s overseer."
    file2="checkUsage/camel-gemini-image.webp"
    alt2="A glossy 3D cartoon, in orange sunset light, of a humanoid camel overseeing the construction of a pyramid. He stands upright at the left in black sunglasses, a white robe, a broad turquoise Egyptian collar, turquoise bracelets, and a gold sash, with a stalk of wheat in his mouth. In one hand he holds a brass hourglass whose sand is about half run, and he stretches out his other hand, palm forward. At the center, seen from behind, three four-legged camels in rope harnesses pull a limestone block on a wooden sledge toward a ramp that climbs to a flat-topped, half-built pyramid. One of the three looks back with a flat, unimpressed stare. At the right, two camels stand on either side of a clay jar with a brass spigot, one of them talking, while a third lies on the sand with its eyes closed. A second block waits behind them. Beside the pyramid, its pointed capstone sits on the ground near a red-and-white striped umbrella and a folding chair."
    caption2="The overseer is the orchestrating session, and the camels on the ropes are his subagents, one of whom has doubts about the arrangement. The next team waits at the water cooler until he has checked the hourglass. The last straw stays in his mouth and off everyone’s back. Real camels did not build the pyramids, because camels became common in Egypt only long afterward. Gemini first drew the overseer with a spare pair of hind legs, and then as a human. He became a proper camel only after his hump came out of the prompt. Reload the page, and you may meet GPT Image’s overseer."
%}

## Where the Window Goes

My three verb-conjugation apps, [Konjugieren](https://apps.apple.com/us/app/konjugieren/id6758258747), [Conjugar](https://apps.apple.com/us/app/conjugar/id1236500467), and [Conjuguer](https://apps.apple.com/us/app/conjuguer/id1588624373), carry etymologies for 11,243 German, Spanish, and French verbs. Subagents wrote all of those etymologies,[^more] and they supplied example uses for thousands of verbs. The work suits them. Each subagent takes a shard of verbs, reads the evidence for those verbs, writes one file, and exits, and ten subagents can work at once.

Ten subagents can also spend at once. On October 3, one run wrote etymologies for 1,200 French verbs [in forty minutes](https://github.com/vermont42/Conjuguer/blob/74f9ada/docs/blog_notes.md?plain=1#L4331), and those forty minutes took 39 points of my five-hour window, a point being one percent of it. Most paid Claude plans have [such a window](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), which opens with the first message and resets in full five hours later. They have a weekly limit as well.

What happens when the window runs out depends on a setting. With [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) on, requests "switch to pay-as-you-go pricing on usage credits and keep working". That is how I got my bill, in June. With usage credits off, the work stops wherever it happens to be. I have seen that kind of stop, too. In July, a run that was mining Spanish example sentences paused partway through, [its window exhausted](https://github.com/vermont42/Conjugar/blob/f8e5808/docs/blog_notes.md?plain=1#L3464). Resuming it was cheap because each subagent had been writing its own file, so the session could relaunch the shards that had no file yet. A subagent that saves nothing until the end has little to show for being cut off.[^spend]

Both outcomes have the same cause. The session launched one wave too many, because it did not know how much of the window was left.

## A Session Can Read Its Own Usage

For a while, I was the gauge. My prompts told each session, "You cannot introspect usage", and had it ask me for a screenshot of the usage panel before it started and every few waves after that. I believed this. On July 22, a session in Konjugieren predicted that the obvious command would fail, tried it, and [was wrong](https://github.com/vermont42/Konjugieren/commit/b2a63bf):

```bash
claude -p "/usage"
```

`claude -p` starts a second, headless Claude Code, which answers one prompt and exits. `/usage` is the command that shows the usage panel in an interactive session. Together, they print the panel as text, and the session that ran them can read it. The line that matters looks like this:

```
Current session: 53% used · 4h 30m of 5h · resets Dec 22 at 11:50am (America/Los_Angeles)
```

That gives the share used, the time elapsed, and the time of the reset, which is what a session needs in order to decide whether to launch another wave. I [posted the trick on LinkedIn](https://www.linkedin.com/posts/racecondition_a-recent-claude-code-session-surfaced-a-trick-share-7485785829198426113-8ILv/) that same month.

One caution applies. This use of `/usage` is not documented. The [commands page](https://code.claude.com/docs/en/commands) notes which commands also work with `-p`, and it does not say so of `/usage`. I tested it on December 22, 2026, on Claude Code 2.1.356. A later version could take it away.[^statusline]

## What a Reading Costs

On July 25, I ran 44 headless agents in waves of different widths, from four agents to nine, with a reading of the window between waves. The arithmetic came out strangely exact: each wave cost one point per agent, plus one. The extra point was the reading. Asking how much of the window was left cost as much of the window as an agent that wrote example sentences for 25 verbs.

My project notes blamed the child, the second Claude Code that prints the panel, on the theory that every fresh session pays to load its instructions. The next day, I refined the theory. Konjugieren's `CLAUDE.md` was about 40 KB, and I suspected that the child was reading all of it. If so, launching the child from an empty folder would make a reading cheap.

The theory did not survive its first measurement. With `--output-format json`, the child reports what it used, and it had used nothing. I measured again on December 22, with the same result:

| Field | Value |
|---|---|
| `num_turns` | 0 |
| Input, output, and cache tokens | 0 |
| `total_cost_usd` | 0 |
| `duration_ms` | 313 |

Claude Code answers `/usage` itself, without calling a model. The point was being spent by the session that asked. To run a command and to read its answer, a session takes a turn, and a turn re-reads the whole conversation. In a session that has been orchestrating subagents for hours, that is a lot of conversation. Claude's [journal entry](https://github.com/vermont42/Konjugieren/blob/e259b6a/docs/blog_notes.md?plain=1#L5773) on the investigation drew the moral: "the number keeps being right, so the story next to it never gets audited."

The entry was more right than it knew. The disproved explanation had just gone into a [footnote](https://racecondition.software/blog/thought-and-prose/#fn:window) on this blog, and nobody audited that until December 22. The footnote now carries a correction.

Three habits follow from knowing who pays. Take one reading per wave. Prefer wide waves to narrow ones. And keep only the lines that show the limits, because `/usage` also prints a long breakdown of what used the tokens, and whatever a reading adds to the conversation is read again on every later turn.

## Why a Skill

The trick was easy to copy, so it got copied. By July 26, two files in Konjugieren described it and [contradicted each other](https://github.com/vermont42/Konjugieren/commit/5e5d108): one called the cost of a reading "negligible", and the other put it at a whole shard. I had the explanation moved to a single document, so that the figure would have one home. Later plans copied the command anyway, and in December, Conjuguer got a copy of its own.

Worse was where the trick did not go. In October, the plan for those French etymologies began each wave with [this step](https://github.com/vermont42/Conjuguer/blob/12c47ab/plans/etymology_tail.md?plain=1#L319): "Ask Josh for his five-hour usage %." The command that answers the question had been in a sibling repository since July. I was the gauge again, for 5,325 verbs.

The copies also shared a second misconception. They said that the percentage covers only the Mac it is read on. The panel does print "sessions on this machine only", but it prints those words under its breakdown of what used the tokens, not under the limits. Anthropic's [help page](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) says that usage of all of Claude's product surfaces "counts towards the same usage limit".

A document in one repository cannot be the home of something that three repositories use. A personal [skill](https://code.claude.com/docs/en/skills) can. It lives in the home folder, every project on the machine sees it, and one edit corrects it everywhere.

## The Skill

Save this as `~/.claude/skills/check-usage/SKILL.md`:

````markdown
---
name: check-usage
description: Decide whether to launch the next wave of subagents, by reading how much of the subscription's five-hour usage window is gone. Use before every wave (two or more subagents at once, or a workflow), and whenever a prompt or plan says to launch until check-usage says to stop. Not needed for a single subagent.
allowed-tools: Bash(claude -p "/usage" *)
---

# Check usage before a wave of subagents

A wave of subagents can use up the five-hour window. The work is then cut off partway, or it continues
at extra cost if usage credits are on. Check before each wave, so that the work stops at a point where it
can be resumed.

## Read

```bash
claude -p "/usage" 2>/dev/null | grep -Ei 'current (session|week)|last-known|rate limited'
```

`Current session` is the five-hour window: the share used, the time elapsed, and the time of the reset.

- **Take a new reading before each wave.** Never decide from a figure that is already in the conversation.
- **Take only one.** The command uses no tokens, but every reading is a turn, and a turn re-reads the
  whole conversation.
- **If a note says that the usage is last-known**, the figure can be an hour old. Allow for what has run since.
- **If no percentage appears**, run the command without the redirect and the filter to see why. If there
  is still none, tell the user, and launch nothing.

## Decide

The limit is 75% of the five-hour window, unless the user or the plan gives another.

1. **At or past the limit, stop.**
2. **Otherwise, estimate the next wave.** The last wave cost this reading minus the one before it. Scale
   that to the number of agents in the next wave. If there is no earlier wave to go by, make the first one
   two or three agents, and learn the cost from it.
3. **If the next wave fits under the limit, launch it.** If it does not, launch a smaller one that does, or stop.
4. **If a weekly line that applies is past 90%, ask the user before launching.**

A workflow cannot be checked partway, so count all of its agents as one wave.

## Stop

Launch nothing more, and let the running agents finish. Save their results, and write down what is done and
what is left, so that this session or a new one can continue. Then tell the user the reading and what
remains, and end with a line like this one, using the time from the reading:

> Please ask me to continue after 4:50 PM, when the window resets.

If the reset is not today, give the day too. If a weekly limit is the reason for stopping, give its reset
instead. Do not wait for the reset, or go past the limit, unless the user has said to.
````

## How It Is Built

Claude wrote the file, from a plan that the two of us settled first. Most of it is plain instruction, but some of the choices merit explanation.

- **It does not run the command as it loads.** A skill can [embed the output of a command](https://code.claude.com/docs/en/skills#inject-dynamic-context), and here that would be a mistake. When a long conversation is summarized, Claude Code [re-attaches the skills it was using](https://code.claude.com/docs/en/skills#skill-content-lifecycle), and an old percentage would come back looking like a new one.
- **It estimates the next wave.** A reading shows what has been used, not what is about to be. At 55%, a wave that costs three points is safe, and a wave that costs thirty is not. The session therefore subtracts one reading from the next to learn what a wave costs, and it starts small when it has nothing to subtract.
- **It listens for "last-known".** When Claude Code cannot reach the usage service, `/usage` can show figures [up to an hour old](https://code.claude.com/docs/en/costs#when-the-usage-request-fails), with a note that says so. The filter I used before the skill would have hidden the note.
- **It ends the session instead of waiting.** This was my idea. At the limit, I do not want a session that sits idle for two hours. I want a record of what is done and of what is left, and a time to come back.
- **It says "after" the reset, not "at" the reset.** A reading taken in the same minute could still show the old window.
- **Its description is its trigger.** A skill's description is always in context, in every project, so the description says when to use the skill. It works. Conjugar's repository has never mentioned the check, and a fresh session there, asked how it would run ten subagents, put `check-usage` in its first step.
- **It is one file, with no script,** so that a post can quote all of it. There is no repository to follow and no version to track. Copy it, and change what you like.

## How to Use It

One line in a prompt is enough:

> Launch subagents in waves until the job is done or `check-usage` says to stop.

The words "in waves" matter, because the check happens between waves and not during one. To change the limit, end the line with "says to stop, with a limit of 60%".

Expect a permission prompt the first time. The `allowed-tools` line approves the command inside the skill, but in the default permission mode, Claude's use of a skill that has such a line needs an approval of its own. A headless session has nobody to ask, so there the skill is refused. A [rule](https://code.claude.com/docs/en/skills#restrict-claude%E2%80%99s-skill-access) in `~/.claude/settings.json` settles the matter:

```json
{
  "permissions": {
    "allow": ["Skill(check-usage)"]
  }
}
```

Typing `/check-usage` yourself needs no approval.

One more habit makes stopping cheap, and it is the one that saved my July run. Have each subagent write its results to a file of its own. Whatever has no file is what remains.

## An Example

On the morning of December 22, a session in Conjuguer was using Opus subagents to check etymologies. Here are three of its waves:

| Reading before | Subagents launched | Reading after |
|---|---|---|
| 53% | 10 | 55% |
| 55% | 10 | 58% |
| 58% | 7 | 59% |

The skill did not exist when the session took these readings. It sprang from Claude, like Athena, later that day. The session was following a rule in Conjuguer's `CLAUDE.md`, one of the non-DRY copies, with the same command and with the same 75% limit. Over the whole morning, my orchestrating session ran nearly 200 subagents in one window, taking a reading before almost every wave, and window usage went from 1% to 63%.

This activity did not reach my limit. The run of July 25 did. It began at 23%, and it finished the last of its 44 shards at 75%, which was the limit I had set.

As for the skill itself, I have seen it stop only in a test. Given a limit of 1% when 2% was used, a fresh session launched nothing, said what was done and what was left, and closed with this: "Please ask me to continue after 4:50 PM, when the window resets."

## What Claude Code Already Does

A fair objection is that Claude Code handles the limit by itself. It does, and it does so better than it did in July. Since version 2.1.234, an interactive session that hits the limit [waits for the reset and then continues](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset). Since version 2.1.271, a workflow [pauses](https://code.claude.com/docs/en/workflows#when-a-run-hits-your-usage-limit) at the limit instead of failing. And some accounts now get a [wrap-up allowance](https://support.claude.com/en/articles/17040437-claude-code-wrap-up-allowance), which lets Claude work briefly past the limit in order to reach a stopping point.

These features help, but they leave gaps.

1. **They do not prevent a bill.** With usage credits on, there is no reset to wait for, because the requests keep working and keep costing.
2. **An ordinary subagent is not a workflow.** If it hits the limit, [it fails](https://code.claude.com/docs/en/sub-agents#api-errors-in-subagents), and the session gets back an error or a partial answer to sort out.
3. **Headless sessions do not wait by default.** They wait only if you set [`CLAUDE_CODE_RETRY_WATCHDOG`](https://code.claude.com/docs/en/errors#tune-retry-behavior), and moving a session to the background ends its wait.

Even where the waiting works, the pause comes wherever the limit happens to fall. The skill empowers humans to decide the timing of the pause.

## Who It Is For

The skill is for anyone who runs subagents on a Claude plan that has a five-hour window. Billing by API key has no such window. Neither do [verified Ultra accounts](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan), which have only weekly limits, so an owner of one would have to apply the 75% to the weekly line.

That 75% is my choice and not a finding. A point is a share of a plan, so the same wave costs more points on a smaller plan, and a reader who has one may prefer to stop sooner. The difference between two readings can also include work from another session, because all sessions draw on the same window. And a skill is an instruction, not a mechanism: it works because the session follows it. A [monthly spend limit](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) is a mechanism. If you keep usage credits on, set one of those too.

The trouble with the last straw is that it looks like every other straw. The tenth wave of subagents looks just like the ninth. What differs is how much the camel is already carrying, and a camel cannot precisely describe its burden. A Claude Code session can, with one command and one turn.[^straw]

## Endnotes

[^more]: A philology enthusiast, I pushed Claude to enhance certain etymologies. For example, I had it expand the etymology of French "avoir" ("to have") to describe the verb's use as an auxiliary, a use that its counterparts in other Romance languages and in Germanic languages share. That convergence is a hallmark of the Western European Sprachbund.

[^spend]: The two outcomes can also arrive together, and in June they did. The run behind my $50 bill, which was checking the English glosses of 549 Spanish verbs, [hit my monthly spend limit](https://github.com/vermont42/Conjugar/blob/f8e5808/docs/blog_notes.md?plain=1#L626) about 60% of the way through, and the remaining agents failed. I paid extra, and the work stopped anyway. After I raised the limit, it resumed, and the finished portions came back from a cache.

[^statusline]: The documented way to get at the same numbers is the [status line](https://code.claude.com/docs/en/statusline#rate-limit-usage). Claude Code hands a status-line script a `rate_limits` object, which holds the share of the five-hour window used and the time of the reset. The script could save those figures to a file for the session to read. I have not built this. It would have two gaps: the status line does not run under `claude -p`, and it does not report the weekly limits of individual models. If `/usage` ever stops working with `-p`, it is what I would try first.

[^straw]: The proverb did not begin with a camel or with a straw. The earliest version on [Wikipedia's list](https://en.wikipedia.org/wiki/Straw_that_broke_the_camel%27s_back), from 1677, is "It is the last feather that breaks the horse's back". By 1799, there was an "Oriental proverb" to the effect that "It is the last straw that overloads the camel".
