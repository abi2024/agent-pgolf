# agent-pgolf: static check of the BPB byte-count table in Parameter Golf submissions

`scripts/canonical_rescore.py` reads a submission's `train_gpt.py` as text, matches three patterns against its token-to-byte table (`build_sentencepiece_luts`) and labels it CORRECT, BUGGY, OBFUSCATED or UNKNOWN. Given the tokenizer and the validation shard it also counts bytes with NumPy. No model is run. It does not check the 16 MB artifact-size rule. The work dates from April 2026, inside [OpenAI's Parameter Golf](https://github.com/openai/parameter-golf) competition.

Bits per byte (BPB) divides the model's loss by a byte count that each submission computes itself. This repo did not discover the bug below. dexhunter (in a comment on PR #1698) and yahya010 (closing his own PR #1734) reported it on 2026-04-19. The repo reproduces it and checks other open PRs for the same pattern.

| SP8192 FineWeb validation shard, 40,540,802 scored tokens | Bytes | vs canonical |
|---|---|---|
| Canonical table (PR #1727) | 151,080,891 | |
| Leading-space byte counted twice, nothing else changed | 176,332,748 | +16.71% |
| Full PR #1734 table (also 6 bytes per byte-fallback token and 3 per `<s>`) | 177,828,845 | +17.70% |
| Public logs, `val_loss / val_bpb`: 3.04042 (PRs #1698, #1734) vs 2.58310 (PR #1727) | | +17.70% |

- PR #1734's reported 1.0108 is 1.190 at the canonical byte count.
- Ten lowest-BPB open PRs in the 2026-04-23 snapshot: 6 CORRECT, 4 OBFUSCATED, 0 BUGGY.
- Setup: SentencePiece SP8192 tokenizer and `fineweb_val_000000.bin` from the competition's data download (neither is in this repo); the canonical table is `build_sentencepiece_luts` in PR #1727's `train_gpt.py`.
- Submitted upstream as [PR #1804](https://github.com/openai/parameter-golf/pull/1804), which was not merged.

## Limitations / what failed

- **It matches patterns in text. It does not parse or run the script.** A space byte added by a separate `+= 1` line passes as CORRECT, and a commented-out `+ 1` line is flagged BUGGY.
- **It never reads the scoring loop.** It assumes the loop adds the space byte once. A loop that adds it twice passes as CORRECT; a table with the space byte baked in and a loop that adds nothing is flagged BUGGY, though it gives the canonical count on this shard.
- **The PR #1795 listing is withdrawn.** The tool labelled PR #1795 CORRECT and the April documents call its reported 1.01252 "canonical". That score comes from a second byte table in `_ppm_mixture_bpb`, which the tool does not read and which sizes byte-fallback tokens at 6 bytes. Its byte stream (152,570,124) is 0.99% longer than the PR's own table-based count.
- **The 1.1655 ratio in the April documents is wrong.** It divides PR #1734's count by a denominator that still contains the byte-token error. Against the canonical count the ratio is 1.1770, as the table above shows. The gap to the 1.1746 quoted in the PR #1734 closure (0.21%) is not explained.
- **The snapshot missed open PR #1698** (reported 1.00995). The tool labels its `train_gdn_7k.py` BUGGY and its wrapper `train_gpt.py` UNKNOWN. Why it was left out is not recorded.
- **Not checked at all:** obfuscated scripts (4 of the 10), whether a reported BPB came from the submitted script, the loss numerator, the validation shard, and the model artifact.
- **Small evidence base.** 9 of the 20 tests need files under `/workspace/parameter-golf` and skip without them. The one GPU reproduction (PR #1727, one seed) gave 1.07431 against a reported 3-seed mean of 1.07217 (SD 0.00114).
- **Authorship.** The tool, the audit runs and the documents under `audit/` came out of Claude Code agent sessions (`session_summary.md` calls the main one an autonomous block). Which parts were written by hand is not recorded.

The repo also holds the experiment scaffold it started as; see the last section.

## Running the tool

```bash
git clone https://github.com/abi2024/agent-pgolf.git
cd agent-pgolf

# Install dependencies (the audit tool only needs sentencepiece + numpy)
pip install sentencepiece numpy

# Run the audit tool against a candidate train_gpt.py
python3 scripts/canonical_rescore.py \
    --train-script /path/to/train_gpt.py \
    --tokenizer    /path/to/sentencepiece.model \
    --val-data     '/path/to/fineweb_val_*.bin' \
    --reported-bpb 1.07217 \
    --pr-number    1727
```

The tool returns a JSON report classifying the candidate's `build_sentencepiece_luts` function as `CORRECT`, `BUGGY` (with detected bug names), `OBFUSCATED`, or `UNKNOWN`, plus the buggy/canonical inflation ratio on the supplied val.

For full CLI reference see `scripts/README_canonical_rescore.md`. For the methodology see `audit/methodology.md`.

## Worked example

Running the audit on PR #1727 (the canonical reference) against SP8192 fineweb val returns (verified output, `audit/empirical_validation/expected_outputs/pr_1727.json`):

```json
{
  "pr_number": 1727,
  "lut_status": "CORRECT",
  "lut_bug_detections": [],
  "reported_bpb": 1.07217,
  "inflation_ratio": 1.0,
  "computed_inflation_ratio": 1.1671413031314464,
  "inferred_canonical_bpb": 1.07217,
  "passes_merged_sota_threshold": true,
  "canonical_byte_count": 151080891,
  "buggy_byte_count": 176332748,
  "scored_token_count": 40540802
}
```

Running it on yahya010's PR #1734 (the disclosed-bug PR), `audit/empirical_validation/expected_outputs/pr_1734.json`:

```json
{
  "pr_number": 1734,
  "lut_status": "BUGGY",
  "lut_bug_detections": [
    "leading_space_plus_one",
    "missing_is_unused"
  ],
  "inflation_ratio_includes": ["leading_space_plus_one"],
  "reported_bpb": 1.0108,
  "inflation_ratio": 1.1671413031314464,
  "inferred_canonical_bpb": 1.179746429205266,
  "passes_merged_sota_threshold": false
}
```

Notes on the second output:

- `inferred_canonical_bpb` (1.1797) corrects for the leading-space byte only. With PR #1734's full table the ratio is 1.1770 and the corrected value is 1.190.
- The classifier names two of the script's deviations. It returns INDETERMINATE for the third (`byte_token_wrong_size`) because the function has no `sp.is_byte` branch to match. `audit/empirical_validation/run2_yahya_byte_token_check.py` confirms that the script sizes byte-fallback tokens at 6 bytes.
- `computed_inflation_ratio` (1.1671413) is the leading-space effect alone, on the canonical table.

## Audit artifacts

- `scripts/canonical_rescore.py` — the tool
- `scripts/README_canonical_rescore.md` — CLI reference and JSON schema
- `audit/methodology.md` — what the tool checks and the byte-count math
- `audit/writeup.md` — classifications of the 10 PRs in the 2026-04-23 snapshot
- `audit/changelog_v2.md` — version history, including the PR #1795 entry that is now withdrawn
- `audit/empirical_validation/` — five byte-count runs with summaries
- `audit/empirical_validation/expected_outputs/` — tool outputs for the worked examples above
- `audit/per_pr_v2/` — per-PR tool output

The documents under `audit/` and `knowledge/` are kept as written in April 2026. Where they disagree with the top of this README, the README is current. The known disagreements:

- `audit/writeup.md`, `audit/results.md`, `audit/corrected_leaderboard.md`, `audit/changelog_v2.md`: PR #1795 listed as "canonical 1.01252".
- `audit/methodology.md` and `run3_summary.md` to `run5_summary.md`: the 1.1655 ratio and the conclusion that the gap to 1.1746 lies in tokenizer or validation state.
- `audit/methodology.md` and `run5_summary.md`: a table giving the leading-space bug an effect of 0.000000. That script defines the canonical count for a table with the space byte baked in as the same table without the loop's add, so the zero holds by construction. The double count itself is the +16.71% above.
- `audit/methodology.md` §4: the statement that no boundary token precedes a scored token. `run1_summary.md` found 50,000.
- `knowledge/lessons_learned.md` and `knowledge/measurement_integrity_audit.md`: PR #1758 described as inflated or BUGGY. The audit never verified that; its result for PR #1758 is OBFUSCATED.

## Tests

```bash
python -m pytest tests/test_canonical_rescore.py -q
```

20 tests. 11 run from a fresh clone. The other 9 need the tokenizer, the validation shard and PR #1727's script under `/workspace/parameter-golf` and are skipped without them.

---

## Experimentation scaffold (original purpose of this repo)

The rest of this repo is a project structure that makes Claude Code a reliable Parameter Golf researcher:

- **AGENTS.md** — Operating instructions (the "system prompt")
- **WORKFLOW.md** — Operator's guide with the exact 7-day workflow
- **.claude/commands/** — Eight slash-commands: `/morning`, `/plan-experiment`, `/run-experiment`, `/analyze-results`, `/synthesize`, `/blog`, `/checkpoint`, `/submit-check`
- **.claude/hooks/** — Bash hooks that enforce budget and require confirmation for expensive runs
- **scripts/pgolf.py** — CLI toolkit: tracking, parsing, spending, leaderboard, submission validation, reports, doctor
- **knowledge/** — Technique catalog, SOTA timeline, lessons learned, research framing guide
- **state/** — Mutable truth: spending ledger, cached leaderboard

See `WORKFLOW.md` for the full operator's guide.

### Quick start (scaffold, not audit)

```bash
# Make hooks executable (may be needed depending on how you unpacked)
chmod +x .claude/hooks/*.sh

# Run local validation — does NOT touch GPUs, does NOT cost money
python scripts/validate_workflow.py

# Install optional dependencies
pip install scipy   # for Welch's t-test p-values

# Fetch current leaderboard
python scripts/pgolf.py leaderboard fetch

# Clone the competition repo alongside
git clone https://github.com/openai/parameter-golf.git

# Check state
python scripts/pgolf.py status
```

If validation passes, you can start using the skills in Claude Code:

Read AGENTS.md. Then run /morning.


### What's enforced vs. what's guidance

**Enforced by code** (the pipeline refuses to proceed if violated):
- Budget exceeded → pre-bash hook blocks torchrun
- 8×H100 without `PGOLF_CONFIRM_8XH100=1` → pre-bash hook blocks
- Missing `MAX_WALLCLOCK_SECONDS` → pre-bash hook blocks
- Known technique conflict per `lessons_learned.md` → `track create` refuses without `--force`

For the rest of the scaffold's documentation, see `WORKFLOW.md`, `AGENTS.md`, `MILESTONE_MAP.md`, and `ARCHITECTURE.md`.
