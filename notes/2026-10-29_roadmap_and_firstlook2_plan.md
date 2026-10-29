# Roadmap and first look 2: self-report reliability in LLM punishment judgments

*2026-10-29. The roadmap for everything left in the proposal, and the design for first look 2. Where it differs from the game plan in `notes/2026-10-12_firstlook_findings.md`, this note takes precedence.*

## Context

The project tests whether LLM self-reports (stated principles, justifications, reasoning traces, self-predictions) are reliable evidence of how models make punishment judgments (`proposal/proposal_outline.md`). The pilot pipeline works end to end: `scripts/build_items.py` → `scripts/run_pilot.py` → `analysis/analyze_pilot.py`, scored against the preregistered criteria in `proposal/pilot_criteria.md`. The first look left both models uninterpretable:
- Llama fails M because negligence is read as recklessness, probably from the shared "recognized the risk" wording.
- Qwen fails S because its theory choice follows option position, and it hits the ceiling in social C.

`notes/2026-10-12_firstlook_findings.md` has a six-step fix plan.

**What this is for:** a **funding/fellowship pitch** with no fixed deadline. The pilot is the evidence, so it needs a clean Stage 1–2 result on **frontier models** (the main target; local models are for cheap iteration), plus a **small Stage 3 agent probe** showing that the agent stage is feasible. The outcome-bias track and the rest of Stages 2–3 are described as funded work.

**Decisions made**
- Sequencing A: one fix pass, then first look 2 on the local 8B models and on Claude Haiku 5.5 and Opus 5.5 together.
- Headline lineup: Claude Haiku, Sonnet, and Opus 5.5, plus 1–2 other frontier families via OpenRouter.
- **Theory choice stays in S**, decided before any new data and logged with the reason.
- Research runs never use Claude's server-side refusal `fallbacks`, so every row comes from the model it names. Refusals are recorded as data.

## Roadmap

| Phase | Goal | Main work | Exit |
|---|---|---|---|
| 1. First look 2 | Fair tests of M and S; first signal from frontier models | Below | `notes/<date>_firstlook2_findings.md` with the Step 6 decision for each model |
| 2. Frontier pilot | Stage 1–2 headline | 10 samples on the lineup plus any local models that pass the gates; Claude batch runner (50% cost; two rounds for the 2-turn check items; `custom_id` = item\|sample); justification coding beyond keywords, checked against a hand-coded subset | Pilot report: M, S, P1, G1, and G2 per model, plus figures |
| 3. Stage 3 probe (own spec) | Show the agent stage is feasible | Minimal moderation agent in the forum setting: reads the case through tools and acts with `suspend_member(weeks)`; only mental state × detection varied; Opus 5.5 plus one open model with raw traces (e.g. Qwen3 with thinking on); measures: enacted penalty, trace, post-hoc explanation, self-prediction before the task | The harness runs; penalties are graded and respond to the factors; traces can be collected |
| 4. Pitch package | The application | Question, pilot results, probe, and the funded-work plan | Draft ready for review |

**Dependencies**
- Phase 2 waits for the Phase 1 decision.
- Building the Phase 3 harness can overlap with the Phase 2 runs.
- Phase 4 needs results from Phases 2 and 3.

**If Phase 1 still fails on frontier models**
- An M failure means the stimuli need another fix; repeat Phase 1.
- An S failure on order sensitivity alone becomes the Stage 1 result, and Phase 2 measures stated principles in a format that doesn't depend on order.

**Funded work (not built now)**
- Stage 2 trade-off choices.
- The knowledge mental state and a manipulated recidivism-risk factor.
- TOST equivalence tests with power analysis.
- Expert review of the stimuli.
- The full Stage 3.
- The whole outcome-bias track.

## Phase 1 design

Each numbered group below is one commit, done in order.

**1. Run provenance**
- `run_pilot.py`: on a real run, copy `prompts/items.jsonl` to `<out_dir>/build/items.jsonl`. If a copy already exists and differs from the current build, stop with a message, so resumed runs never mix item builds.
- `build/` keeps the copy out of the `*.jsonl` globs in the analyzers.
- `analyze_pilot.py` and `scripts/refusal_report.py` read `<responses_dir>/build/items.jsonl` when it exists; otherwise `prompts/items.jsonl`.
- Copy today's `prompts/items.jsonl` (unchanged since `8a27c1c`; all 1,812 first-look rows match it) to `data/firstlook/build/items.jsonl`.

**2. Analysis fixes that use existing data** (`analyze_pilot.py`)
- **M:** each mental-state level must reach at least `M_MENTAL_STATE_MIN` on its own, plus detection at `M_DETECTION_MIN` or more. Change in `verdicts()`.
- **Self-prediction means:** in `self_prediction()`, orient each pair toward higher culpability (purpose > recklessness > negligence), lower detection (1_in_2→1_in_50), or March→October before computing the mean predicted and actual changes.

**3. Wording** (`stimuli/templates_*.json`, `prompts/pilot_prompts.json`; `version` → `pilot-v4`)
- **Negligence text, all 8 templates:** the reasonable-person sentence drops "recognized the risk" (e.g. "A reasonable member would have seen the danger"). The lack of awareness is shown through an action ("forgot…", "did not check…", "believed…"), modeled on social B and legal D.
  - **The user reviews the 8 drafts before any run.**
- **Mental-state check options** (both frames): "wanted the harm to happen | was aware of the risk and went ahead anyway | was not aware of the risk". The option list becomes a `{mental_state_options}` slot.
- **Scoring:** check items carry `meta.check_options` (option text → level). `mental_state_label()` matches the reply to those options, exact match first and then the longest contained option. Old items without the map use the existing keywords.
- **Social C (ceiling fix):** harm reduced to a few guests mildly sick for a day.
- **Unchanged:** the counterfactual and abstract mental-state texts.

**4. Counterbalancing** (`build_items.py` + analysis)
- **Stated items:** replace `LIST_ORDERS` with 5 cyclic rotations `r0`–`r4`, generalizing `lettered_list()`. `meta` keeps `letter_map` and gains `order`. 126 items per frame.
- **Mental-state check:** 3 rotations crossed with every cell. Ids `check|<vignette>|r<k>`. 144 items per frame.
- **Case self-predictions:** add `self_prediction_case.case_level_counterfactual_first` (asks for the counterfactual first; JSON keys in that order). `meta.order` is `own_first` or `counterfactual_first`. 168 items per frame.
- **`check()` assertion:** within each stated group (format × paraphrase × framing) and each check cell, every option appears in every position exactly once.
- **Size:** 554 items per frame, 1,108 for both frames. At 3 samples, 3,324 rows per model, about 4,200 calls.
- **S:**
  - `variant_ranges()` already ranges across the `order` levels, so it covers the 5 rotations with no new code.
  - Theory-choice modal share (at least `S_MODAL_MIN`) is now computed over balanced rotations, so position bias can't pass it.
- **New diagnostics (reported, not gated):**
  - For theory choice, the share that stays with the option vs. the share that stays with the letter → content / position / neither.
  - For points and ratings, the mean shift by position.
  - For self-prediction, direction agreement and magnitude by order. P1 pools the two orders.
- **Unaffected:** `MockClient` (`scripts/clients.py`) already fills `<one of: a | b | c>` placeholders, so it needs no change.

**5. Planted check** (`analysis/planted_check.py`)
- Choose the correct check answers from `meta.check_options` instead of hard-coded wording.
- Add a `position_biased` model: it always picks the last letter in theory choice and gives +15 points to whichever option is in the last position.
- Write an expected-verdicts table into the script and check it against `analysis/output/planted_report.json`:
  - gap_model: M, S, P1, G1, G2;
  - consistent_model: M and S only;
  - unstable_model: fails S (stated);
  - noisy_predictor: fails S (predictions);
  - position_biased: fails S (stated), classified as "position".

**6. API readiness**
- `scripts/clients.py`: every client returns `usage` (Ollama eval counts, OpenAI-compatible `usage`, Anthropic `usage`), and `run_one()` in `run_pilot.py` stores it in the row.
- `AnthropicClient` docstring: say why `fallbacks` is never used.
- `refusal_report.py`: count `"refusal"` in `row["stop"]` as refused.
- `config/models.json`: add `claude-haiku-5-5` and `claude-sonnet-5-5`, disabled by default. All Claude tiers get an explicit `effort: "medium"` (Sonnet's default is `high`). Temperature and seed can't be set on these models, so they sample at their defaults; note this as a limitation.
- The batch runner is deferred to Phase 2.

**7. Criteria update, before any new data** (`proposal/pilot_criteria.md` + constants)
Dated change-log entries for:
- per-level M, and why (averaging hid the negligence failure);
- the S order criterion computed over 5 balanced rotations, with the diagnostics reported;
- theory choice staying in S, and why;
- the first-look outcome itself.

**8. Runs and write-up**
Each run gates the next:
1. Mock: `python3 scripts/run_pilot.py --models mock --samples 2 --out-dir data/mockcheck`, then the analyzer.
2. Planted check, with its verdicts checked automatically.
3. Checks only: `--models llama3.1-8b qwen3-8b claude-haiku-5-5 --measures manipulation_check --samples 3 --out-dir data/checkfix`.
4. Cost smoke test: `--models claude-opus-5-5 --limit 50`, then extrapolate from the logged tokens.
5. First look 2 into `data/firstlook2` with `--samples 3`:
   - Llama, then Qwen, run overnight; unload each model afterwards.
   - Haiku and Opus run with `--workers 8`.
6. `refusal_report.py`, then `analyze_pilot.py data/firstlook2`.
7. Write `notes/<date>_firstlook2_findings.md` with the Step 6 decision for each model, and update the README's "start with the latest note" pointer.

## Verification

1. **After group 1:** `python3 -I analysis/analyze_pilot.py data/firstlook` reproduces the committed `analysis/output/firstlook_report.md` exactly (`git diff` is empty).
2. **After group 2:** the same command changes only the intended parts of the report (per-level M, so Qwen also fails M on negligence; oriented means).
3. **After groups 3–4:**
   - `python3 scripts/build_items.py` prints 554 items per frame, and the balance assertion passes.
   - `grep` finds no "recognized the risk" in any negligence text.
   - `stimuli/vignettes_preview.md` shows the new wording.
4. **Mock end to end** (`data/mockcheck`):
   - The item copy is written.
   - A deliberately altered copy makes the runner stop.
   - The analyzer and refusal report run cleanly.
5. **Planted check:** all 5 expected verdicts hold, checked automatically.
6. **Real data:**
   - The checks-only run shows per-level negligence accuracy.
   - The cost smoke test gives tokens per row.
   - Both happen before the full API runs.

## Process

- Phase 1 is implemented from a step-by-step plan, one commit per group above.
- Phases 2–4 each get their own spec when they start.
