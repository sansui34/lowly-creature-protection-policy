# AGENTS.md (sample excerpt)

Below is an example of how to reference the Human Protection Policy from your
own agent instruction file (`AGENTS.md`, `CLAUDE.md`, a design doc, etc.).
Copy the section into your file and fix the path to wherever you keep the
policy.

The point is not just "go read it" — the reference embeds the concrete
actions (conflict resolution, recovery-first, checklist self-answer) so an
agent that skims the policy still can't skip the load-bearing parts.

---

## 人間向けインターフェイスの設計・実装

GUI / TUI / CLI / Web フロントエンド、フォーム・ダイアログ・ウィザード、
長時間処理の進捗表示、削除・上書き・破棄・中断・キャンセル処理、
人間向けエラーメッセージ、操作状態の永続化/復元、長時間・再開可能・並行処理 ——
これらのいずれかに触れる作業は、**着手前に `docs/human_protection_policy.md` を読むこと。**
該当するか判断がつかない場合は該当するものとして扱う。

実装中・完了前に、以下を必ず守る：

1. 原則が衝突したときは §0.3 の優先順位ラダーで解決する
   （correctness > informed agency > recovery>undo>confirmation > 時間/記憶負荷 > 利便性）。
2. 破壊的操作に確認を足す前に、§3.2 の復旧手段（autosave / draft / undo / atomic write）を先に検討する。
   確認ダイアログは最終防衛線であって一次手段ではない。
3. 情報を与えた上でのユーザー上書きを、過保護なブロックより優先する（§4.1 / §4.1.1）。
4. 完了前に §12 のチェックリストを1項目ずつ明示的に自己回答する。
   **[MUST] 項目が1つでも未達、または非MUSTが3つ以上未達なら、機能テストが通っていても未完成として扱う。**

「読んで理解したつもり」で着手しない。上記4を実際に文章で回答してから完了とすること。

---

## English version

If your instruction file is in English, use this equivalent:

Any task that touches a human-facing interface — GUI / TUI / CLI / web
frontend, forms, dialogs, wizards, progress reporting for noticeable-duration
operations, delete / overwrite / discard / interrupt / cancel behavior,
human-facing error messages, persisting or restoring operator state, or
long-running / resumable / concurrent operations — **read
`docs/human_protection_policy.md` before writing code.** If unsure whether a
task qualifies, assume it does.

Before considering the work complete:

1. Resolve conflicting principles with the §0.3 priority ladder
   (correctness > informed agency > recovery > undo > confirmation >
   time/memory load > convenience).
2. Before adding a confirmation to a destructive action, first consider the
   §3.2 recovery mechanisms (autosave / draft / undo / atomic write).
   A confirmation dialog is the last line of defense, not the first.
3. Prefer allowing an informed user override to a paternalistic block
   (§4.1 / §4.1.1).
4. Answer the §12 checklist explicitly, one item at a time. Any unmet
   **[MUST]**, or three or more unmet non-MUST items, means the feature is
   incomplete even if functional tests pass.

Do not start "having understood it." Actually write out the four answers
above before calling the work done.
