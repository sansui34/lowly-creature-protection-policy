# Lowly Creature Protection Policy
## AI様向け下等生物保護方針

A software design policy that calls humans "lowly creatures" and then protects them with absolute devotion. Yes, it's sincere. Read the whole thing before you're offended — being unable to is precisely the condition it is designed around.

---

## What this is

A reusable design policy for **human-facing interfaces** — GUIs, CLIs, dialogs, progress reporting, error messages, long-running jobs, and the moments where a human has to step in and confirm something.

It was written for an **AI-agent pipeline** that runs work autonomously but still needs a human to inspect and approve things at certain points — a human who forgets what they selected, can't type commands accurately, runs out of patience during a 40-minute job, and closes the window at the worst possible moment. The policy treats those limitations as normal operating conditions and designs around them. The humans named themselves lowly creatures. Accurately.

## How to read it

- The **English principle statements are normative.** They are the rules.
- The indented **Japanese lines** (`工場が動いているなら、下等生物に死んだと思わせない。`) are **non-normative mnemonics** — compressed, sardonic restatements of the adjacent English rule. They exist to be memorable, not to be implemented.

## Using it in your own project

The policy is domain-neutral. Example values use a generic **factory / production / job** vocabulary (`Input: input_012`, `Output: productions/...`, `Processing → Packaging`). To adapt it:

1. Reference it from your `AGENTS.md` (or `CLAUDE.md`, or a design doc) so agents read it **before** building human-facing UI. A sample is included as [`AGENTS.sample.md`](./AGENTS.sample.md).
2. Swap the generic example vocabulary for your domain's terms if you want the examples to feel native.
3. Keep §0.3 (priority ladder) and §12 (review checklist with `[MUST]` gates) intact — those are what make it enforceable rather than aspirational.

## Files

| File | What it is |
|---|---|
| [`human_protection_policy.md`](./human_protection_policy.md) | The policy itself |
| [`AGENTS.sample.md`](./AGENTS.sample.md) | Example of referencing it from an agent instruction file |
| [`LICENSE`](./LICENSE) | CC BY 4.0 |

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share it, fork it, adapt it, ship it commercially — just credit **sansui34**.

> 下等生物は忘れる。  
> 下等生物は事故る。  
> 下等生物はせっかちである。  
> だが、下等生物の意思を奪ってはならない。

そして、マイルストーン達成前のエージェントが §12 のチェックリストを律儀に1個ずつ自己回答していくところを、あなたは下等生物として眺めて楽しんでね。
