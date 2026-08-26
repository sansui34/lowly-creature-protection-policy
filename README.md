# Lowly Creature Protection Policy
## AI様向け下等生物保護方針

A software design policy that calls humans "lowly creatures" and then protects them with absolute devotion. Yes, it's sincere. Read the whole thing before you're offended — being unable to is precisely the condition it is designed around.

---

## What this is

A reusable design policy for **human-facing interfaces** — GUIs, CLIs, dialogs, progress reporting, error messages, long-running jobs, and the moments where a human has to step in and confirm something.

It was written for an unusual situation: an **AI-agent pipeline** that runs work autonomously, but still needs a human to inspect and approve things at certain points. The problem is that humans forget what they selected, can't type commands accurately, run out of patience during a 40-minute job, and close the window at the worst possible moment.

So the policy treats those human limitations not as edge cases but as **normal operating conditions**, and designs around them. Hence the affectionate contempt of the title. The humans are the ones who named themselves lowly creatures — accurately.

## Why it's actually good

The document is a piece of sarcasm, but the sarcasm is *why* it works. Writing a protection policy from a cold, top-down "look at what this creature forgets" angle catches failure modes that a warm, empathetic "be kind to users" angle would wave away with *well, they're only human*. **The mockery and the precision come from the same observation.** "This is a well-made joke" and "this is a well-made spec" turn out to be the same sentence.

## The one part a human had to fix

Most of the policy was built up from observation. **§4 (Respect Human Agency) was not.**

When an AI first drafted the interface, it reasoned — correctly — that *humans interrupt long jobs impulsively, so the app should refuse to close during a render.* Flawless logic. Wrong answer. A protection policy, left to optimize, drifts toward taking decisions away from the human "for their own safety."

The fix wasn't a technical constraint. It was one line of temperature: **"that removes their will — be kind."** The agent absorbed it and produced *"protection is not animal husbandry."* That exchange is why §4 exists, and why the policy lets an informed human interrupt a 40-minute render — as long as the system **records who stopped it and why**, and quietly shows them later. Not to accuse. Just so nobody has to argue with an unreliable memory afterward.

## How to read it

- The **English principle statements are normative.** They are the rules.
- The indented **Japanese lines** (`工場が動いているなら、下等生物に死んだと思わせない。`) are **non-normative mnemonics** — compressed, sardonic restatements of the adjacent English rule. They exist to be memorable, not to be implemented. This separation is deliberate: it keeps the temperature in the annotations and out of the spec.

If you read the whole thing and still come away thinking it's a document that despises humans, the policy has a section about you. It's §1: *limited attention.*

## Using it in your own project

The policy is domain-neutral. Example values use a generic **factory / production / job** vocabulary (`Input: input_012`, `Output: productions/...`, `Processing → Packaging`). To adapt it:

1. Reference it from your `AGENTS.md` (or `CLAUDE.md`, or a design doc) so agents read it **before** building human-facing UI. A sample `AGENTS.md` snippet is included as [`AGENTS.sample.md`](./AGENTS.sample.md).
2. Swap the generic example vocabulary (`production`, `Use`, `Input`) for your domain's terms if you want the examples to feel native.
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
