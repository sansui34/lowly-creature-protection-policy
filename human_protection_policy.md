# Human Protection Policy / 下等生物保護方針

Version: 0.2.0-draft  
Scope: Human-facing software, automation, AI-assisted development, operational tools, GUIs, CLIs, workflows, and long-running processes.

---

## 0. How to Use This Document

### 0.1 When this policy applies (read before starting)

Read this document **before writing code** whenever a task touches any of:

- GUI, TUI, CLI, or web frontend;
- forms, dialogs, wizards, or multi-step flows;
- progress reporting for any operation that may take noticeable time;
- delete / overwrite / discard / interrupt / cancel behavior;
- error messages shown to a human;
- persisting, autosaving, or restoring operator state;
- long-running, resumable, or concurrent operations.

If unsure whether a task qualifies, assume it does.

### 0.2 Normative status

The **English principle statements are normative**. They are the rules to implement and to check against.

The indented Japanese lines (e.g. `工場が動いているなら、下等生物に死んだと思わせない。`) are **non-normative mnemonics** — compressed restatements of the adjacent English principle. They exist to make the rule memorable, not to add new requirements. When they appear to conflict with the English text, the English text governs.

### 0.3 Priority when principles conflict

Principles here can pull against each other (e.g. preventing accidental loss vs. respecting an informed decision). When they conflict, resolve in this order:

```text
1. Correctness / data safety
   (never silently corrupt, lose, or double-produce real artifacts)
2. Informed human agency
   (an informed operator may override protective behavior — §4)
3. Recovery over confirmation
   recoverability > autosave/draft > undo > confirmation dialog  (§3.2)
4. Reduce human time and memory load
   (§2.3, §2.4, §2.5)
5. Convenience / fewer clicks
```

A lower item must not defeat a higher one. For example: do **not** silently block an informed operator (2) merely to avoid writing an undo path (3); but do **not** offer an override (2) that would corrupt canonical data (1).

---

## 1. Purpose

Humans have limited attention, limited short-term memory, limited patience, finite time, and a tendency to make accidental mistakes.

These are not exceptional failure cases. They are normal operating conditions.

Software and automation intended for human use must therefore be designed so that humans do not need to:

- remember information the system can remember;
- infer state the system can display;
- guess whether a process is still running;
- reconstruct context after errors;
- repeat completed work unnecessarily;
- lose work because of predictable accidental actions;
- surrender informed control merely because automation is running.

The purpose of this policy is to treat human limitations and human agency as explicit design constraints.

---

# 2. Core Principles

## 2.1 Do not make humans guess

Avoid workflows where the operator must infer hidden state, remember what was previously selected, or guess what an action will do.

Prefer visible current selections, explicit state and status, sensible defaults, clear labels, immediate validation, human-readable names in addition to internal IDs, and previews or summaries of what will be used before execution.

If the system already knows something relevant to the operator, the default should be to show it rather than require the operator to remember or infer it.

> 工場が表示できることを、下等生物に推測させない。

## 2.2 Never look frozen while working

Any operation that may take noticeable time must provide visible feedback.

If meaningful percentage progress is available, show it. If precise progress is unavailable, report the current phase or activity at reasonable intervals.

Examples:

```text
Validating inputs
Resolving sources
Preparing assets
Planning
Processing
Packaging
Verifying output
Writing metadata
Completed
```

Elapsed time alone is useful but is not a substitute for accurate phase information.

Whenever possible, also expose useful live evidence such as the current production/job ID, output directory, current stage, currently processed item, output file size, or number of completed items.

A process that is still working should not appear indistinguishable from a hung process.

> 工場が動いているなら、下等生物に死んだと思わせない。

## 2.3 Respect limited short-term memory

Do not require humans to memorize identifiers, paths, previous selections, previous results, or context from another screen when the system can carry that context forward.

Prefer preserving selections between related steps, autosaving safe operator state, restoring drafts after restart, showing recent/current inputs alongside results, remembering useful last-used state, summarizing important inputs and outputs at completion, and preserving valid context after failure.

Example completion summary:

```text
Use: standard
Input: input_012
Assets: 2
Variant: 3
Output: productions/...
```

Do not assume the operator will remember why an operation stopped.

Record whether termination was caused by the operator, the system, an error, or external interruption.

> 下等生物が「なんで止まったんだっけ」を覚えている前提で設計しない。

## 2.4 Human time is a scarce resource

Humans are finite-lived and therefore reasonably impatient.

Avoid unnecessary waiting, repeated work, repetitive confirmation, redundant configuration, and manual bookkeeping.

When work cannot be made faster, make waiting understandable and interruptible where practical.

Prefer immediate visible response to actions, background-safe work where architecture permits, resumable operations, reuse of completed work, useful progress updates, and avoidance of unnecessary reprocessing.

A technically correct automation that saves machine effort but wastes human time may still be a design regression.

> 下等生物を無意味に待たせない。

## 2.5 Minimize unnecessary decisions

Do not ask humans to choose values the system can determine safely, reproducibly, and transparently.

Expose configuration when it is genuinely useful, but provide sensible defaults for ordinary operation.

A preferred workflow is:

```text
Choose meaningful inputs
→ choose intent/use when necessary
→ start
→ inspect result
→ reroll/retry if desired
```

Automation should reduce human bookkeeping rather than merely move it to a different screen.

---

# 3. Accidental Loss Protection

## 3.1 Assume humans will make operational mistakes

Humans may accidentally close a window, navigate away, start another operation, overwrite something, delete something, forget to save, select the wrong item, forget what they selected, click twice, interrupt a process, or misinterpret a status message.

Design for these cases explicitly.

## 3.2 Prefer recovery over confirmation

Protection priority should generally be:

```text
Make the operation recoverable
→ autosave safe state
→ preserve drafts/context
→ provide Undo
→ use atomic writes/backups
→ require confirmation when loss is still unavoidable
```

Confirmation dialogs are the final defense, not the primary safety mechanism.

A design should not rely on “確認したので、消えても自己責任です” when recovery could reasonably have been provided.

## 3.3 Confirm genuinely destructive or irreversible actions

For genuinely critical operations, require explicit confirmation before irreversible or destructive state changes.

An action counts as **genuinely destructive / irreversible** when, after §3.2 recovery mechanisms have been considered, it still satisfies **any** of the following. Confirmation is required only when recovery could not reasonably be provided:

```text
Reversibility  : the system provides no undo, no restore-from-draft,
                 and no atomic-write backup for this action.
Reconstruction : recreating the lost state requires meaningful human
                 effort (re-selecting many inputs, re-deriving data
                 that cannot be recomputed, re-authoring labels/metadata).
Effort at risk : the action can discard human work that would take
                 more than a few seconds to redo.
Blast radius   : the action affects canonical/shared/persisted artifacts
                 rather than transient local UI state.
```

If none of these hold, the action is ordinary and reversible — do **not** confirm it (§3.2, §9). If in doubt, prefer making the action recoverable so that confirmation becomes unnecessary, rather than adding a dialog.

Examples that typically qualify: discarding unsaved edits or selections, deleting retained source assets, overwriting canonical artifacts, abandoning in-progress work when recoverable progress would be lost, replacing metadata that cannot be reconstructed, or leaving a workflow step while uncommitted user input would be lost.

The confirmation must explain what will actually happen — specifically, **what will be lost, what will remain safe, and whether it can be undone.**

Prefer:

> 「未保存の用途ラベル変更があります。破棄して移動しますか？」

over:

> 「本当によろしいですか？」

Do not add confirmation to ordinary reversible actions.

Excessive confirmation causes habituation and teaches humans to press OK without reading.

> 戻せる操作では邪魔をしない。  
> 戻せない操作では、一度止めて具体的に説明する。

---

# 4. Respect Human Agency

## 4.1 Protect humans from accidents, not from informed decisions

Safety must not become paternalism.

If a human clearly understands the consequence of an action, the system should normally allow the action unless there is a stronger technical or safety reason not to.

For example, when closing an application during production:

Bad:

```text
Production is running.
You cannot close this application.
```

Better:

```text
A production is currently running.

Closing now will interrupt this production.
The current unfinished output will not become a completed product.
Previously saved sources and completed productions will remain safe.

[Continue Production]
[Interrupt and Close]
```

The human must retain the final decision.

### 4.1.1 What makes a decision "informed"

"Informed" is a property the **system must supply**, not an assumption about the operator. An override may be offered only when, at the moment of decision, the system has stated in plain language:

```text
- what will happen / what will be lost;
- what will remain safe;
- whether the action can be undone or resumed.
```

The "Better" example above is informed; a generic `本当によろしいですか？` is not, because it asserts nothing specific. Because safety here depends on the quality of this text, treat that wording as a reviewable artifact: it must name concrete consequences, and it must be reviewed like code rather than filled with a placeholder. If the system cannot yet state the specific consequence, do not offer the override as "informed" — fall back to protecting the work.

> 下等生物保護は飼育ではない。

## 4.2 Record informed interruption as evidence

When the operator intentionally interrupts work, record that fact.

A production record should distinguish intentional operator interruption from crash/error/system failure.

Example:

```text
status: INTERRUPTED
interrupted_at: 2026-08-26T18:42:00+09:00
interruption_reason: operator_requested
interruption_source: gui_close
last_completed_stage: processing

operator_confirmation:
  action: interrupt_and_close
  confirmed: true
```

On the next startup, present a human-readable explanation such as:

> 前回のProductionは 18:42 に「中断して閉じる」が選択されたため中断されました。  
> 完成品は生成されていません。元素材と既存Productionは保持されています。

This protects against both software ambiguity and unreliable human memory.

---

# 5. Long-running Operations

## 5.1 Prevent accidental duplicate execution

If the current implementation cannot safely execute multiple concurrent operations, prevent accidental double-starts.

Protection should exist at more than one layer where practical:

```text
GUI control disable
+
controller/core guard
```

Do not rely solely on a disabled button.

Before starting worker execution, resolve the operator’s current selections into an immutable request/snapshot so later UI edits cannot silently alter an already-running job.

## 5.2 Do not permanently remove legitimate future capability

A concurrency guard should mean:

> “This implementation cannot safely run these operations concurrently.”

It should not silently become:

> “Humans are never allowed to run two productions.”

If future architecture supports safe queues, worker processes, or parallel production, the UI may expose those capabilities.

## 5.3 Closing during work

The preferred maturity path is:

```text
Current:
Continue
or
Interrupt and close

Future:
Continue in foreground
or
Continue safely in background
or
Interrupt and close
```

Background continuation should only be offered when an independent worker process/job queue makes it genuinely safe.

Do not pretend a daemon GUI thread can survive application termination.

---

# 6. Drafts, Context, and State

## 6.1 Preserve operator drafts

Selections that represent meaningful human effort should be treated as draft state.

Examples include selected source assets, selected production use, selected config, unsaved labels, production input set, and last working location.

Where practical, autosave them, restore them on restart, warn only about items that can no longer be restored, and distinguish applied/saved state from pending draft state.

## 6.2 Preserve context after failure

When an operation fails, keep valid selections, completed prior work, error context, and a clear explanation of what remains safe and what can be retried.

Avoid forcing the operator to rebuild the entire task from memory.

---

# 7. Errors and Diagnostics

Human-facing errors should answer three questions:

```text
What failed?
What is still safe?
What can I do next?
```

Raw tracebacks may be available for debugging, but must not be the only operator-facing message.

Good example:

```text
Processing failed while packaging the final output.

Safe:
- source inputs are unchanged
- selected assets remain in the library
- job_plan.json was preserved

Next:
- review the processing log
- retry the same production
```

---

# 8. Output and Location Transparency

Do not make humans infer where output will appear.

Before execution, show the resolved destination when practical.

During execution, show the allocated production/job directory as soon as it exists.

After completion, provide direct access to the final artifact, metadata, plan/log, and output directory.

Protected or inappropriate output destinations should be warned about or rejected according to project policy.

Human-readable summaries should not expose only internal IDs or raw paths when better labels are available.

---

# 9. Undo and Reversibility

For ordinary mutable operations, prefer Undo over repeated confirmation.

Good candidates include label edits, selection changes, non-destructive metadata edits, and reversible UI state changes.

After a batch change, a compact affordance such as:

```text
3 assets updated with standard
[Undo]
```

is often better protection than asking for confirmation before every change.

---

# 10. UI Summary Visibility

Important final inputs should remain visible during ordinary operation.

For production workflows, prefer always-visible summaries such as:

```text
Input: input_012
Use: standard
Selected assets: 3
Output: productions/...
```

Do not rely only on transient selection colors, previous screens, or hidden state.

---

# 11. Architectural Rule

Human protection should not exist only in the GUI.

Where a safety property matters to correctness, enforce it in the core/controller layer as well.

Examples include duplicate production-start guards, atomic metadata writes, immutable production request snapshots, interruption state recording, protected output validation, and usage accounting.

GUI protections improve usability. Core protections preserve correctness. Both may be necessary.

---

# 12. Review Checklist

Before considering a human-facing feature complete, answer each question below **explicitly, one by one** — do not summarize the checklist as "handled." Items marked **[MUST]** are correctness/safety gates; any single unmet [MUST] makes the feature **incomplete** regardless of test results.

1. Does the operator have to remember anything the system already knows?
2. Is any important state hidden or ambiguous?
3. Can a working process look frozen?
4. **[MUST]** Can an accidental click destroy or discard meaningful work without recovery?
5. Is recovery possible instead of confirmation?
6. Is confirmation reserved for genuinely consequential actions (§3.3 criteria)?
7. **[MUST]** Can the human intentionally override protective behavior after being *informed* (§4.1.1)?
8. **[MUST]** If work stops, will the system record why (operator / error / system)?
9. **[MUST]** Can duplicate actions accidentally run concurrently (§5.1)?
10. Are output location and final inputs visible?
11. Will a restart unnecessarily erase meaningful operator context?
12. Does the automation actually reduce human time and effort?

Threshold: any unmet **[MUST]**, or **three or more** unmet non-MUST items, means the feature is incomplete even if its functional tests pass. When items pull against each other, resolve using the priority ladder in §0.3.

---

# 13. Short Form

> Do not make the human remember what the system can remember.  
> Do not make the human guess what the system can show.  
> Do not make the human wonder whether the system is still alive.  
> Do not waste finite human time unnecessarily.  
> Protect humans from accidents, not from informed decisions.  
> Record who stopped an operation and why.  
> Prefer recovery and Undo over confirmation.  
> Use confirmation when loss is genuinely unavoidable.  
>
> 下等生物は忘れる。  
> 下等生物は事故る。  
> 下等生物はせっかちである。  
> だが、下等生物の意思を奪ってはならない。
