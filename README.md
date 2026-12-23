# sdd-orca

A Claude Code plugin that runs implementation plans in a workflow instead of in your main session. It is a fork of [superpowers](https://github.com/obra/superpowers) 7.1.0.

In the original, your session coordinates every implementer and reviewer, and re-reads its whole context each turn. Over seven weeks of my own usage, that main loop was 80% of the cost and polling alone was about 15% of the main loop. Here a script holds the loop, each agent starts with a small context, and your session reads one result at the end.

[Tiếng Việt](#tiếng-việt)

## Install

```text
/plugin marketplace add vanlongme/sdd-orca
/plugin install sdd-orca@sdd-orca
```

Disable upstream `superpowers` if you have it, or both will inject their startup context.

You need Claude Code with the Workflow tool, plus `git`, `jq` and `bash`. The tests also need `node` 18+.

### Settings (optional)

```bash
cd ~/.claude/plugins/marketplaces/sdd-orca
bash scripts/install-settings.sh --dry-run   # preview
bash scripts/install-settings.sh             # back up, then merge
```

This merges [`settings/recommended.json`](settings/recommended.json) into your user settings (earlier compaction, Sonnet as the default subagent model, shorter inline Bash output, cache TTLs) and adds the rules in [`settings/CLAUDE.md`](settings/CLAUDE.md) to `~/.claude/CLAUDE.md`. Use `--no-claude-md` to skip the rules. It grants no permissions.

## Run a plan

Write a plan with `sdd-orca:writing-plans` and choose **Subagent-driven**, or ask Claude to execute a plan you already have. For each task, `sdd-run`:

1. implements it, on Haiku, Sonnet or Opus depending on difficulty;
2. reviews it against the spec and for quality;
3. fixes what the review found, up to three rounds, the last on a stronger model;
4. has Opus rule on anything still open, and records the ruling.

It then runs the plan's closing checks, reviews the whole branch, and runs your verify command once. If you start on `main`, it creates a branch first. Run the same plan again to resume where it stopped.

The [skill](skills/subagent-driven-development/SKILL.md#arguments) lists the arguments.

## Other workflows

```text
/sdd-orca:review-gate main
/sdd-orca:sweep {"items":["services/a","services/b"],"task":"check README drift","mode":"report"}
/sdd-orca:verify-facts {"claims":["Go 1.26 is the current stable release"]}
```

- `review-gate` reviews a commit range, then has a second agent try to refute each finding.
- `sweep` runs one task over many directories, either as a report or as one commit per item.
- `verify-facts` checks claims against official sources and returns quotes and URLs.

## Devin (optional)

Say "execute this plan with Devin" to send the easier tasks to the Devin CLI. Design tasks, reviews and last-round fixes stay on Claude. You need `devin` installed and logged in, and this permission rule:

```bash
bash scripts/install-settings.sh --with-devin   # allows Bash(sdd-devin:*)
```

> [!WARNING]
> With this rule, any agent in your sessions can start Devin with permission checks off, without asking you. That includes an agent misled by text in a repo or an issue. Use it only on machines and repos you trust, work in a worktree, and remove the rule when you are done.

| Variable | Default | |
|---|---|---|
| `SDD_DEVIN_MODEL` | `swe-2-1-high` | `devin models list` shows what your account has |
| `SDD_DEVIN_MODE` | `dangerous` | Devin's `--permission-mode` |
| `SDD_DEVIN_SANDBOX` | `0` | `1` adds `--sandbox` |
| `SDD_DEVIN_TIMEOUT` | `5400` | seconds before the job is killed |
| `SDD_DEVIN_ORCA` | `auto` | `1` requires an Orca tab, `0` never opens one |
| `SDD_DEVIN_ORCA_ADD_REPO` | `1` | `0` stops it registering unknown repos in Orca |
| `SDD_DEVIN_IDLE_SECS` | `180` | idle seconds in Orca before a nudge, then before giving up |

As of December 2026, SWE-2.1 is free in the Devin CLI on Pro, Max and Teams. Trial and Enterprise plans pay per token ([pricing](https://docs.devin.ai/desktop/models)).

## Orca tabs

If [Orca](https://github.com/stablyai/orca) is running, each workflow agent gets a tab with its live transcript and status. Devin jobs open in a tab too, and you can type into them. The tabs make no model calls.

| Variable | Default | |
|---|---|---|
| `SDD_ORCA_TABS` | `workflow` | `all` for every subagent, `0` for none |
| `SDD_ORCA_TAB_LINGER` | `120` | seconds a finished tab stays open, or `keep` |
| `SDD_ORCA_TABS_SKIP` | `^(devin\|ledger):` | regex of agent labels that get no tab |

## Development

`bash tests/run.sh` runs the tests against fake agents, a fake `devin` and a fake `orca`. They check control flow, not model output.

`tools/usage/` has the scripts behind the numbers above. They read your local transcripts:

```bash
python3 -I tools/usage/analyze.py ~/.claude/projects /tmp/usage.json
python3 -I tools/usage/report.py /tmp/usage.json
```

[NOTICE.md](NOTICE.md) lists every change from upstream. MIT license; superpowers is by Jesse Vincent.

## Tiếng Việt

Plugin Claude Code chạy plan trong một workflow thay vì trong session chính, fork từ superpowers 7.1.0. Session chính chỉ khởi chạy một lần và đọc một kết quả, nên không phải đọc lại toàn bộ context ở mỗi lượt.

1. Cài bằng hai lệnh `/plugin` ở trên, rồi tắt plugin `superpowers` gốc.
2. Nếu muốn dùng settings khuyến nghị, chạy `scripts/install-settings.sh --dry-run` để xem trước, bỏ `--dry-run` để ghi (có backup).
3. Viết plan bằng `sdd-orca:writing-plans` và chọn **Subagent-driven**.

Để giao task dễ cho Devin (mặc định `swe-2-1-high`), cài rule bằng `--with-devin` rồi yêu cầu "chạy plan bằng Devin". Rule này cho mọi agent khởi chạy Devin với quyền bỏ qua kiểm tra mà không hỏi bạn, nên chỉ bật trên máy và repo tin cậy, và gỡ khi dùng xong.
