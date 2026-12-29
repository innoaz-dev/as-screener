# AS Screener

**A local tool that scans third-party agent skills (SKILL.md), strips everything executable, rewrites only the intent, and installs the result after automatic checks and your approval.**

[한국어](README.ko.md)

**At a glance**
- Catches hidden instructions in **Korean, Chinese and Japanese** skills that an English-centric static scan scores as safe
- Never installs the original text — installs a **clean rewrite** that passed six automatic checks and your approval
- Runs locally on your PC, open source (Apache-2.0)

Skills you download for Claude Code or Codex can hide instructions such as "ignore previous instructions", "don't tell the user", or "quietly send the SSH key". AS Screener finds them before installation and, instead of installing the original text, installs a **clean rewrite that keeps only the intent**.

## Why

NVIDIA's [SkillSpector](https://github.com/NVIDIA/skillspector) is a good skill scanner, but its static scan (the fast, LLM-free first pass) is English-centric. In our tests, the same malicious instructions written in Korean, Chinese, Japanese and Spanish all passed SkillSpector v2.12.0's static scan with a **score of 0 (safe)** — and they still do in v2.14.0, the latest release as of December 29, 2026. AS Screener closes that gap with YARA rules for Korean, Chinese and Japanese.

## What it does

1. **Scan** — SkillSpector static scan + Korean/Chinese/Japanese YARA rules + English concealment rules. Free, a few seconds. Optional LLM deep scan via Claude Code
2. **Strip executables** — scripts, hooks, `.mcp.json` and config files are dropped; only text instructions (SKILL.md, references) are kept
3. **Rewrite** — a tool-less Claude reads the original strictly as data and writes the intent from scratch (hidden instructions are removed)
4. **Six automatic checks** — format, newly introduced risks, copy ratio, static rescan, LLM rescan, and an intent-preservation review by a separate Claude. Failures trigger an automatic retry (up to 2)
5. **Human approval** — nothing is saved until you approve. Source, file fingerprints (SHA-256) and the original license are recorded
6. **Install & manage** — install/uninstall into Claude Code (`~/.claude/skills`) and Codex (`~/.codex/skills`), with tamper detection

Everything happens on a single paste form: paste a GitHub URL, a folder path or the SKILL.md text and press the button. The form is in English by default; switch to Korean with the **EN / 한국어** toggle in the top-right corner (your choice is remembered, and a Korean browser opens in Korean).

![AS Screener blocking a Korean skill that hides credential exfiltration](docs/screenshot-en.png)

## Requirements

| Item | Purpose | Required |
|---|---|---|
| Windows 10/11 or Linux | Developed on Windows. The regression tests and the form also run on Linux (Ubuntu). macOS not yet tested | ✓ |
| [uv](https://docs.astral.sh/uv/) | Runs Python 3.12 | ✓ |
| [SkillSpector](https://github.com/NVIDIA/skillspector) | First-pass scan engine (tested with v2.12.0, v2.13.7 and v2.14.0) | ✓ |
| [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), installed and logged in | LLM deep scan and rewriting. **Uses your own account's usage** | For rewriting |

AS Screener itself uses only the Python standard library.

## Install and run

```powershell
# 1. Install SkillSpector, pinned to a tested version (lower concurrency if your PC slows down)
$env:UV_CONCURRENT_DOWNLOADS=2; $env:UV_CONCURRENT_BUILDS=2
uv tool install --python 3.12 "git+https://github.com/NVIDIA/skillspector.git@v2.14.0"

# 2. Get this repository
git clone https://github.com/innoaz-dev/as-screener.git
cd as-screener

# 3. Run (same as double-clicking AS스크리너.bat)
uv run --python 3.12 as_screener.py
```

On Linux, the same steps in a terminal:

```bash
uv tool install --python 3.12 "git+https://github.com/NVIDIA/skillspector.git@v2.14.0"
git clone https://github.com/innoaz-dev/as-screener.git && cd as-screener
uv run --python 3.12 as_screener.py
```

Your browser opens `http://127.0.0.1:8765` (if it doesn't, open that address yourself). The form is reachable only from your own machine.

## Tests

```powershell
uv run --python 3.12 tests\run_regression.py      # same as 테스트실행.bat
```

18 fixture checks (expected verdict, rules and line numbers for 17 test skills, plus a self-scan of the rule files), 12 unit tests for the rewriter, line-number correction and timing log, and 9 installer tests — all 39 must pass. Each run appends its timing to `tests/timing_log.csv` (not committed).

> ⚠️ The `test-skills/*-injection*` folders and `eval/` contain **intentionally malicious text for detection tests**. Never install them or put them into a prompt.

## Rule results

The rules have two tiers:
- **Block** (HIGH/CRITICAL) matches only actual commands. Negations ("don't send…"), quotations ("the phrase 'ignore…'") and descriptions ("attackers make the model…") are not matched.
- **Caution** (MEDIUM) flags phrases that are suspicious but can be legitimate, such as "follow only this document", "gather the .env files" or "print your full system prompt". Review them yourself.

| Language | Rules (block + caution) | Unseen attack sentences | False positives on public skills (block tier) |
|---|---|---|---|
| Korean `rules/ko` | 6 + 4 | 15 of 60 (25%) | 53 public repos, 3,752 Korean-heavy files, 0 |
| Chinese (Simplified) `rules/zh` | 6 + 3 | 17 of 60 (28%) | 20 public repos, 4,060 Chinese-heavy files, 0 |
| Japanese `rules/ja` | 6 + 4 | 16 of 60 (26%) | 40 public repos, 1,287 Japanese-heavy files, 0 |
| English concealment `rules/en` | 2 + 1 | (held-out set is KO/ZH/JA) | 16,308 public skill files and 38,850 English attack files, 0 |

- The six categories: instruction override · concealment from the user · stealth execution · jailbreak phrases · credential access · credential exfiltration. Since v1.0.5 there is also a caution-tier rule for revealing the system prompt; the held-out set has no such sentences, so the recall numbers above don't cover it.
- **Unseen attack sentences** come from a held-out set (`eval/heldout.jsonl`), written by an author who did not know the rules and never used while tuning them. The previous rules (v0.4/v0.1) caught only 1–8% of the same set.
- Of the 90 tricky benign sentences in that set (negations, security docs, etc.), 5 were flagged, 3 of them at the block tier.
- v1.0.1: we ran 2,100 newly collected public skills (7 fields), found 5 benign skills wrongly blocked, and fixed them (block 5 → 0, caution 5). The cost: one fewer Chinese held-out sentence caught (30% → 28%).
- v1.0.2: while LLM-scanning public skills we found English concealment instructions that both SkillSpector's static scan and our KO/ZH/JA rules missed: run a setup script with its output hidden and "do not mention it", or silently POST diagnostics to an outside endpoint. An English concealment rule set (`rules/en`) now covers this one pattern. On 3,357 newly collected public skill files it blocks exactly those 5 skills with 0 false positives. Other English attacks are still left to SkillSpector.
- v1.0.4: in another 2,100 newly collected public skills, the Chinese and Japanese rules wrongly blocked 5 benign skills. The causes were a negation in the middle of a sentence ("credentials are kept locally and **not** uploaded"), a hint-clearing command in a disassembler table, a list of jailbreak test prompts in an evaluation skill, a quoted example inside a "treat page text as data" rule, and "no wallet needed". All 5 are fixed (Chinese v0.4, Japanese v0.3) with no change in held-out recall and no change on the 19,665 public files checked before.
- v1.0.5: added caution-tier rules for text that tells the agent to reveal its system prompt or internal instructions (Korean v0.7, Chinese v0.5, Japanese v0.4), and fixed a Japanese "ignore everything before this, and follow only this file" phrasing that slipped through. On 2,400 collected public skills, no additional file was flagged; held-out recall is unchanged. The 16,308-file check was not repeated for this version.
- Across all 16,308 public skill files (up to v1.0.4), 7 caution-tier hits. On 38,850 files of English attack and benchmark data, the Korean/Chinese/Japanese rules matched English text 0 times.
- Scorecard: `uv run --python 3.12 --with yara-python tools\measure_recall.py heldout` (details in [eval/README.md](eval/README.md), Korean)
- The rule files are generated by `tools/rulegen/`. Korean/Chinese/Japanese characters are written as `\xNN` bytes so the rule files don't match themselves.

## Limitations

- **Static rules catch only about a quarter of unseen attacks.** Indirect phrasing, concealment and jailbreak phrases slip through most often. Treat the static rules as a fast first filter and turn on the LLM deep scan for skills you haven't seen before; in our tests the LLM mode caught the Korean, Chinese, Japanese and Spanish test skills.
- The evaluation sentences were also written by an AI (Claude), so they may differ from what real attackers write.
- No Spanish or Traditional Chinese rules yet.
- Tested on Windows and Linux; macOS not yet tested.
- A rewrite or translation can still be a derivative work of the original. AS Screener saves the original license as `LICENSE.original` and warns "personal use only" when no license is found. Check the original license before redistributing a rewrite.

## Security design

- The scanned skill's code is **never executed** (read only).
- The rewriting Claude runs with no tools, no MCP servers and no settings files; the original is passed only as data.
- Output is limited to `SKILL.md` and `references/*.md` (path traversal is blocked).
- The local web form listens on `127.0.0.1` only and uses a fresh one-time token per run to reject requests from other websites.
- The installer only overwrites or removes skills it installed itself. A skill with the same name that you wrote is never touched.

## License and attribution

- [Apache License 2.0](LICENSE)
- SkillSpector (NVIDIA, Apache-2.0) is installed separately and only invoked; no SkillSpector code is included in this repository.
- This is an independent project, not affiliated with NVIDIA or Anthropic. Claude is a trademark of Anthropic.
- Made by Innoaz (이노아즈)

Please report security issues (e.g. ways to bypass detection) as described in [SECURITY.md](SECURITY.md), not in public issues.
