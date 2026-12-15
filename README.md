# 🧹 Workflow Packager — 工作流打包师

[![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-skill-blue)](https://hermes-agent.nousresearch.com)
[![Version](https://img.shields.io/badge/version-3.4.25-green)](./SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-orange)](./LICENSE)
[![中文](https://img.shields.io/badge/lang-中文-red)]()

> A meta-skill for Hermes Agent that audits your conversation history, identifies repetitive manual workflows, and packages them into reusable assets (Skills, Subagents, or Automations).

从对话历史和工作记录中挖掘重复性手动工作，评估打包价值，封装为可复用的 AI 资产。

---

## ✨ What It Does

| Phase | What happens |
|-------|-------------|
| **0. Inventory Baseline** | Full enumeration of all skills, cron jobs, subagent definitions, and memory items |
| **1. Evidence Gathering** | Scans session history, memory, user profile, and existing skills |
| **2. Pattern Recognition** | Scores each workflow across 9 dimensions: frequency, time cost, error rate, context burden, consistency, prompt prefix reuse, role-setting patterns, format preferences, cross-session theme continuity |
| **3. Candidate Evaluation** | Filters candidates against hard thresholds (≥2 occurrences, structured I/O, clear value, not already covered) |
| **4. Form Selection** | Picks the right asset type: Skill, Subagent, Automation, Extend, or Skip |
| **5. Create (增)** | Generates the asset file with proper structure, triggers, and boundaries |
| **6. Delete (删)** | Auto-removes zombie workflows (≥30d unused, zero references) |
| **7. Merge (合)** | Auto-merges duplicate skill pairs with content cross-validation |
| **8. Patch (改)** | Auto-fixes deficiencies in existing skills |
| **9. Summary** | Produces a 7-table report: created, deleted, merged, patched, skipped, needs-evidence, and managed-domain health |

### 🆕 v3.4.25 Highlights

- **The miss count was computed against today's expression, not the one in force then** — when a schedule's cron expression is edited inside the missed window, slots that only exist under the *new* expression are counted as "you missed N runs", so a job whose definition was simply changed mid-window shows a standing false alarm for runs that were never scheduled. The number is arithmetically right and factually wrong
  - 实证（脱敏）：某月报任务的表达式从「每月 1 号 10:00」改为「1–7 号 22:00」（周五门禁在提示词里），改期落在 12 月初的窗口里；回看式计数按新式回推出 7 个「漏跑」点，而其中多数点在新表达式生效前并不存在。窗口里到底哪些点算数，只有配置历史说得清
- **Config history as evidence, kept deliberately weak** — the auditor now reads the sibling `jobs.json.bak-*` snapshots: the newest one still showing a *different* expression bounds the change from below, the first one showing the current expression bounds it from above. The note prints both instants and both expressions; a window ending before the change says the slots never existed under the old definition, a window straddling it says the pre-change slots must be re-checked against the old definition
- **Diagnostic only, verdicts untouched** — `status` still comes out MISSED/OK/PENDING, `--fail-on-missed` semantics are unchanged, and the count lands in `counts.config_changed` with a header line plus `row.config_note`. Snapshots cannot prove the expression changed only once (an edit back and forth is invisible), so nothing is downgraded and nothing is guessed: no snapshots, no differing snapshot, or an unreadable backup all add no note
- **Three regression tests** pin the bracketed note (both window shapes), the skip paths (missing id/expression, corrupt or wrong-shaped backups, other jobs, non-cron schedules, bare-array legacy backups), and the counts/render surface including that healthy rows never carry the note

### 🆕 v3.4.24 Highlights

- **Every miss verdict looked backwards** — a schedule can be "correct and still never fire": edit the cron expression and the scheduler may keep the previously computed `next_run_at`. The built-in "expression changed" check compares the stored fire time against the *new* expression's grid, and when that stale instant happens to sit on a legal grid point the check says `match` and never re-anchors. The result is a job that reports no problem while silently skipping real slots
  - 实证（脱敏）：某月报任务改表达式后 `next_run_at` 被推到次年，当月该跑的格点静默丢失，`hermes cron doctor` 报无问题，回看式漏跑判定要等格点过期才报——那时投递已经没了。文中的具体时刻均为示意，机制与表达式形态才是要点
- **A forward check, not another retrospective one** — for every enabled cron job the auditor now takes the first grid point at or after *now* and compares it with `next_run_at`; a stored fire time that is clearly later means the grid points in between will never fire. Reported as its own header line with the expected instant, per job
- **Unknown stays unknown** — missing/unparsable/expired `next_run_at`, non-cron schedules, disabled jobs, and expressions with no grid point inside the scan window all return `unknown` and print nothing. Fail-closed: no guessing, no new false alarms (the live job set reports zero drift today)
- **Verdicts are untouched** — `status` still comes out MISSED/OK/PENDING and `--fail-on-missed` behaves exactly as before; the drift is a diagnostic row plus `counts.anchor_drift`. Six regression tests pin the drift case, the jitter tolerance, the unknown cases, the forward slot search, and the render/counts surface

### 🆕 v3.4.23 Highlights

- **The cron store's top level changed shape and the docs had not noticed** — `~/.hermes/cron/jobs.json` is now an object `{"jobs": [...], "updated_at": "..."}`, not a bare array. The baseline step told readers to expect an array, so a manual read during a tool outage would look at the wrong keys and conclude "zero jobs"
- **Both shapes are tolerated by the auditor** — the parser takes the `jobs` field when present and falls back to a bare array, and a object that lacks `jobs` raises instead of silently returning an empty job set (an empty list would read as "all jobs deleted")
- **A fallback that reads as zero is worse than a loud error** — the wording now spells this out, so the failure mode is a traceback, never a quiet "nothing to audit"

### 🆕 v3.4.22 Highlights

- **换 cron 表达式修不好的一类漏跑现在有名字了**：网关断开（`Gateway disconnected`）与更新暂停（`Gateway draining: update_paused`）会让整轮派发中断，任务定义一个字都不用改。审计工具原先只能报「无法区分」，人只能去怀疑计划表
- **同库读事故表，只对齐漏跑窗口**：漏跑项现在再读 `executions.db` 的 `cron_incidents`，只算晚于「最早漏掉执行点」的事故，在说明里带出时刻区间与错误首行，报告首部单列「其中 N 件同期有调度事故 ⇒ 先查网关」
- **三条 fail-closed 纪律**：更早的事故不许拿来当理由；表不存在/库打不开一律按「没有数据可对齐」（`incidents_available=False`），绝不写成「没有事故发生」；事故只解释「为什么没派发」，不覆盖执行历史三态，两者并存都要报
- **五个回归用例**：窗口内命中、窗口外忽略、缺表静默、坏库不炸、多条目区间文案

### 🆕 v3.4.21 Highlights

- **描述瘦身**：SKILL.md 的 `description` 压到 60 字内——每条描述都会常驻技能清单、挤占目录注入预算，触发词移到正文。
- **退役过期工具副本**：`.local/` 里三份旧版脚本（隐私体检 / 会话统计 / cron 导出）归档停用，统一走 `tools/` 同源实现——旧副本不排除 `.venv` 与生成物，把仓库自带虚拟环境的几千个文件当技能正文扫，会把「密钥命中」假警报报成真。
- **体检口径可追溯**：当日体检改用带 `--fail-on-hit` 与 fail-closed 退出码的实现，词表缺失时报错而不是报「零命中」。

### 🆕 v3.4.20 Highlights

- **SKILL.md 分层**：5 个长章节移入 `references/`，正文 63 KB → 49 KB，只留路由、红线与命令；细节按需加载。
- **章节顺序保序**：拆分时按原索引原位留指针，工作流步骤顺序不变。
- **可回滚**：拆分前状态在 git 历史里，`git revert` 即可还原。

### 🆕 v3.4.19 Highlights

- **A job that ran every day was reported as missing a run every day** — interval jobs re-anchor their next run to "last run + N minutes", so their phase drifts away from the creation time. Anchoring the audit on `created_at` meant a daily task born at 11:31 but stably running at 01:00 was flagged as MISSED as soon as 11:31 passed — one false alarm per day, forever
- **The anchor is now the latest real run** — `last_run_at` and the newest execution record are compared and the later one wins; the creation time only backstops jobs that have never run. A job that is legitimately overdue still reports its missed count (24h cadence, 30h idle ⇒ "missed 1")
- **"Just ran" is no longer confused with "no settled point"** — an interval job whose next point is still inside the grace window reports OK, while a never-run job whose first point has not settled stays PENDING
- **Two regression tests pin both halves** — one covers the drifted phase (no false MISSED, real misses still counted) and the other covers a run that exists in execution history but has not been written back to `last_run_at` yet
- **Real-data check** — after the fix, the audit over the live job set reports 0 missed across all enabled jobs, down from the one permanently-flapping false positive

### 🆕 v3.4.18 Highlights

- **A CLI status banner was being counted as a skill** — `hermes curator list-unmanaged` can print an advisory line at the top (e.g. an unfinished source update). The parser had no rule for it, so the list came back one entry longer than the header claimed, and a phantom name joined the jurisdiction set
- **Names cannot contain a colon, so the rule is exact** — any line shaped `word:` at line start is an advisory, not a skill. Both the sweep and the duplicate scanner now drop such lines; nothing else about the parsing changed
- **The header count and the parsed count now agree** — the daily report's unmanaged total matches what the table itself says, so scope numbers stay traceable to one line instead of drifting by one
- **Two regression tests pin the banner shape** — one asserts the phantom entry is gone and the count equals the header, the other asserts a legible name still survives on the same input

### 🆕 v3.4.17 Highlights

- **A "pending" row was written in the scariest possible voice** — when no execution point had crossed the settlement line, the audit printed "no execution point in the last N days crossed the settlement line", which is exactly what it would say for a job that is genuinely dead. A job created the previous evening and successfully run overnight produced the same sentence, so the daily report carried a false alarm that read like a fault
- **The reason now names the cause instead of the symptom** — two harmless shapes are separated: "last ran at HH:MM" (next execution point is still inside the grace window) and "created at HH:MM" (the first execution point has not reached the settlement line yet). Neither is an action item, and the report now says so
- **When nothing can be told apart, it says so** — a long-cadence expression (e.g. yearly) with no birth time and no last run reports "cannot be narrowed down", instead of borrowing the alarming wording for a case it cannot explain
- **The verdict itself is untouched** — `PENDING` stays `PENDING`; only the explanation changed, so `--fail-on-missed` gating and every count behave exactly as before
- **One regression test pins the three shapes** — recently-run, newly-created, and not-distinguishable each assert their own wording, and the old "last N days" phrasing is asserted *absent*

### 🆕 v3.4.16 Highlights

- **Two sessions with a byte-identical first message are not proof of double dispatch** — the audit saw four such pairs in three days and concluded "the same request was dispatched twice, cost doubled", then pointed the maintainers at the gateway. In reality each pair was a context-compression handoff: the old session ends with `end_reason=compression`, the successor starts in the same second, and the successor is seeded with the triggering message by design
- **`session_stats` now separates handoffs from real duplicates** — a pair counts as a handoff only when the predecessor ended with `compression`/`session_reset` and a same-source successor started within 120s; everything else that still pairs up (≥20 characters, not a `[Cron delivery]`-style automated message, user-facing source) is reported as a genuine duplicate-dispatch candidate
- **Orphan handoffs get their own count** — a session marked as compressed/reset with no successor means the continuation never landed, which is worth a look rather than being silently filed as a pair
- **Missing columns mean "cannot judge", never "zero pairs"** — older stores without `ended_at`/`end_reason` produce `readable=false` and a plain "cannot judge" line instead of an empty result that reads like a clean bill of health
- **Both renderings carry the distinction** — the text report names the design behaviour explicitly and lists each suspicious pair, so nobody re-runs the same SQL by hand
- **Nine regression tests pin it** — handoff pair, true duplicate, orphan, synthetic-message and programmatic-source skipping, short-message guard, missing-column fail-open, broken-connection column probe, and the render output

### 🆕 v3.4.15 Highlights

- **A human decision was being re-litigated every single day** — one content-style skill legitimately showed "zero references + 30 days idle" while still recurring monthly, and its unique material had no reachable successor (the closest sibling is an upstream bundled skill that cannot be edited). The tool kept reporting it as a cold-archive candidate, so every run spent a human judgement re-overturning the same verdict, and the same block of text re-printed in the table
- **A hold ledger now records the decision, not the evidence** — `.local/zombie_hold.json` (gitignored, never published, because skill names carry business context) carries `name / decided / until / reason`; a live entry turns the verdict into `HOLD`, which stays out of both the delete and cold-archive batches and gets its own one-line ledger section instead of re-printing in the main table
- **The tool's original verdict is preserved** — `held_verdict` / `held_reason` keep what the evidence actually said, so a hold suppresses the action without rewriting the facts; a hold also never touches `KEEP`/`SKIP` rows, where it would only mask real references
- **Holds expire on their own** — once `until` passes the entry stops applying and the item returns to normal judgement, so a temporary reprieve cannot silently become permanent retirement protection; a missing or unparsable `until` means "no automatic re-review" rather than being treated as expired
- **A malformed ledger fails loudly** — exit code 2 instead of silently running with an empty hold list (which would archive something a human had explicitly kept)
- **Six regression tests pin the semantics** — hold excludes the item from both action batches, expiry restores the tool verdict, unparsable dates never auto-expire, `KEEP` rows are untouched, missing/malformed/bare-array ledger shapes, and the ledger section prints the item exactly once

### 🆕 v3.4.14 Highlights

- **"Zero records" was being treated as proof, and the store only kept three days** — the execution store is rotated, so a job that missed a slot 20 days ago legitimately has no rows for that window; the audit still printed "the scheduler never dispatched it", which is an inference made from history that no longer exists
- **The coverage window is now checked first** — the audit computes the earliest and latest timestamp across the whole store, and only allows the "never dispatched" verdict when that window actually contains the missed execution point
- **Two distinct verdicts instead of one** — `never_dispatched` (real dispatch-side problem) and `unverifiable` (point predates the retained history, or the table is empty) are separated in `row.exec_verdict` and counted in `counts.never_dispatched` / `counts.dispatch_unverifiable`, so a rotated store can no longer masquerade as a scheduler fault
- **Empty store is now "cannot tell" too** — an existing database with no rows says nothing about coverage, so it falls back to the same honest wording rather than asserting a cause
- **Regression tests pin all three shapes** — zero rows inside the window still reads as never-dispatched, zero rows outside the window reads as unverifiable, and an empty table never asserts a cause

### 🆕 v3.4.13 Highlights

- **"Never fired" hid two opposite failures behind one sentence** — an empty `last_run_at` can mean the scheduler never dispatched the job at all, or that it dispatched and the run died. The first is a dispatch-side bug (gating, slot bookkeeping, persistence), the second an agent/script bug, and the fixes point in opposite directions; the report read the same either way
- **The miss line now asks the execution store which one it was** — a read-only lookup of the execution history reports three states: zero records means the scheduler never dispatched it (not a run failure), records present print the latest status, time and first error line, and an unreadable or absent store is reported as "cannot tell" rather than quietly becoming "zero records, so never dispatched"
- **Only missed jobs are probed** — healthy jobs are never queried, so the audit stays cheap on a store with a thousand rows, and the existing text/JSON shape is unchanged when the probe is off
- **Fail-closed on a missing or corrupt store** — a nonexistent path or a file that is not a database yields "history unreadable", and the never-dispatched counter stays at zero instead of inventing a finding
- **`--exec-db` / `--no-exec-check` keep it portable** — point it at another store, or turn the probe off entirely for offline runs; `counts.never_dispatched` and `counts.exec_readable` expose the same verdict to machine readers

### 🆕 v3.4.11 Highlights

- **A scheduled job could never fire and no layer noticed** — the inventory lists every job with its schedule but never asks whether it actually ran. A monthly job created just after its own monthly slot sat there with an empty run history for weeks; `cron doctor` checks that definitions parse, not that they execute, so it reported "no issues"
- **"A definition exists" is not "it ran"** — a new read-only detector compares each job's last real run against its own schedule, covers all three schedule kinds (cron expression, fixed interval, one-shot), and reports how many execution points were skipped rather than a bare yes/no
- **The judgement is anchored on a settle line, not the latest slot** — an hourly job that died two days ago always has a "latest slot" within the hour, so judging by the latest slot leaves it inside the grace window forever and prints "pending" while the failure stays hidden; judging against `now − grace` surfaces all the skipped slots at once
- **Birth time is a floor, disabled means disabled** — execution points before a job existed are never counted, and a paused job never counts as a miss; cron quirks are handled too (lists, ranges, steps, Sunday as 0 or 7, and the POSIX either-match rule when both day fields are restricted)
- **It only reports; it never re-runs anything** — a catch-up run produces a user-visible delivery, so the tool keeps its hands off scheduling and leaves the decision explicit

### 🆕 v3.4.12 Highlights

- **A job that never ran was also carrying a two-day-old claim, and nothing said so** — the miss detector printed "never fired" next to an empty execution history, which reads as if the scheduler never looked at the job at all. The job actually held a leftover `fire_claim` stamped by an earlier startup that died mid-flight, so the two clues pointed at different failures and only one was being shown
- **The detector now reads the claim it was ignoring** — a claim past its five-minute lease, and newer than the last successful run, is reported as leaked with its own timestamp right inside the miss line; the reader no longer has to go digging in the job store to find it
- **A leaked claim explains one round, not the next** — an expired lease does not block dispatch, so the report states both facts instead of trading one for the other: this is why that round died, and it still does not explain why the following slot never fired either
- **Live claims and superseded claims stay quiet** — a claim inside its lease is a running job, and one older than the last completion has already been overwritten; neither is a diagnosis, so neither is reported
- **Malformed claim payloads are treated as no claim** — a missing block, a non-object value, or an unparseable timestamp never crashes the audit and never invents a finding

### 🆕 v3.4.10 Highlights

- **The text report crashed on rows it had just learned to skip** — skipped rows carry no arrival date, but the renderer read that field unconditionally, so any trash holding a metadata folder took the whole report down while the tests stayed green
- **Skipped rows now render with their own reason** — the report tolerates missing fields and prints skipped entries as skipped, keeping them out of the unparseable count

### 🆕 v3.4.9 Highlights

- **A permanent false alarm in the trash audit** — restore records are parked in an underscore-prefixed folder so they are not mistaken for retired skills, but the audit walked every directory and scored that folder as "date unparseable", printing a "cannot age 1 entry" line in the daily report forever
- **Metadata folders are now recognised as metadata** — underscore-prefixed directories are reported as skipped with their own reason, counted apart from unparseable entries, and can never be purged
- **Skipping is fail-safe, not a bypass** — an underscore directory whose name happens to carry an old parseable date is still skipped rather than expired, so the guard errs toward keeping the copy
- **One regression test locks both directions** — the folder is skipped when it holds no date, and still skipped when it holds a date old enough to look expired

### 🆕 v3.4.8 Highlights

- **Skills already dealt with kept reappearing at their original score** — after a pair of same-day twins was cross-checked and found to each hold unique sections, both got a written division-of-labour note. The scorer only reads descriptions, headings, names and tags, so it never saw those notes and reprinted the whole batch every single day, burying the real finding ("nothing actionable this round") under old news
- **The tool now reads the notes it wrote** — a pair counts as linked only when both sides name each other, and only on a line carrying the shared-purpose marker. Names are matched as whole words, so `sheet` never matches inside `spreadsheet`, and a one-sided mention is not a verdict
- **Linked pairs fold into one line, not vanish** — the header still reports the total, `--show-linked` expands the detail, `--json` keeps every row, and `counts.cross_linked` / `counts.open` are reported separately, so folding is presentation only and never changes a score or a verdict
- **The gate now fires only on undecided pairs** — `--fail-on-candidates` no longer turns red for pairs that were already cross-checked and linked, which is what made the reminder ignorable

### 🆕 v3.4.7 Highlights

- **A nineteen-skill suite reprinted the same sentence every time it came due** — each member earned its own table row carrying a word-for-word identical reason, so sixteen redundant lines buried the two rows that actually needed a decision
- **Members now fold into one line per suite** — parent directory, upstream URL, total size, and how many members fell due this round; per-member detail stays available in `--json` for anyone who wants to see it
- **The collapse is scoped to suite members only** — rows that cannot be judged by age (missing directory, ambiguous name) still print individually, and a regression test pins that they are not swallowed along with the fold

### 🆕 v3.4.6 Highlights

- **Two skills written for the same task on the same day never met each other in the report** — a photo-to-spreadsheet job produced two skills eleven minutes apart. Their names were nearly identical, but each description had been phrased from scratch, so the word-overlap score came out at 0.32 against a 0.45 threshold. The duplicate stayed invisible while the pair silently competed for the same trigger
- **A second signal for a different failure mode** — duplicate detection now also reads each skill's birth stamp. Two skills born within 24 hours of each other under a near-identical name are flagged as same-day twins regardless of wording, because independently written descriptions of one task always diverge
- **Twins get a lower floor, not a free pass** — they qualify down to a separate threshold instead of the main one, so low-scoring pairs still need real overlap to appear. Raising that floor removes them again, and a pair with no birth stamp is never judged on name alone
- **Volume stayed readable** — the relaxed signal pulled the candidate list from four pairs to sixteen on a 252-skill tree, each with a plausible shared purpose, rather than flooding it with same-batch creations

### 🆕 v3.4.5 Highlights

- **A whole installed suite was queued for retirement one piece at a time** — sixteen skills from a single upstream repository came due on the same day (never used, zero references, thirty-one days untouched). Each one looked like an independent zombie, and the reinstall check reported "no upstream source" for all of them, so the sweep offered them up as a cold-archive batch
- **Reinstall check gained a fifth query** — the skill's own frontmatter `source:` field. The first four queries only know about the hub index, the install lock and the optional suite, so anything installed by cloning a repository reads as sourceless. A declared repository is now a reinstall source
- **Suite guard** — three or more skills sharing a parent directory *and* declaring the same `source:` are reported as one suite, never offered for single-item retirement. Skills inside such a suite reference each other, so archiving the zero-reference members one by one leaves the survivors pointing at missing files; retirement has one unit here, and it is the whole pack
- **Ordinary category folders stay unaffected** — `meta/`, `research/` and friends have no shared `source:` declaration, so their members are still judged one at a time; the guard fires only on genuinely uniform upstream provenance

### 🆕 v3.4.4 Highlights

- **The playbook's own examples were polluting the audit** — the merge and summary templates used real skill names as sample rows. Every round the reference audit then counted those samples as live references to archived skills, so a "zero references" verdict could never hold and each run had to explain the same two artifacts away
- **Examples are now placeholders** — templates read `<源技能>` / `<吸收者>`, with a one-line rule stating why: naming a real skill inside the doc is indistinguishable from a functional reference
- **Section count corrected** — the summary section called its own output "six tables" while listing seven; the count now matches the tables that follow

### 🆕 v3.4.3 Highlights

- **A daily false alarm was being reviewed as a defect** — the broad per-skill scan enumerates every skill touched in the last day, including private local ones written in the vocabulary of the work they serve. Those skills never enter the published payload, so their hits were expected all along, yet each round re-listed them as work to fix
- **The verdict is read at the release surface** — a hit inside the payload blocks hard (that is the release gate's job); a hit confined to a local private skill is recorded as "internal skill, outside the publish surface, not shared" and is not repeated as a todo. The broad scan stays a change-surface reminder and is explicitly not a substitute for the release gate
- **Worded so the alarm stays meaningful** — a warning that fires identically every day trains its reader to skip it, which is how a real leak gets buried

### 🆕 v3.4.2 Highlights

- **Stale counts removed from the playbook** — the body stated inventory figures as present-tense facts about the machine it runs on. Those numbers rot with every skill added, renamed or archived, and a reader who trusts them mistakes an old snapshot for a live reading; the doc now cites the tool output of the current run instead
- **Name-to-directory mismatches are described by kind, not by count** — renamed skills, display names with spaces and symlinked entries remain the categories worth knowing, while the number of hits is left to the checker that actually counts them
- **Domain-ownership boundaries carry no quantities** — the sections explaining why a deletion batch can legitimately be empty now refer to the ownership split itself rather than to a fixed total, so an empty batch reads as a boundary rather than a backlog
- **Same-round evidence** — each removal is backed by that run's inventory check and sweep summary lines, which are the only figures quoted anywhere in the document

### 🆕 v3.4.1 Highlights

- **A correct release read as an unpublished one** — the public repository's `main` is a fresh single-commit snapshot built from the whitelist payload, sharing no history with the private working copy. Comparing the two therefore reports "dozens of commits ahead", which says nothing about whether a release happened; the doc now names this trap instead of leaving it to be rediscovered
- **Release state is read back, not inferred** — whether a version is live is judged from the remote tag list plus the version string in the cloned payload, never from commit-count arithmetic, and never by force-pushing to "catch up"
- **Tag push success is verified remotely** — a reported success is confirmed against the remote refs before it is trusted

### 🆕 v3.4.0 Highlights

- **The recycle bin finally has a reader** — the docs told you to review retained copies after the retention window and named a cleanup script that did not exist. `tools/trash_purge.py` now audits the bin: what is due, what is still held, what cannot be aged, and how much space it occupies
- **Age comes from the name, never from the filesystem timestamp** — moving a directory preserves the original modification time, so an entry that arrived today can look months old and be purged irreversibly. The audit parses the arrival date out of the entry name, understands both historical naming formats, and prefers a manifest-declared deadline over the computed one
- **Purging is two-key by design** — the default run is read-only and exits non-zero only when asked to; deletion requires both an explicit purge request and a confirmation flag. Entries whose age cannot be determined, and entries whose skill is back in the tree (a restore that left a stale copy behind), are never purged
- **An unreadable bin is reported as unreadable** — a missing or inaccessible root exits with a distinct code instead of pretending the bin is empty
- **Regression coverage** — tests pin the timestamp trap, both name formats, manifest precedence, the restore-residue guard, and the two-key purge

### 🆕 v3.3.34 Highlights

- **The heartbeat and the owner split now speak the same numbers** — the curator heartbeat reported `stale 27 / archive_due 16`, while the sweep's actionable queue reported `stale 9 / archive_due 3`; both were true, but the difference (pinned items) was invisible. The heartbeat now prints total and actionable counts side by side (`pinned=87 … stale=27（可动作 9） archive_due=16（可动作 3）`), so two reports can no longer look contradictory
- **Regression coverage** — the backlog test now includes a pinned stale entry and asserts both totals and actionable counts

### 🆕 v3.3.33 Highlights

- **"Out of scope" was hiding three different owners** — the sweep's skipped pile is not one backlog: it is pinned skills, curator-managed skills that the weekly curator archives reversibly, and upstream bundled/hub skills whose lifecycle belongs to the distribution. The report now splits the pile by owner and states that a managed item is not a missing action
- **A stalled owner is now detectable** — a new read-only heartbeat check reads the curator state file and returns a verdict (ok / overdue / paused / unreadable). An overdue curator is triggered once and re-checked; a paused curator is reported, never silently resumed
- **No-upstream candidates can retire without an irreversible delete** — instead of parking them forever, a candidate that clears every gate is moved to a cold archive outside the skill tree, with a SHA-256 manifest, a restore command, and a retention deadline of at least 30 days
- **Aggregation packs are unpacked before retirement** — a parent directory that also contains registered child skills is never removed whole; children are relocated first, verified in the inventory, and only then is the parent retired
- **The retirement ladder is written down** — active → stale → archived → cold archive → explicit purge, with an irreplaceability check before every step. Age alone is an entry ticket, not a verdict
- **Regression coverage** — 10 assertions added: owner-split counts, cold-archive verdict and rendering, curator heartbeat ok/overdue/paused/unreadable, and backlog counts that exclude unmanaged and upstream skills

### 🆕 v3.3.32 Highlights

- **A reference audit that could never go down was being read as a backlog** — the read-only audit counts every place an archived skill is mentioned: frontmatter metadata, body prose, examples. The dependency guard's graph counts only strong references. The two numbers were never meant to agree, and the gap sat unchanged for eight consecutive rounds while each report repeated it as outstanding work
- **Findings are graded before they are reported** — three classes are now named instead of one flat total: metadata-only pointers (the guard scores these as zero-strength and never adjudicates them), archived items that are either upstream-provided or explicitly parked by policy (restoring them is refused by design, since a restore would shadow the upstream copy), and mentions that are not references at all
- **The grading command is a step, not a judgement call** — the sweep prints both lists with their strength scores and citing skills, so which class a hit belongs to is read from output rather than re-argued each round
- **A flat total is no longer an anomaly signal** — an unchanged count is the expected reading when every class is non-actionable; the doc now rules out the misreading that kept a parked set looking like debt

### 🆕 v3.3.31 Highlights

- **The compliance report printed a green tick next to its own privacy hits** — the daily per-skill scan marked a skill ⚠️ only for a secret-shaped token or a real name in the author field, while a wordlist hit was printed in a column but never changed the marker. A row could therefore read "✅ … privacy=HIT" and, one line later, the gate would exit non-zero on that same row
- **One truth for the marker and the gate** — the tick now accounts for all three risk classes it reports, so a green row means the gate would pass it and nothing else; the two verdicts can no longer disagree
- **Hits are located, not echoed** — each hit adds a line naming the file it was found in; the matched wordlist token itself is never printed, so a report can be forwarded without reproducing the sensitive strings it exists to catch
- **A closing count instead of a per-row guess** — the report ends with how many of the scanned skills are flagged, which is the number a person acts on before publishing anything
- **Regression coverage** — 2 assertions added: a privacy-only hit flips the marker to ⚠️ and names the file, and a ⚠️ marker always coincides with the gate returning a failure code

### 🆕 v3.3.30 Highlights

- **The reinstall-source check is now part of the sweep, not a human step** — before a stale, unreferenced skill could be listed as deletable, a person had to establish that it could be reinstalled from an upstream source. That check is now four deterministic lookups: the usage record's provenance, an exact-name match in the hub index cache, a key in the install lock file, and a leaf directory in the official optional suite
- **No source means parked, not deletable** — a candidate that clears expiry, references and jurisdiction but has no upstream source is demoted from the deletion batch to a report line with an explicit reason, because a deletion with no way back is irreversible however little value the skill carries today
- **Unreadable sources fail closed too** — if all four lookups come back unreadable, the candidate is treated as unverifiable and parked as well; the one behaviour that is ruled out is falling back to "nothing found, therefore safe to delete"
- **Exact names replace substring guessing** — the index lookup matches whole names instead of substrings, which removes the false positives that previously needed a person to disambiguate
- **Regression coverage** — 7 assertions added: no-source parking, unreadable-source parking, each of the three source hits keeping a candidate eligible, provenance alone counting as a source, the real on-disk layouts parsing correctly, malformed stores failing closed, and the CLI gate being on by default

### 🆕 v3.3.29 Highlights

- **The compliance sweep stops reporting on generated files** — a live run flagged two hits that lived in tool output rather than in source: a generated coverage report and a cache-tag file. Cache subtrees (pytest, ruff, mypy, notebook checkpoints) are no longer enumerated, and known generated artifacts are neither counted nor scanned
- **Exclusion by class, not by silencing a specific path** — the generated-name test is narrow: a source file whose name merely resembles a report is still scanned, so the sweep keeps its fail-closed character instead of degrading into an allowlist of tolerated files
- **Why it matters** — a scan that raises false alarms on build output trains its reader to skim past the results, which is exactly how a genuine hit gets missed
- **Regression coverage** — 3 assertions added: generated reports and cache tags produce neither hits nor file-count increments, a skill manifest sitting inside a cache subtree is not treated as a live skill, and the generated-name predicate leaves lookalike source filenames alone

### 🆕 v3.3.28 Highlights

- **Two more round-critical helpers are now first-class, tested tools** — the evidence-gathering window stats (`tools/session_stats.py`) and the pre-deletion archive export (`tools/export_cron_jobs.py`) both lived in a gitignored scratch directory, so the step that decides whether a round runs the full pipeline, and the step that keeps a deletion reversible, were themselves unversioned and untested
- **Gate decisions are computed instead of re-derived by hand** — the stats tool reports the window counts, the 30-day source mix, and the two verdicts the pipeline acts on: a sparse window (fast track: baseline plus CRUD only) and an automation-dominated mix (flag the report as such). An unreadable session database exits with its own status instead of returning an all-zero summary, which would read as "no sessions at all"
- **Deletion keeps its paper trail by construction** — the export tool writes a job's definition together with its run history, prints the required order (archive first, remove second), and records an unknown id as an explicit MISSING entry with a warning rather than dropping it silently; removing a job discards its run history, so the archive is the entire basis for reversibility
- **Regression coverage** — 20 assertions added: the numeric-epoch comparison a string-based time filter would silently break, automation sessions excluded from the sparse-window count, fail-closed handling of a missing or malformed cron store, and both accepted top-level shapes of that store

### 🆕 v3.3.27 Highlights

- **A live run caught a false positive in the compliance sweep, and it is fixed at the source (`tools/privacy_scan_today.py`)** — the tool's first real run over a working tree flagged a secret-shaped token that lived in a compiled bytecode cache: a test fixture that builds a fake token by concatenating fragments at runtime ends up sitting next to its neighbour in the bytecode string pool, so the pieces look adjacent in the compiled file even though the source is clean. Build artifacts are now excluded by class — cache directories are not enumerated and compiled files are neither counted nor scanned — which also stops them from inflating the file counts in the report
- **The exclusion is a rule, not a workaround** — scanning build output for secrets produces noise that trains the reader to ignore the scan, so the sweep reports on source only; the fixture is still exercised where it matters, in the source-level assertions
- **Regression coverage** — 2 assertions added: a compiled file carrying a fake token produces neither a hit nor a file-count increment, and a cache subtree is never enumerated as a live skill

### 🆕 v3.3.26 Highlights

- **The daily compliance sweep is now a tested tool (`tools/privacy_scan_today.py`)** — the per-round check of "which skills were touched today, and are any of them unfit for a public channel" used to live in a gitignored scratch script, so the check that gates every publish decision was itself unversioned and untested. It is now part of the tool set: it enumerates the skills whose `SKILL.md` changed within a configurable window, runs the local denylist plus a separately tracked secret-token class over each one, and reports the frontmatter facts that matter for compliance (whether the author marker is one of the allowed non-person markers, whether a changelog section leaked into the body)
- **Fail-closed wordlist handling** — a missing or empty wordlist exits with its own code instead of degrading into "zero hits, therefore clean", which is the one failure mode a compliance checker must never have
- **Plain-text output, optional gate mode** — the human-readable report is plain text (mobile-first, no table syntax), and `--fail-on-hit` turns the same scan into a hard gate for automation while the default run stays advisory
- **Regression coverage** — 14 assertions lock the behaviour, including: a missing and an empty wordlist both fail closed; backup, trash, archive and virtualenv subtrees are never counted as live skills; a broken symlink or an unreadable file cannot abort the sweep; an invalid regular expression degrades to a literal match instead of silently missing a hit; and the secret-token class never masks or replaces a denylist hit

### 🆕 v3.3.25 Highlights

- **Publish logs no longer arrive out of order (`tools/wp_publish.py`)** — the pipeline's own step messages go to stdout while the marketplace CLI's errors go to stderr, and under a pipe stdout is block-buffered: the raw CLI error could therefore appear *before* the step log that explains which stage it belongs to, which is actively misleading when reading a failing run. The entry point now switches stdout to line buffering (silently skipped when the stream cannot be reconfigured, so test harnesses are unaffected), and child-process output is flushed in a deliberate order: stdout first, then stderr
- **Regression coverage** — 3 assertions lock the behaviour: the line-buffering switch is applied when available, it degrades silently on a stream without `reconfigure`, and stderr is never written before stdout has been flushed

### 🆕 v3.3.24 Highlights

- **Troubleshooting notes rewritten to be environment-agnostic** — the fallback-operations guide illustrated the retention sweep with concrete machine-specific paths and script names. Published documentation must not depend on any single machine's layout, so the guidance now stays at the level of the mechanism: run a periodic sweep at off-peak hours with an age threshold, compute an entry's age from the timestamp encoded in its name, and never from file mtime (a moved directory keeps its old mtime, so an mtime-based age test would delete freshly added entries)

### 🆕 v3.3.23 Highlights

- **Idempotency check now locks the real marketplace payload (`tests/test_publish.py`)** — the earlier regression case asserted against a hand-written message, so a change in how the CLI renders the marketplace's "version already exists" rejection could keep the suite green while breaking the real matching path. The exact observed wording (including the CLI's own error prefix) is now asserted, and the classify-then-report flow is exercised end-to-end with that payload
- **Version matching tightened to token boundaries (`tools/wp_publish.py`)** — the exists-marker side was already strict, but the version side was a plain substring test: a version that is a *prefix* of another (3.3.2 inside 3.3.21) could be read as "this version is already live" and silently swallow a genuine publish failure, which is exactly the failure mode the check exists to prevent. The version must now appear as a standalone token, with assertions locking both directions

### 🆕 v3.3.22 Highlights

- **Idempotent re-publish recognised (`tools/wp_publish.py`)** — republishing a version that is already live is rejected by the marketplace with a non-zero exit, and that response used to be reported as a failure even though the artifact was already published. A non-zero exit is now classified as a failure only when it is *not* an "already exists" response: when both an exists-marker and the exact version string appear in the output, the step is reported as idempotent success, so no pointless human review is triggered
- **Two-part matching keeps real failures loud** — an exists-marker alone or the version string alone is never enough. Ordinary failures also quote the version being published, and unrelated errors can carry similar wording; both signals must appear together before the exit code is cleared
- **Visibility caveat carried into the pipeline** — a successful marketplace call is not the same as the version being publicly visible: security reports are generated asynchronously and the public version list lags by minutes, so an immediate read-back can still show the previous version. The publish step now prints how to confirm delivery (a same-version re-publish rejected as "already exists", or a later read-back of the list) and warns against treating a first read-back miss or a 404 on the signature endpoint as a failed publish
- **Regression coverage** — 2 assertions lock in the idempotent path, its two negative cases (marker without matching version, plain failure) and the visibility hint printed on both the success and idempotent paths

### 🆕 v3.3.21 Highlights

- **Rotted counts removed from the playbook** — the phase instructions quoted absolute machine-specific totals (activity entries vs on-disk skills, and the size of the upstream optional-skill tree) as if they were stable reference values. They are not: the skill tree grows, shrinks, renames and archives every round, so a figure frozen into the document silently turns into a wrong expectation, and a later run that trusts it misjudges whether the tree is consistent. Both sites now record only the **anomaly classes** worth guarding (name≠directory, skills absent from the activity table) and state plainly that absolute numbers must come from the tool's live output, never from this document
- **Same rule stated where it bites** — the reasoning is placed inline at both sites rather than in a general preface, because the failure mode is a run reading exactly one of those two lines and quoting its number in a report

### 🆕 v3.3.20 Highlights

- **Pin face counted separately from jurisdiction (`tools/zombie_sweep.py`)** — "a large pinned set is hollowing out the delete gate" had become the standing explanation for an empty delete batch, and it was wrong: being pinned and being curator-governed are independent facts, and on a real tree *every* pinned skill sat inside the curator's jurisdiction, so the binding constraint was jurisdiction, not pinning. The summary line now reports `pinned N (of which M reachable by this pipeline)`, and when N>0 with M=0 the tool states the attribution itself, so the reasoning cannot drift back to the convenient explanation
- **Regression coverage** — 2 assertions lock in the split counting and the conditional hint (the hint must be absent whenever a pinned skill really does fall inside the pipeline's reach)

### 🆕 v3.3.19 Highlights

- **Deterministic duplicate-candidate scoping (`tools/duplicate_scan.py`)** — rounds ① and ② of the overlap check (keyword clustering and trigger-word collision) used to be re-derived by eye on every run, so the same near-duplicate pair kept being "rediscovered" and then shelved again; the detection stage was not reproducible, so the decision could never converge. It is now one scored, replayable pass: description tokens 0.40, real headings 0.25, name 0.20, tags 0.15, with components that carry no data on either side dropped and the remaining weights renormalised, so a skill without tags is not scored down for the fields it does not have
- **Hard noise gate** — a pair sharing no tokens at all (description ∪ name ∪ tags) is discarded rather than surfacing as a coincidence hit, and nested `SKILL.md` files inside bundle-style skills never enter the pool, since their sections are not independent skills
- **Jurisdiction annotation** — supplied with the authoritative unmanaged list, each side is labelled curator or unmanaged and the pair is classified executable / report-only / mixed, keeping pairs that are governed on both sides in report-only mode exactly as the merge phase requires
- **Optional local allowlist** — verified non-duplicates can be registered with a mandatory rationale; suppressed pairs leave the candidate gate but stay visible in both the table and the JSON, and the file is never read implicitly, so a private local list cannot leak into a public artifact
- **Frontmatter parsing hardened** — block, inline and nested (metadata → hermes) list styles are all recognised; empty and inline lists used to re-enter the same line and hang the entire run, which is now locked down by a regression assertion
- **Regression coverage** — 27 assertions lock in tokenisation (Latin words plus CJK bigrams), weight renormalisation, the shared-token gate, nested-file exclusion, all three frontmatter styles, jurisdiction/scope mapping, allowlist semantics, rendering and the 0/1/2 exit-code contract; the tool itself sits at 100% statement coverage

### 🆕 v3.3.18 Highlights

- **Attachment gate for merges (`--assets`)** — a clean section-by-section result is not proof that everything moved: a source skill can carry a reference file the absorbing bundle never had (real case: the source shipped a Rust quality-gate reference file the bundle did not), and deleting the source would have destroyed it with no warning. The gate now inventories the references / templates / scripts / assets / docs subdirectories on both sides: **absent on the target blocks the deletion**, while **present-but-different is advisory only** (upstream may have improved it — never silently overwritten)
- **Bundle targets are compared file by file** — when the absorbing skill is a thin routing `SKILL.md` plus Markdown files under its references directory, comparing against that thin index flags every source section as unique and buries the genuinely unique ones. The documented procedure is to match the source document to its counterpart reference file first, then compare
- **Regression coverage** — 13 assertions lock in asset inventory (hidden/`__pycache__` skipped), missing vs differs semantics, assets-only invocation, JSON shape and the exit-code contract

### 🆕 v3.3.17 Highlights

- **Deterministic merge gate (`tools/merge_coverage.py`)** — "descriptions overlap" was being treated as "content is fully covered", but the duplicate skill is usually *longer* than the one absorbing it (a real case: the local duplicate carried a pre-commit verification pipeline and a large-file release pattern that the consolidated hub lacked). Before any source skill may be deleted, the tool compares it section by section against the absorbing document and lists every section the source alone owns. Any remaining `MISSING` entry blocks the deletion until that content is migrated
- **Heading extraction is code-fence aware** — reference documents are full of shell and rust comments starting with `#`; scraping every line that starts with a hash counted those comments as sections and inflated coverage. Fences (``` and ~~~, including unterminated ones) are tracked, and only real H2–H4 headings outside them are compared
- **Short headings never fuzzy-match** — normalized titles are compared by equality, then by containment (with a minimum length), then by similarity ratio. Short titles are excluded from the ratio pass because unrelated short sections score around 0.88 on similarity and would be silently reported as covered
- **Regression coverage** — 19 assertions lock in fence handling, numbering and punctuation-insensitive matching, the short-heading floor, duplicate-heading de-duplication, JSON output and the `--fail-on-missing` exit contract

### 🆕 v3.3.16 Highlights

- **Deterministic zombie scoping (`tools/zombie_sweep.py`)** — the deletion scope was previously a judgement call, and the activity table's `provenance` field (who *created* a skill) was mistaken for curator jurisdiction, which silently kept the delete batch empty for several releases. Jurisdiction now comes from the authoritative unmanaged list, and a single zero-LLM tool decides jurisdiction + name↔directory bridging + the two-certificate staleness rule + functional reference counting, emitting only `ELIGIBLE` items
- **Nested-bundle guard** — a candidate directory may itself contain further registered skills (bundle-style layout). Removing it wholesale would take live, still-referenced children with it, so such directories are reported for manual merging and can never be marked eligible
- **Baseline self-harm fixed** — undo/archival copies kept inside the skills tree were being enumerated as skills, inflating disk counts and raising phantom reconciliation warnings. Copy destinations must live outside the tree, and the reconciliation tool now skips those directories defensively
- **Cross-cutting regression coverage** — 19 new assertions lock in the scoping rules: the two-certificate rule and its boundary day, never-active semantics, functional-vs-non-functional references (word boundaries, self-references, historical report echoes), unreadable-mtime reporting, and scan tolerance for missing paths, broken links and oversized files

### 🆕 v3.3.15 Highlights

- **Release tags now reach the public repo** — the publish pipeline pushed only the branch, so the remote carried no version tags at all while the local checkout had many. A tag ref (`HEAD:refs/tags/v<version>`) is now pushed alongside the branch on the same remote, giving every published artifact a citable version anchor
- **Tag rejection degrades loudly, never silently** — if the remote refuses the tag (for example tag protection), the release still completes, but the warning is printed and the skipped tag is visible in the run output
- **Publish-path regression coverage** — two new assertions lock the behaviour in: a tag ref must be pushed and the leading `v` normalised, and a refused tag must not fail the release

### 🆕 v3.3.14 Highlights

- **Nested-frontmatter parsing fix** — `related_skills` is commonly nested under `metadata.hermes`; a column-zero anchor silently missed every nested form. On a real library that hid 15 metadata references and under-reported the dangling set from 23 points to 8. Parsing now honours indentation and ends a block list at the first sibling key
- **Release-note gate** — a fifth deterministic check fails the publish gate when the README carries no `### 🆕 v<VERSION> Highlights` section, so a published artifact always describes its own release
- **Cron-remnant cleanup channel** — the delete phase exports expired one-shot job definitions and their run history to a local archive before removing them through the official CLI, keeping the operation reversible
- **Homograph allowlist entries** — four same-shaped but non-referential hits are recorded with a mandatory rationale, keeping the dangling-reference audit focused on real broken links

### 🆕 v3.3.12 Highlights

- **False-positive suppression for the dangling-reference audit** — a deterministic allowlist (`tools/refs_audit_allowlist.json`) records same-shaped hits that are *not* skill references (API enum values, JSON field names, LaTeX package names, built-in tool-group names, illustrative slugs). Every entry carries a mandatory rationale
- **Suppressed ≠ silent** — suppressed hits are excluded from the `--fail-on-found` gate but stay visible: counted in the table, listed with rationale under `--show-suppressed`, and exported in `--json` as `suppressed_count` / `suppressed`
- **Fail-open by design** — a missing or broken allowlist file yields an empty table, so real dangling references are never swallowed; `--no-allowlist` shows the raw hit set

### 🆕 v3.3.11 Highlights

- **Inventory name↔directory reconciliation** — `tools/inventory_check.py` deterministically bridges activity-table entries to on-disk skill directories via the frontmatter `name`, because renames, space-containing display names, duplicate names and symlinked skills silently make age lookups return "no age"
- **Age-judgement safety** — an unresolvable age is treated as "cannot judge" (never as "not yet expired"): such entries are excluded from any delete batch and only reported
- **Symlinked skill directories followed** — enumeration follows directory symlinks and reads the real directory mtime
- **Reinstall-source verification corrected** — the official optional suite is now probed at its real on-disk checkout path instead of an assumed location, so "no upstream source" verdicts rest on an actual check

### 🆕 v3.3.9 Highlights

- **Dangling-reference audit** — `tools/refs_audit.py` deterministically lists active skills that still point at archived ones (metadata + prose mentions), a silent side effect of archival curators
- **Self-hit exclusion in reference counting** — the audit document's own example tokens no longer count as references, so "zero references" stays provable
- **Stricter patch whitelist** — documented facts and citations are only auto-fixed with an explicit evidence trail; ambiguous citations are reported, never rewritten

### 🆕 v3.1 Highlights

- **CRUD Execution Engine** — 增/删/合/改 full lifecycle: no longer just audit suggestions, now auto-executes create, delete, merge, and patch operations
- **Phase 0 Inventory Baseline** — complete skills + cron + subagent + memory enumeration before every run
- **Auto-delete zombies** — removes unused skills (≥30d inactive, zero references, not pinned)
- **Auto-merge duplicates** — detects and merges overlapping skill pairs with content cross-validation
- **Auto-patch deficiencies** — fixes version inconsistencies, missing triggers, broken references
- **TRACE Quality Framework** — 5-dimension quality check (Trust, Reliability, Adaptability, Convention, Effectiveness)
- **Safety gates** — dry-run-first for delete/merge, max 3 deletes / 2 merges / 5 patches per run, heartbeat cron permanent protection

---

## 📦 Installation

### For Hermes Agent users

```bash
# Install from GitHub
hermes skills install TYEclipse/workflow-packager
```

Or manually:

```bash
# Clone to your skills directory
mkdir -p ~/.hermes/skills/meta
git clone https://github.com/TYEclipse/workflow-packager.git \
  ~/.hermes/skills/meta/workflow-packager
```

### Trigger words

The skill auto-activates when you say any of:

> 打包工作流、整理技能、回顾记录、识别重复工作、创建 agent 技能、工作流自动化、重复任务优化、skill 生成、workflow packaging、进化技能

---

## 🚀 Usage

Just ask Hermes:

```
帮我回顾最近的工作，看看有没有可以打包成技能的重复工作
```

Or more targeted:

```
扫描我最近两周的会话，识别代码审查相关的工作流，帮我打包
```

The skill runs its multi-phase CRUD pipeline and produces a summary report with concrete actions.

---

## 📁 Repository Structure

```
workflow-packager/
├── README.md           # ← you are here
├── LICENSE             # MIT
├── SKILL.md            # The skill definition (loaded by Hermes Agent)
├── VERSION             # single source of truth for the version number
├── run_tests.sh        # regression suite + coverage ratchet gate
├── tools/              # deterministic helpers (privacy gate, publisher, ref audit)
├── tests/              # regression suite (pure asserts, no pytest dependency)
└── .gitignore
```

### 🛠 Bundled Tools

| Tool | Purpose |
|------|---------|
| `bash run_tests.sh` | regression suite + coverage ratchet (must be green before any commit) |
| `python3 tools/refs_audit.py` | dangling-reference audit: active skills still pointing at archived ones (`--show-suppressed` / `--no-allowlist`) |
| `tools/refs_audit_allowlist.json` | data file for the audit: same-shaped non-references (enum values, field names, package names) with a mandatory rationale, excluded from the gate but still reported |
| `python3 tools/inventory_check.py` | name↔directory reconciliation (renames, space-containing names, duplicates, symlinked skills) |
| `python3 tools/zombie_sweep.py` | deterministic zombie scoping for the delete phase: jurisdiction + staleness double-certificate + functional reference counting, eligible-only output, with the pin face counted separately (total vs reachable) and candidates split by owner (pinned / curator / upstream) |
| `python3 tools/curator_health.py` | read-only heartbeat for the curator-managed domain: ok / overdue / paused / unreadable, with managed-active-stale-archive_due counts when a usage snapshot is supplied |
| `python3 tools/cold_archive.py` | reversible retirement for skills with no upstream source: move outside the skill tree, write a SHA-256 manifest and restore command, verify by read-back, retain at least 30 days |
| `python3 tools/duplicate_scan.py` | deterministic duplicate-candidate scoping for the merge phase: weighted scoring, shared-token gate, jurisdiction annotation, optional local allowlist |
| `python3 tools/cron_audit.py` | missed-run detection for scheduled jobs: compares last real run against each job's own schedule (cron expression / interval / one-shot) using a settle line, reports how many execution points were skipped, and surfaces a leftover `fire_claim` past its lease as the reason that particular round died mid-flight; read-only and never re-runs anything |
| `python3 tools/privacy_scan_today.py` | daily compliance sweep over skills touched within a window: denylist + secret-token scan, frontmatter facts, fail-closed wordlist, optional `--fail-on-hit` gate mode |
| `python3 tools/wp_gate.py` | fail-closed privacy & compliance gate over the publish payload |
| `python3 tools/wp_publish.py` | the only publish path (GitHub + SkillHub); treats an "already exists" rejection as idempotent success and prints the delivery-confirmation guidance |
| `python3 tools/bump_version.py` | keeps VERSION, frontmatter, H1 and badge in sync |
| `python3 tools/coverage_gate.py` | coverage ratchet enforcement |

---

## 🤝 Contributing

This is an evolving meta-skill. If you discover patterns it misses, edge cases it mishandles, or improvement ideas:

1. Try running it and note what broke or was wrong
2. The skill itself has a **self-evolution** mechanism — after each run it reflects and updates
3. PRs are welcome for structural improvements, new pattern dimensions, or output format refinements

---

## 📄 License

MIT — see [LICENSE](./LICENSE) for details.

---

## 🔗 Related

- [Hermes Agent](https://hermes-agent.nousresearch.com) — The AI agent platform this skill runs on
- [Hermes Agent Docs](https://hermes-agent.nousresearch.com/docs) — Full documentation
