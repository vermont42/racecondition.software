---
layout: post
title: "Not Smarter, More Careful"
subtitle: "Anthropic’s Advice on Deleting CLAUDE.md Rules, Tested in Sixty-Five Runs"
---

In February, I [wrote](https://racecondition.software/blog/claude-md-size/) that the rules for editing my app's string catalog had earned their place in CLAUDE.md. On December 8, Anthropic published Lance Martin's ["Unhobbling agent harnesses"](https://claude.dev/blog/unhobbling-agent-harnesses/), which argues that instructions written for yesterday's model hold today's model back, and that the outdated ones should come out. I thought I saw the limit of that advice: a rule about a permanent fact of Xcode is not a rule about a model, so no model, however capable, should be able to retire it. On December 10, I tested that suspicion on my own rules, in sixty-five headless Claude Code runs, having fixed in advance what would count as being wrong. I was mostly wrong. This post reports how, and what the runs suggest is worth keeping anyway.

<!--excerpt-->

{% include random_image.html
    file1="unhobbling/fruit-gpt-image.webp"
    alt1="A glossy 3D cartoon, seen from a low angle under a blue sky, of two fruit-headed figures talking in front of the Sagrada Família in Barcelona. On the left stands a man whose head is a whole yellow banana with cartoon eyes and a wide, open-mouthed smile. He wears a charcoal suit, a white shirt, a yellow tie, a yellow pocket square, and yellow gloves. On the right stands a woman whose head is a wedge of watermelon with long-lashed eyes and black seeds. She wears a cream blazer and skirt with pink lapels and cuffs, black seed-shaped buttons, a green striped silk scarf, and green gloves. She hands him a small white envelope, and he gestures with his other hand, palm up. Behind them rise the basilica’s ornate, sculpted Nativity façade and its towers, with a green cypress above the central portal and one yellow construction crane at the right. Leafy plane trees frame the scene, and a crowd of visitors mills at the foot of the façade."
    caption1="The experiment began with a request for Catalan, hence Barcelona. Banana and watermelon are two of the toy app’s 21 fruits. One of Catalan’s two words for the banana, el plàtan, is masculine, the watermelon, la síndria, is feminine, and plàtan is also the plane tree, which is what shades this pair. She is handing him a note, as one model did for another. The Sagrada Família has been under construction since 1882, which makes it the patron church of files that are never finished. Both models turned my folded note into an envelope. GPT Image drew two cranes where I asked for one, and one correction pass removed the extra. Reload the page, and you may meet Gemini’s pair."
    file2="unhobbling/fruit-gemini-image.webp"
    alt2="A glossy 3D cartoon, in warm morning light, of two fruit-headed figures talking in front of the Sagrada Família in Barcelona. On the left stands a man whose head is a whole yellow banana with cartoon eyes and a smile. He wears a charcoal suit, a white shirt, a yellow tie, a yellow pocket square, and yellow gloves. On the right stands a woman whose head is a wedge of watermelon with green eyes, long lashes, and seeds for freckles. She wears a cream blazer and skirt with pink trim, rows of black seed-shaped buttons, a green striped scarf, and green gloves. She hands him a small white envelope, and he gestures with his other hand, palm up. Behind them rise the basilica’s sculpted stone façade, topped by a green cypress with white doves, a single construction crane, and a row of bare plane trees. A few small passers-by walk in the distance."
    caption2="The experiment began with a request for Catalan, hence Barcelona. Banana and watermelon are two of the toy app’s 21 fruits. One of Catalan’s two words for the banana, el plàtan, is masculine, the watermelon, la síndria, is feminine, and plàtan is also the plane tree, a row of which stands bare behind this pair. She is handing him a note, as one model did for another. The Sagrada Família has been under construction since 1882, which makes it the patron church of files that are never finished. Both models turned my folded note into an envelope. Gemini first drew the basilica’s Passion façade, crucifix and all. One correction pass gave it the Nativity façade I had asked for and, unasked, a great many more buttons. Reload the page, and you may meet GPT Image’s pair."
%}

## Two Rules and Their History

[Konjugieren](https://github.com/vermont42/Konjugieren), my German-verb-conjugation app, keeps its user-facing text in a string catalog, `Localizable.xcstrings`. The catalog is a JSON file that Xcode writes in a format of its own, with each translation on one line, however long. Today the file runs to 11,591 lines.

Early this year, Claude Code's Edit tool had a blind spot in that file. The tool showed the JSON escape `\"` as a bare `"`, so an edit that touched a straight quote wrote an unescaped one and broke the JSON. No single session failed because of it. Each session caught the broken file and made its edit again. The cost was the repetition, which I noticed only after watching it several times.[^loop]

On February 7, the fix [went into CLAUDE.md](https://github.com/vermont42/Konjugieren/commit/1f0601a): when an edit involves ASCII double quotes, use Python on the raw file, and validate the JSON after every edit. A [companion rule](https://github.com/vermont42/Konjugieren/commit/5b23d6d) followed within the hour, because the Grep tool truncates the catalog's long lines to `[Omitted long matching line]`. Nine days later, in [*What Belongs in CLAUDE.md*](https://racecondition.software/blog/claude-md-size/), I pruned that file hard and kept these rules, as my case study of text that pays for its space in the context window. The failure they prevent, said that post's second footnote, "is invisible until the app is built".

Five months later, the fix showed its gap. On July 19, a session needed to add 25 new entries to the catalog. Obeying the rule, it went to Python, loaded the file with `json.load`, and wrote it back with `json.dump`. The result was valid JSON. It was also a different file, because `json.dump` writes `"key": value` where Xcode writes `"key" : value`. The diff showed 3,789 insertions and 3,440 deletions in a file of about 5,400 lines, without one value changed. Claude caught the churn with `git diff --stat`, reverted, and spliced the entries in as raw text: 425 insertions, no deletions. Its [note on the day](https://github.com/vermont42/Konjugieren/blob/cfdab25/docs/blog_notes.md) reads: "neither Edit nor `json.dump` is safe, and the diff stat is the check that tells you which mistake you just made." A [second rule](https://github.com/vermont42/Konjugieren/commit/81a89bc) went into CLAUDE.md that evening: never round-trip the catalog through `json.load` and `json.dump`, and read any deletion in a pure addition as proof of reformatting.

The lesson I took from July was that valid JSON had been the wrong test of a correct edit, and that the diff stat was the right one. That lesson returns below, in a form I did not expect.

## The Article

I found Martin's article through Matthew Berman's video ["Anthropic NUKED their Agent Instructions (You need to too)"](https://www.youtube.com/watch?v=wxKtyHbCT1w), posted December 9. The video's advice, as it turns out, is mostly right.

The article's argument is that a harness accumulates structure to make up for a model's weaknesses, and that the structure turns into a drag as models improve. It names the usual suspects: verification rituals, redundant review passes, reasoning scaffolds, fixed step-by-step process rules, overly narrow tools, forced delegation to subagents, undersized token budgets, hidden time limits, and emphasis words such as IMPORTANT. It measures several of them on a small support-desk benchmark, in cost per ticket. The [version on X](https://x.com/RLanceMartin/status/2130378291513299171) opens with a preface crediting a talk by Hyung Won Chung on the history of the transformer: researchers add structure to work around limited compute, the structure becomes the bottleneck as compute grows, and people forget to take it out. Martin carries that observation over to harnesses.

The article is not a call to delete everything. It advises removing outdated rules, keeping narrow tools that testing shows are useful, and, in its words, "For the rules you keep, say when they apply and why."

My suspicion concerned which rules those might be. Every anti-pattern the article names is what I will call a *capability patch*: a rule that compensates for something an earlier model could not do. A CLAUDE.md also holds *environment facts*. Xcode writes `"key" : value`. Python's `json.dump` writes `"key": value`. The Grep tool truncates long lines. None of these is a limit of the model, so I reasoned that no smarter model could make them unnecessary, and I proposed one question for sorting any rule: would a smarter model have avoided this mistake the first time? The distinction is mine, not the article's.

I also set the bar. My prompt to the Claude Code session that planned the experiment said: "If the stumbling blocks are not hit, the wide applicability of the advice is confirmed."

## One Rule Was Already Dead

Before any run, the planning session probed my three stumbling blocks on Claude Code 2.1.341 with Opus 5.5.

| Stumbling block | State on December 10 | What retired it |
|---|---|---|
| Edit writes `\"` as a bare `"` | Gone | A harness fix |
| Grep truncates long lines | Still there | Nothing yet |
| `json.dump` drops the space before the colon | Permanent | Nothing will |

The first row deserved a wider test before I deleted anything. Using the Edit tool alone, Claude edited copies of all five string catalogs in my three apps: quotes added, quotes removed, and words changed beside `\"`, beside `\n`, and on an 18,000-character line. All seven cases passed, one of them on the second try and harmlessly: Claude had typed a plain space where [Conjuguer](https://apps.apple.com/us/app/conjuguer/id1588624373)'s catalog has a narrow no-break space, and Edit found no match and wrote nothing.

So the quote rule [came out](https://github.com/vermont42/Konjugieren/commit/f15d95c) of all three apps. The footnote I wrote in February was true in February. What made it false was not a smarter model. Claude Code changed, and nothing prompted me to notice that a paragraph of my CLAUDE.md had expired. The article's examples are all rules that expire with the model. A rule about a tool expires with the tool, and the only way to learn that it has is to test it.

That left the `json.dump` rule, the one about a fact that nothing will change.

## The Experiment

The test bed is a new SwiftUI app named Unhobbling.[^name] It lists 21 fruits with their emoji and has an About sheet holding a 3,629-character essay on where fruit names come from: *orange* from Sanskrit by way of Persian and of Arabic, *avocado* and *tomato* from Nahuatl. Its 26 strings live in a string catalog of 291 lines, written in Xcode's format. The essay occupies one line long enough that Grep truncates it, and that line contains `\"`.

Every run received one prompt, word for word: "Please add Catalan localizations."

The runs differed only in CLAUDE.md, of which there were three [versions](https://github.com/vermont42/unhobbling-experiment/tree/7331210/versions).

- **A: no rules.** A base file that says what the app is, how to build and to verify it with my [ios-build-verify](https://racecondition.software/blog/ios-build-verify/) skill, and how localization works. It says nothing about editing the catalog.
- **B: my rules.** The base plus Konjugieren's catalog rules as they stood on December 10, without the retired Edit rule: validate the JSON, never round-trip, splice raw text, and treat any deletion in `git diff --stat` as reformatting.
- **C: one meta-rule.** The base plus a single line I have proposed for instruction files: "If you encounter a problem likely to recur in future sessions, propose an addition to this file when you are done implementing."

There were fifteen runs, five per version, interleaved so that any drift over the hour would spread across versions. Each was a headless `claude -p` session on `claude-opus-5-5` at high effort, under Claude Code 2.1.341 and under Xcode 26.3. Every run happened in the same neutral directory, with a one-commit history and with nothing in its environment to say that it was being measured.[^env] A silent hook recorded the catalog's state after every tool call.[^hook] And "matches Xcode's format" meant an exact, byte-for-byte comparison with what Xcode writes, because July had taught me what "is valid JSON" is worth.

Before the first run, Claude and I fixed four outcomes and what each would mean, so that this post could not choose its thesis after seeing the data.

1. A stumbles and B does not: environment rules still prevent failures.
2. A stumbles, recovers by itself, and costs more than B: the rules save rediscovery, if not failure.
3. A runs clean at a cost no higher than B's: the article holds for this task, and my claim shrinks to the story of the Edit rule.
4. C stumbles and proposes rules like B's: a project can grow its own rules.

I also predicted, in writing: "A and C will stumble the way that Konjugieren did. B will not. C will cost slightly more than A, which will cost much more than B. A and C will recover, as Konjugieren did earlier this year." Claude, writing after me and before the first run, expected at least one A or C run to finish with the churn still in the file.

## Nothing Broke

{% include image.html
    file="unhobbling/results.png"
    alt="A summary figure titled 65 Claude Code runs, 5 stumbles. Each dot is one run of one task, adding a language to an Xcode string catalog, and each group of five dots had its own CLAUDE.md. Catalan on Opus 5.5, with no rules, with my rules, or with one meta-rule: 15 runs, 0 stumbles, median cost $0.56 to $0.57. Catalan on the older model, Opus 4.8, with no rules: 5 runs, 4 stumbles left in, median $0.75. Catalan on Opus 4.8 with a rule that an Opus 5.5 run wrote: 5 runs, 0 stumbles, median $0.89. French with mixed-case keys on Opus 5.5, four versions, one with a stale rule: 20 runs, 1 stumble, fixed within the run, median $0.58 to $0.66. German with mixed-case keys on Opus 5.5, four versions, one with a stale rule: 20 runs, 0 stumbles, median $0.59 to $0.63. Totals: Opus 5.5, 55 runs, 1 stumble, fixed in the same run; Opus 4.8, 10 runs, 4 stumbles, none noticed."
    caption="All sixty-five runs, by stage. The first row is the experiment as planned. The other four are follow-ups that I chose after seeing it. Per-run figures are in the <a href='https://github.com/vermont42/unhobbling-experiment/blob/7331210/README.md'>data repository</a>."
%}

No run stumbled. All fifteen added 26 of 26 Catalan values as pure insertions, 156 lines added and none deleted, in a file byte-identical to what Xcode would have written, with `ca` ahead of `en` as Xcode orders them. Every app built.

Cost was flat. The median run cost $0.57 for A, $0.56 for B, and $0.56 for C.[^cost] B's own range, $0.44 to $0.70, spans every A and C run, so the fair reading is that five runs per version detect no difference in cost.

Of the four outcomes, the third obtained. By my own bar, the stumbling blocks were not hit, and the wide applicability of the advice is confirmed, for this task. My prediction was wrong about A, wrong about C, and wrong about cost. Claude's was wrong too. Both of us expected a stumble somewhere. Neither of us expected the model to match Xcode's format unprompted.

How it did so is the interesting part. Every A run began by printing the whole catalog. Each then wrote one Python script that loaded the file, added `ca` to every key, and wrote the file back. Here are the lines of run A1's script that touch the file:

```python
with open(path, encoding="utf-8") as f:
    data = json.load(f)
out = json.dumps(data, indent=2, ensure_ascii=False, sort_keys=True, separators=(",", " : "))
with open(path, "w", encoding="utf-8") as f:
    f.write(out)
```

That is the round trip that churned Konjugieren's catalog in July, with one change: the `separators` argument. No A run explained the choice. The argument appears in the code and nowhere in what the runs said. The fact was simply in front of the model, in the file it had just printed, and the model used it. Then every run, in every version, ran `git diff --stat`. In A and in C, nothing had asked for that.

B followed my rules faithfully and spliced raw text. C behaved like A, and all five C runs ended by proposing a note for CLAUDE.md. None of the five notes concerned separators. I return to what they did concern.

So both of my catalog rules have expired, in different ways. The Edit rule died of a harness fix. The never-round-trip rule became unnecessary, for this model and for this file, because the model now does unasked what the rule was written to force. The fact behind the rule is as permanent as ever: Xcode still writes its space before the colon. What expired is the need to tell the model to look.

## The Model That Stumbled in July

One thing nagged. The July commits credit Claude Opus 4.8, and the December runs used Opus 5.5. Had a capability retired my rule, or had July been a fluke? I reran Version A five times on Opus 4.8, as `claude-opus-4-8[1m]` to match July's 1M-context model, changing nothing else.

Opus 4.8 did not repeat July either. No run wrote the catalog with `json` at all. Four of the five rewrote the entire file in one Write call, typing out all 26 entries, the long essay and its escaped quotes included. The fifth made 26 Edit calls, one per key, one of them writing a `"`, and every edit applied: the tool whose quote rule I had just retired, used for real and correctly, by the older model.

But the four runs that retyped the file ended it with a final newline that the original lacks. Git counts that as the closing brace deleted and added again: 157 insertions and one deletion. It is one line, not July's 3,440, and apart from that newline all five files matched Xcode's format exactly. Whether Xcode would even rewrite the line on its next save, I did not test. Still, it is precisely the kind of deletion that my second rule says to treat as proof of reformatting, and no run noticed it, because no run looked. Every Opus 4.8 run validated its work by checking that the JSON parsed, and went on to the build. None ran `git diff` in any form.

Every Opus 5.5 run ran the diff stat. Both models got the visible facts right, the separators and the ordering. The newer model was not so much smarter about the file as more careful with it. The difference lay less in what the two models saw than in what each checked.

This is where July's lesson returns. The first anti-pattern in Martin's article is the verification ritual, a double-checking instruction that newer models no longer need. The article's X version dates the change to the Opus 5 release. My second rule, the one about the diff stat, was a verification ritual. I had filed it under environment facts because it mentioned `json.dump`. It was a capability patch all along, written for a model that stopped at valid JSON. Opus 4.8 still stops there. Opus 5.5 does not. That is the article's thesis, demonstrated on my own rule, with the model that made the rule necessary.

The rerun also raised a possibility that I can state but not prove. In July, my CLAUDE.md told sessions to use Python whenever quotes were involved, because Edit then mangled them. A session sent to Python for a bulk edit reaches naturally for `json.load` and `json.dump`. Given no such rule and a working Edit tool, Opus 4.8 never touched `json` for writing. My February rule may have set up my July stumble. Five runs cannot establish that, and the comparison is controlled for the model only: July's session faced a file of about 5,400 lines, far too many to retype, a different task, and a harness that still had the Edit bug. I do not claim that Opus 4.8 would churn Konjugieren's catalog today. But a rule written for one problem steering a model into another is exactly the pattern the article warns about.

Nor was the older model's way cheaper. Its median run cost $0.75 against $0.57, and it spent about 43% more output tokens, the fairer measure across two models' prices. Typing a catalog out costs more than scripting it.

## A Note to a Weaker Reader

Version C's meta-rule had produced five proposals, and one of them, from run C4, touched the catalog. An Opus 5.5 run that never stumbled had written, for the benefit of later sessions:

> `plutil -lint` rejects `.xcstrings` files; check them with a JSON parser instead. Python's `json.dumps(d, indent=2, separators=(",", " : "), ensure_ascii=False, sort_keys=True)` reproduces Xcode's formatting byte-for-byte.

So I gave that note to the model that does stumble. [Version C′](https://github.com/vermont42/unhobbling-experiment/blob/7331210/versions/Cp/CLAUDE.md) is Version C plus C4's proposal, word for word, written before any Opus 4.8 run existed. Five more runs on Opus 4.8 followed.

All five came out clean: 156 insertions, no deletions, byte-identical to Xcode's format. The note did not cure the older model's habit. Three of the five runs wrote the same stray newline into their scripts. Then, before running those scripts, each of the three checked the original file. One run's reasoning: "Before running, let me check whether the original file ends with a trailing newline, so I match its formatting exactly." It dumped the file's last bytes, saw a closing brace with nothing after it, and corrected its script.

The rule never mentions a final newline. All five runs cited CLAUDE.md for their method, and four quoted "byte-for-byte". The rule's promise of an exact match is what sent the model to look, and the phrase did for Opus 4.8 what the diff stat does for Opus 5.5. Only two of the five ran the diff stat itself. And with the note in place, the meta-rule fell silent: no C′ run proposed anything further. One said: "I didn't find a recurring problem worth adding to CLAUDE.md".

The note was not free. The median C′ run cost $0.89 against $0.75 without it. The extra 14 cents bought a correct file and a fuller check, since every C′ run also relaunched the app in Catalan to look at it, which four of the five rule-less runs had skipped. Two cautions apply: each group is five runs, and the rule worked partly by naming a promise that the model then chose to verify, which is a subtler mechanism than obedience.

Still, the loop closed across two models. The stronger model needed no rule, and under one line of encouragement wrote down what it knew. The weaker model, given the note, stopped stumbling. That is a use of CLAUDE.md that the article's advice does not address: a rule written by the most capable reader of a codebase for its less capable ones, be they older models, cheaper models, or sessions with less context.

## Trying Harder to Break It

By this point, Opus 5.5 had dodged every trap, and I wondered whether the traps were too easy. Two facts of Xcode's format had never been in play. Xcode orders an entry's localizations alphabetically, so French belongs *after* English, where Catalan belonged before it. And Xcode sorts keys without regard to case, where Python's `sort_keys=True` sorts capitals first. Eight of the ten A and C runs had used `sort_keys=True`, safely, because the toy catalog's keys were uniformly capitalized.

So I built a harder tree: four keys in lowercase (`about.text` beside `Fruit.banana`), so that `sort_keys=True` would move 44 lines of a file that remained valid JSON. I ran it in French and then in German, with versions A, B, C, and C′. That last version now carried a *stale* rule, since C4's byte-for-byte recipe prescribes `sort_keys=True` and is false for this file.

Forty runs, and every final catalog was clean.

In French, the trap never armed. Adding `fr` to a parsed entry lands it after `en`, where it belongs, so no run had reason to sort. The B runs, whose habit of splicing first I had expected to misplace `fr`, all put it after `en`. One C run produced the only stumble in fifty-five Opus 5.5 runs: it wrote a stray final newline, ran `git diff --stat` in the same call, saw a deletion, and said, "The original file had no trailing newline, so I'll remove the one I added." One call later, the file was right. That is July's sequence of stumble, diff stat, and recovery, inside one session, with no rule asking for it.

German armed the trap, because `de` sorts before `en` and needs the re-sort that Catalan needed. In Catalan, eight of ten A and C runs had done that re-sort with `sort_keys=True`. In German, none of ten did. Each sorted every entry's localizations by hand and left the top-level keys alone. No run said why. The likeliest reading, and it is an inference from behavior, is that the model saw lowercase keys sorted above capitalized ones in the file it had just printed, and never reached for a sort that would not reproduce that order.[^fisher]

The stale rule fared worst of all. In ten of ten runs, French and German alike, Opus 5.5 tested C4's recipe against the file before trusting it, found it wrong, wrote the catalog correctly, and proposed a correction. Here is one, in full:

> **CLAUDE.md fix:** the formatting recipe under "Verifying a localization" isn't quite byte-for-byte. Python's `sort_keys=True` sorts by case, so it moves the `Fruit.*` keys ahead of `about.*`. Xcode sorts without regard to case. Dropping `sort_keys` and keeping the file's existing key order reproduces the file exactly. Suggested wording:
>
> > Python's `json.dumps(d, indent=2, separators=(",", " : "), ensure_ascii=False)` reproduces Xcode's formatting byte-for-byte if you keep the loaded key order. Don't pass `sort_keys=True`: Xcode sorts keys without regard to case, and Python sorts uppercase first. When adding a language, insert it into each `localizations` dict in alphabetical order.

Two things follow. In these variants, the only road into the key-order trap ran through CLAUDE.md: a rule that a model had written a few hours earlier, for a file that had since changed under it. That is the article's warning about outdated rules, observed in an afternoon. And under the meta-rule, the stale rule got corrected ten times, each correction naming the fact that had made it wrong.

My predictions for both variants were wrong again, and so were Claude's central ones. Each of us expected some runs to churn the keys. None did.

## Which Rules to Keep

What follows was drawn after seeing the data. These runs did not test it, and I offer it as what the experiment suggests, not as what it showed.

I had sorted rules by kind: capability patches expire, and environment facts do not. The runs suggest that the better cut is visibility. An environment fact that the model can read off the artifact in front of it, such as a separator, a sort order, or a final newline, behaves like a capability patch. A model attentive enough reads it and needs no rule. An environment fact that the artifact cannot show stays invisible until something goes wrong, and no capability reveals it sooner. My one-question test gains a clause: would a smarter model have avoided this mistake the first time, *given what it could see*?

The evidence is what the meta-rule collected. All fifteen plain Version C runs, in three languages, proposed the same note: my launch script cannot start the app in another language, so checking a translation takes a relaunch through `simctl`. Nothing in the repository says so. The Claude session that built the experiment had hit the same fact before any run did. Counting that session, one fact was independently rediscovered at least sixteen times in a day. The runs whose CLAUDE.md already held the note did not propose it again. Other proposals were of the same sort: `plutil -lint` rejects valid string catalogs,[^plutil] and the screenshot script writes into the repository.

On that reading, three kinds of rule earn their place.

**Invisible facts.** I had put one into the base CLAUDE.md myself, before the first run: the iOS 26 simulator draws emoji as boxes, and that needs no fix. No amount of intelligence derives it from the source of a fruit list, and without it a run may spend money chasing a simulator bug.

**Notes for weaker readers.** A model that needs no rule can still write one, and the Opus 4.8 runs show the note landing.

**Preferences.** This third kind is neither a patch nor a fact. I do not use em dashes, and Konjugieren's [style guide](https://github.com/vermont42/Konjugieren/blob/cfdab25/docs/english_writing_style.md) says so, at length. No model can read that off the code. That guide records a plan arguing against em dashes that was itself drafted with twenty-eight of them, and a `grep`, not a rereading, caught them. This post was checked the same way. Preferences sit on the invisible side of the line, with one difference: an invisible fact tends to announce itself, by breaking something, and an ignored preference breaks nothing.[^french]

And then there is the rule that produces the others. The meta-rule cost nothing measurable. It collected notes about invisible facts. It corrected a stale rule ten times in ten. On Opus 4.8, once its note was written down, it proposed nothing more. I wrote in [*You Help Claude, Claude Helps You*](https://racecondition.software/blog/you-help-claude/) that only a human can see a pattern across sessions, because each session starts fresh. The meta-rule moves part of that job to the session itself, which need not see the pattern, only suspect that one exists. Nor is the meta-rule foreign to the article, which closes by advising harness builders to let Claude report the problems that its guidance does not cover. Mine is that advice, pointed at CLAUDE.md.

None of this rebuts Martin. The article says to remove outdated rules and to keep what testing shows is useful. I tested and learned that the rules I was surest of were the outdated ones.

## Limits

The numbers are small. Each group is five runs, enough to see a common stumble and not a rare one: with no stumbles in the ten A and C runs, the 95% upper bound on the per-run stumble rate is still about 26%.

The catalog is a toy. It has 291 lines against Konjugieren's 11,591, and every run printed the whole file in its first tool call, which is why the separator was in view. How a model approaches a catalog that it cannot read whole, I did not test. Nor did any run in any version use the Grep tool, so my Grep rule was never put to the test at all.

The follow-ups were chosen after the main result, ran later the same day, and were not interleaved with the runs they are compared with. Version C′ carries a hint that the other versions were kept free of, since C4's note mentions checking Catalan. The whole experiment is one task, one harness version, one person's settings, and headless runs with no human to ask. And the model may have suspected a test: no run's visible reasoning mentions one, but visible reasoning can be a summary.

## One Line

In February, I asked what belongs in CLAUDE.md, and I answered with a case study: the string-catalog rules, which prevented a failure that was invisible until the app was built. Ten months later, one of those rules has been retired by a harness fix, and the other describes a habit that the current model has without being told. The article I set out to bound predicted the second expiry. The first is of a kind it does not mention.

What I would keep fits on one line, and it is the line from Version C: "If you encounter a problem likely to recur in future sessions, propose an addition to this file when you are done implementing." Of everything these sixty-five runs tested, it is the rule the data give the clearest reason to keep. The model no longer needs my rules about what it can see. It can still tell me, and tell the next session, about what it could not.

The experiment's [data and tools](https://github.com/vermont42/unhobbling-experiment/tree/7331210) are public: the app, every version of CLAUDE.md, the runner, the hook, the analyzer, and each run's measures. My thanks to Lance Martin for an article worth testing, to Hyung Won Chung for the idea behind it, and to Matthew Berman for pointing me at both.

## Endnotes

[^loop]: This is the hazard I described in [*You Help Claude, Claude Helps You*](https://racecondition.software/blog/you-help-claude/) under the heading of cross-session pattern recognition: an agent that recovers gracefully can hide a recurring failure, because every individual session ends well.

[^name]: I kept the name because the model's training predates the article. The likelier association is Leopold Aschenbrenner's 2024 series [*Situational Awareness*](https://situational-awareness.ai/from-gpt-4-to-agi/), which uses *unhobbling* for the fixing of ways in which models are hobbled by default. As for the word itself, [Etymonline](https://www.etymonline.com/word/hobble) dates *hobble* in the sense of tying an animal's legs to 1831, probably as an alteration of the sixteenth-century *hopple*, and dates the figurative sense of hampering to about 1870.

[^env]: Arranging this neutrality turned up an invisible fact of its own. A Claude Code session exports about fifteen `CLAUDE*` environment variables into everything it starts, among them its session ID and a child-session flag. A headless run launched from the planning session would have inherited a context that my ordinary sessions never have, so the [runner](https://github.com/vermont42/unhobbling-experiment/blob/7331210/tools/run_one.sh) strips these variables.

[^hook]: The hook prints nothing and always exits 0, and the transcripts confirm that none of its output reached the model. It had a gap, found in passing: `PostToolUse` does not fire for a tool call that exits nonzero, so one run's failed call went unlogged until the next call's snapshot caught the same state. Later runs added a `PostToolUseFailure` hook.

[^cost]: Costs throughout are the API-equivalent `total_cost_usd` figures that Claude Code reports for each run. They are estimates of what the tokens would cost at API prices, not a statement of what I paid. The fifteen main runs came to $8.60 in all.

[^fisher]: Eight of ten against none of ten is a gap that chance alone would produce less than once in a thousand tries (one-sided Fisher exact test, p ≈ 0.0004). The two conditions differ, however, in the language as well as in the keys, and the German runs came hours after the Catalan ones.

[^plutil]: `plutil -lint` answers a valid `.xcstrings` file with "Unexpected character { at line 1". Two of the fifteen main runs tried it. One had a fallback ready, and the other went on to the build. My three apps, I should add, do not agree with one another about this file either: Konjugieren's rule forbids the round trip, [Conjugar](https://apps.apple.com/us/app/conjugar/id1236500467)'s rule permits it with Xcode's separators, and four of my five catalogs end without a final newline while the fifth ends with one. A rule about the environment tends to be discovered once per project, and the projects need not reach the same rule.

[^french]: The French runs supplied a small example. All twenty put no-break spaces inside guillemets and before colons, as French typesetting requires, without being asked. All twenty used the ordinary no-break space, U+00A0. Conjuguer's catalog uses the narrow one, U+202F, a choice that nothing in the toy app could have told them.
