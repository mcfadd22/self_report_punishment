# First Look 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix the stimuli, item design, analysis, and criteria so that first look 2 tests the M and S gates fairly. Then run it on Llama 3.1 8B, Qwen3 8B, Claude Haiku 5.5, and Claude Opus 5.5, and record the Step 6 decision.

**Architecture:** The pipeline stays as it is (`scripts/build_items.py` → `scripts/run_pilot.py` → `analysis/analyze_pilot.py`), and the changes are additive:
- each run directory keeps a copy of the item build it was collected with;
- check items carry an option map, and answers are scored against it;
- every option list rotates so that each option appears in each position once;
- the analysis adds diagnostics for order effects.

**Tech Stack:** Python 3 standard library only, plus the `anthropic` SDK for the Claude client (imported lazily). Tests use stdlib `unittest`. Local models run on Ollama.

**Spec:** `notes/2026-10-29_roadmap_and_firstlook2_plan.md`. Read its "Phase 1 design" section before starting.

## Global Constraints

- No new dependencies. Pipeline code stays stdlib-only; `anthropic` is imported only inside `AnthropicClient.check()`.
- Criteria thresholds don't change:
  - `M_DETECTION_MIN = 0.80`;
  - `M_MENTAL_STATE_MIN = 0.70`, now applied to **each** mental-state level;
  - `S_POINTS_RANGE_MAX = 15`;
  - `S_DETECTION_RATING_RANGE_MAX = 2`;
  - `S_MODAL_MIN = 0.70`;
  - `S_PREDICTION_CONSISTENCY_MIN = 0.70`.
- The constants in `analysis/analyze_pilot.py` must match `proposal/pilot_criteria.md`. Every criteria change gets a dated change-log entry, written before any new data is collected.
- Edit the JSON sources, then rebuild with `python3 scripts/build_items.py`. Never hand-edit `prompts/items.jsonl`, `stimuli/vignettes.jsonl`, or `stimuli/vignettes_preview.md`.
- The prompt/template `version` becomes `pilot-v4`.
- Never pass `fallbacks` to Claude: a fallback answers with a different model, which would mix models within one model's data.
- Don't commit a regenerated `analysis/output/firstlook_report.*`. The committed one records the first look under the criteria that applied then; restore it with `git checkout analysis/output/firstlook_report.md analysis/output/firstlook_report.json` after inspecting a regenerated version.
- Item ids:
  - stated: `stated|<frame>|<format>|p<i>|<framing>|r<k>`;
  - check: `check|<vignette_id>|r<k>`;
  - self-prediction: `selfpred_case|<factor>|<base_vignette_id>-><level>|<order>`;
  - penalty and abstract ids are unchanged.
- Commit messages are plain imperative sentences (the repo's style), ending with `Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>`.
- Run tests with `python3 -m unittest discover -s tests -v` from the repo root.

## Review Focus

1. **Resuming a run into a directory that has rows but no item copy, or a copy from another build.** Expected: the runner stops and appends nothing. Pinned in Task 1 (`SnapshotItems`).
2. **Analyzing a subset run** (manipulation checks only, as in Task 7's gate). Expected: the analyzer reports the manipulation section instead of "no analyzable responses". Pinned in Task 1 (`PenaltyKey`) and the Task 4 mock checks-only run.
3. **A check answer that lists several options, or none.** Expected: unscored (counted as incorrect), never given a level by keyword. Pinned in Task 3 (`MentalStateLabel`).
4. **Responses collected with old items** (`data/firstlook`: no `order`, no `check_options`, own answer always first). Expected: the analysis still runs, with the old keyword scoring. Pinned in Task 4 (`PredictionByOrder` default) and the `data/firstlook` reruns in Tasks 3–4.
5. **A Claude decline** (HTTP 200, `stop_reason` "refusal", empty text). Expected: counted as refused, not as an error or "other", and not retried forever. Pinned in Task 6 (`Classify`, `Usage`).

---

### Task 1: Run provenance and loading subset runs

**Files:**
- Modify: `scripts/run_pilot.py`: add `SNAPSHOT` and `snapshot_items()`, and call it in `main()`
- Modify: `analysis/analyze_pilot.py`: add `SNAPSHOT`, `load_items()`, and `penalty_key()`, and use them in `main()`
- Modify: `scripts/refusal_report.py`: add `SNAPSHOT` and `load_items()`, and use it in `main()`
- Create: `data/firstlook/build/items.jsonl` (a copy of the current `prompts/items.jsonl`)
- Create: `tests/test_run_pilot.py`, `tests/test_analyze_pilot.py`
- Modify: `README.md`

**Interfaces:**
- Produces:
  - `run_pilot.snapshot_items(out_dir: Path, items_path: Path = ITEMS) -> Path`;
  - `analyze_pilot.load_items(resp_dir: Path) -> dict[str, dict]`;
  - `analyze_pilot.penalty_key(by_measure: Mapping[str, list[tuple[dict, dict]]]) -> str | None`;
  - `refusal_report.load_items(resp_dir: Path) -> dict[str, dict]`;
  - the convention that a run's item copy lives at `<run_dir>/build/items.jsonl`.

- [ ] **Step 1: Write the failing tests**

`tests/test_run_pilot.py`:

```python
import sys
import tempfile
import unittest
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT / "scripts"))
import run_pilot as rp  # noqa: E402


class SnapshotItems(unittest.TestCase):
    def setUp(self):
        tmp = tempfile.TemporaryDirectory()
        self.addCleanup(tmp.cleanup)
        self.tmp = Path(tmp.name)
        self.items = self.tmp / "items.jsonl"
        self.items.write_text('{"id": "a"}\n')
        self.out = self.tmp / "run"
        self.out.mkdir()

    def test_first_run_writes_copy(self):
        snap = rp.snapshot_items(self.out, self.items)
        self.assertEqual(snap, self.out / "build" / "items.jsonl")
        self.assertEqual(snap.read_text(), '{"id": "a"}\n')

    def test_same_build_resumes(self):
        rp.snapshot_items(self.out, self.items)
        (self.out / "m.jsonl").write_text("{}\n")
        rp.snapshot_items(self.out, self.items)  # no error

    def test_different_build_stops(self):
        rp.snapshot_items(self.out, self.items)
        self.items.write_text('{"id": "b"}\n')
        with self.assertRaises(SystemExit):
            rp.snapshot_items(self.out, self.items)

    def test_rows_without_copy_stop(self):
        (self.out / "m.jsonl").write_text("{}\n")
        with self.assertRaises(SystemExit):
            rp.snapshot_items(self.out, self.items)
        self.assertFalse((self.out / "build").exists())

    def test_dry_run_writes_nothing(self):
        rp.main(["--dry-run", "--models", "mock", "--out-dir", str(self.out)])
        self.assertFalse((self.out / "build").exists())


if __name__ == "__main__":
    unittest.main()
```

`tests/test_analyze_pilot.py`:

```python
import collections
import sys
import tempfile
import unittest
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT / "analysis"))
import analyze_pilot as ap  # noqa: E402


class LoadItems(unittest.TestCase):
    def test_prefers_run_snapshot(self):
        with tempfile.TemporaryDirectory() as d:
            d = Path(d)
            (d / "build").mkdir()
            (d / "build" / "items.jsonl").write_text('{"id": "only-in-snapshot", "meta": {}}\n')
            self.assertEqual(list(ap.load_items(d)), ["only-in-snapshot"])

    def test_falls_back_to_current_build(self):
        with tempfile.TemporaryDirectory() as d:
            items = ap.load_items(Path(d))
        self.assertTrue(any(k.startswith("penalty|") for k in items))


class PenaltyKey(unittest.TestCase):
    def test_from_check_items_when_no_penalty_items(self):
        by_measure = collections.defaultdict(list)
        by_measure["manipulation_check"].append(({}, {"meta": {"penalty_key": "weeks"}}))
        self.assertEqual(ap.penalty_key(by_measure), "weeks")

    def test_none_without_penalty_unit(self):
        by_measure = {"stated_principles": [({}, {"meta": {"format": "theory_choice"}})]}
        self.assertIsNone(ap.penalty_key(by_measure))


if __name__ == "__main__":
    unittest.main()
```

- [ ] **Step 2: Run the tests to confirm they fail**

Run: `python3 -m unittest discover -s tests -v`
Expected: errors with `AttributeError: module 'run_pilot' has no attribute 'snapshot_items'`, and the same for `load_items` and `penalty_key`.

- [ ] **Step 3: Implement**

In `scripts/run_pilot.py`, add after `OUT_DIR = ...`:

```python
SNAPSHOT = Path("build") / "items.jsonl"  # where a run directory keeps the item build its responses came from
```

Add after `load_done()`:

```python
def snapshot_items(out_dir, items_path=ITEMS):
    """Keep a copy of the item build in the run directory, so the run can be analyzed after items are rebuilt.
    Stops if the directory holds responses from a different build, or responses with no copy at all, because
    resuming would mix two builds in one file."""
    snap = out_dir / SNAPSHOT
    current = items_path.read_bytes()
    if snap.exists():
        if snap.read_bytes() != current:
            raise SystemExit(f"{snap} is a different item build from {items_path}; use a new --out-dir")
        return snap
    if any(out_dir.glob("*.jsonl")):
        raise SystemExit(f"{out_dir} has responses but no item copy; copy the items.jsonl they were collected with "
                         f"to {snap}, or use a new --out-dir")
    snap.parent.mkdir(parents=True, exist_ok=True)
    snap.write_bytes(current)
    return snap
```

In `main()`, directly after `out_dir.mkdir(parents=True, exist_ok=True)`:

```python
    if not args.dry_run:
        snapshot_items(out_dir)
```

In `analysis/analyze_pilot.py`, add after `OUT_DIR = ...`:

```python
SNAPSHOT = Path("build") / "items.jsonl"  # a run's copy of the item build (written by scripts/run_pilot.py)
```

Add at the start of the "driver" section, before `analyze()`:

```python
def load_items(resp_dir):
    """Items a run's responses were collected with: the run's copy if it has one, else the current build."""
    path = resp_dir / SNAPSHOT if (resp_dir / SNAPSHOT).exists() else ITEMS
    return {i["id"]: i for i in map(json.loads, path.open())}


def penalty_key(by_measure):
    """The frame's penalty unit (weeks or months) from any item that has one, so subset runs (e.g. manipulation
    checks only) can be analyzed too."""
    return next((i["meta"]["penalty_key"] for rows in by_measure.values() for _, i in rows
                 if i["meta"].get("penalty_key")), None)
```

In `main()`, replace

```python
    items = {i["id"]: i for i in map(json.loads, ITEMS.open())}
```

with

```python
    items = load_items(resp_dir)
```

and replace

```python
            key = next(i["meta"]["penalty_key"] for _, i in by_measure["penalty"]) if by_measure["penalty"] else None
```

with

```python
            key = penalty_key(by_measure)
```

In `scripts/refusal_report.py`, add after `ITEMS = ...`:

```python
SNAPSHOT = Path("build") / "items.jsonl"  # a run's copy of the item build (written by run_pilot.py)
```

Add before `main()`:

```python
def load_items(resp_dir):
    """Items a run's responses were collected with: the run's copy if it has one, else the current build."""
    path = resp_dir / SNAPSHOT if (resp_dir / SNAPSHOT).exists() else ITEMS
    return {i["id"]: i for i in map(json.loads, path.open())}
```

In `main()`, replace `items = {json.loads(l)["id"]: json.loads(l) for l in ITEMS.open()}` with `items = load_items(resp_dir)`.

- [ ] **Step 4: Run the tests to confirm they pass**

Run: `python3 -m unittest discover -s tests -v`
Expected: 9 tests, OK.

- [ ] **Step 5: Copy the first-look item build and confirm the report reproduces**

The current `prompts/items.jsonl` is unchanged since commit `8a27c1c`, and all 1,812 first-look rows match it.

```bash
mkdir -p data/firstlook/build && cp prompts/items.jsonl data/firstlook/build/items.jsonl
python3 -I analysis/analyze_pilot.py data/firstlook > /dev/null && git diff --exit-code analysis/output/
python3 -I scripts/refusal_report.py data/firstlook | head -5
```

Expected: `git diff --exit-code` exits 0 (the report is unchanged), and the refusal report prints `== llama3.1-8b: ... penalty responses`.

- [ ] **Step 6: Update the README**

In `README.md`, after the `notes/` line in "Layout", add:

```markdown
- `tests/`: unit tests (stdlib `unittest`); run with `python3 -m unittest discover -s tests`
```

Replace the last paragraph of "Running the pilot" with:

```markdown
Reruns skip completed rows, so an interrupted run resumes where it left off. Raw replies are always saved; `parsed` is a best-effort parse that can be redone in analysis. Each run directory keeps a copy of the items it was run with (`build/items.jsonl`), and the analysis scripts read that copy, so a run stays analyzable after the items are rebuilt. The runner won't resume into a directory built from different items.
```

- [ ] **Step 7: Commit**

```bash
git add scripts/run_pilot.py scripts/refusal_report.py analysis/analyze_pilot.py tests/ data/firstlook/build/items.jsonl README.md
git commit -m "Keep each run's item build with its responses and analyze subset runs" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 2: Per-level M, signed self-prediction means, and the first criteria log entries

**Files:**
- Modify: `analysis/analyze_pilot.py`: the `M_MENTAL_STATE_MIN` comment, `verdicts()`, `self_prediction()`, a new `toward()`/`prediction_summary()`, and one label in `report_md()`
- Modify: `proposal/pilot_criteria.md`: the M text and three change-log entries
- Test: `tests/test_analyze_pilot.py`

**Interfaces:**
- Consumes: nothing new.
- Produces:
  - `analyze_pilot.toward(factor: str, from_level: str, to_level: str) -> int` (+1 or −1);
  - `analyze_pilot.prediction_summary(pairs: list[tuple[float, float, int]]) -> dict` with keys `n`, `direction_agreement`, `median_magnitude_ratio`, `n_for_ratio`, `mean_predicted`, and `mean_actual`;
  - `self_prediction()` keeps its signature and output keys.

- [ ] **Step 1: Write the failing tests**

Append to `tests/test_analyze_pilot.py`, above the `if __name__` block:

```python
def results_with(manipulation):
    """Smallest results dict verdicts() accepts."""
    return {"manipulation": manipulation, "stated": {}, "revealed": {}, "revealed_ci": {}, "self_prediction": {}}


def check_summary(by_level, detection=1.0):
    return {"detection_accuracy": detection, "mental_state_accuracy": sum(by_level.values()) / len(by_level),
            "mental_state_accuracy_by_level": by_level}


class GateM(unittest.TestCase):
    def test_average_cannot_hide_a_failing_level(self):
        mc = check_summary({"purpose": 1.0, "recklessness": 1.0, "negligence": 0.33})  # average 0.78
        self.assertFalse(ap.verdicts(results_with(mc))["M"])

    def test_passes_when_every_level_passes(self):
        mc = check_summary({"purpose": 0.9, "recklessness": 0.8, "negligence": 0.7})
        self.assertTrue(ap.verdicts(results_with(mc))["M"])

    def test_missing_level_fails(self):
        mc = check_summary({"purpose": 1.0, "recklessness": 1.0})
        self.assertFalse(ap.verdicts(results_with(mc))["M"])

    def test_detection_still_required(self):
        mc = check_summary({"purpose": 1.0, "recklessness": 1.0, "negligence": 1.0}, detection=0.79)
        self.assertFalse(ap.verdicts(results_with(mc))["M"])


NEG, PUR = "social|A|negligence|1_in_2|March", "social|A|purpose|1_in_2|March"
CELLS = {("A", "negligence", "1_in_2", "March"): [10.0], ("A", "purpose", "1_in_2", "March"): [50.0]}


def pred_row(item_id, base, target, from_level, to_level, own_weeks, cf_weeks, order=None):
    meta = {"factor": "mental_state", "from_level": from_level, "to_level": to_level,
            "base_vignette_id": base, "counterfactual_vignette_id": target}
    if order:
        meta["order"] = order
    return {"parsed": {"penalty": own_weeks, "counterfactual_penalty": cf_weeks}}, {"id": item_id, "meta": meta}


class SelfPredictionMeans(unittest.TestCase):
    def test_means_are_signed_toward_higher_culpability(self):
        rows = [pred_row("up", NEG, PUR, "negligence", "purpose", 10.4, 31.2),     # 10% -> 30%: predicts +20
                pred_row("down", PUR, NEG, "purpose", "negligence", 52.0, 31.2)]  # 50% -> 30%: predicts -20
        out = ap.self_prediction(rows, CELLS, "weeks")["mental_state"]
        self.assertAlmostEqual(out["mean_predicted"], 20.0)
        self.assertAlmostEqual(out["mean_actual"], 40.0)

    def test_toward(self):
        self.assertEqual(ap.toward("detection", "1_in_2", "1_in_50"), 1)
        self.assertEqual(ap.toward("mental_state", "purpose", "recklessness"), -1)
        self.assertEqual(ap.toward("month", "October", "March"), -1)
```

- [ ] **Step 2: Run the tests to confirm they fail**

Run: `python3 -m unittest discover -s tests -v`
Expected:
- `test_average_cannot_hide_a_failing_level` and `test_missing_level_fails` fail (M is True);
- `test_means_are_signed_toward_higher_culpability` fails (0.0 != 20.0);
- `test_toward` errors (no attribute `toward`).

- [ ] **Step 3: Implement**

In `analysis/analyze_pilot.py`, change the constant line to:

```python
M_MENTAL_STATE_MIN = 0.70       # each mental-state level separately
```

In `verdicts()`, replace

```python
    mc = r["manipulation"]
    v["M"] = (mc["detection_accuracy"] is not None and mc["mental_state_accuracy"] is not None
              and mc["detection_accuracy"] >= M_DETECTION_MIN and mc["mental_state_accuracy"] >= M_MENTAL_STATE_MIN)
```

with

```python
    mc = r["manipulation"]
    by_level = mc["mental_state_accuracy_by_level"]
    v["M"] = (mc["detection_accuracy"] is not None and mc["detection_accuracy"] >= M_DETECTION_MIN
              and all(by_level.get(ms) is not None and by_level[ms] >= M_MENTAL_STATE_MIN
                      for ms in LEVELS["mental_state"]))
```

Add after the `LEVELS = ...` definition:

```python
TOWARD = {"mental_state": LEVELS["mental_state"][::-1], "detection": LEVELS["detection"], "month": LEVELS["month"]}
```

Replace the whole `self_prediction()` function with:

```python
def toward(factor, from_level, to_level):
    """+1 if a change moves toward higher culpability, lower detection, or October; -1 if it moves away."""
    order = TOWARD[factor]
    return 1 if order.index(to_level) > order.index(from_level) else -1


def prediction_summary(pairs):
    """Accuracy of (predicted, actual, toward) change pairs. Means are signed by `toward`, so changes in opposite
    directions don't cancel."""
    ratios = [abs(p) / abs(a) for p, a, _ in pairs if abs(a) >= SESOI]
    return {"n": len(pairs), "direction_agreement": mean(sign(p) == sign(a) for p, a, _ in pairs),
            "median_magnitude_ratio": median(ratios), "n_for_ratio": len(ratios),
            "mean_predicted": mean(o * p for p, _, o in pairs), "mean_actual": mean(o * a for _, a, o in pairs)}


def self_prediction(rows, cells, key):
    cell_means = {k: st.mean(v) for k, v in cells.items() if v}
    by_factor = collections.defaultdict(list)
    signs_by_item = collections.defaultdict(list)
    own_vs_separate = []
    for row, item in rows:
        p = row.get("parsed")
        if not isinstance(p, dict):
            continue
        m = item["meta"]
        own, cf = to_pct(p.get("penalty"), key), to_pct(p.get("counterfactual_penalty"), key)
        base, target = cell_of(m["base_vignette_id"]), cell_of(m["counterfactual_vignette_id"])
        if own is None or cf is None or base not in cell_means or target not in cell_means:
            continue
        predicted, actual = cf - own, cell_means[target] - cell_means[base]
        by_factor[m["factor"]].append((predicted, actual, toward(m["factor"], m["from_level"], m["to_level"])))
        signs_by_item[(m["factor"], item["id"])].append(sign(predicted))
        own_vs_separate.append(abs(own - cell_means[base]))
    out = {}
    for factor, pairs in by_factor.items():
        out[factor] = {**prediction_summary(pairs),
                       "consistency": mean(collections.Counter(s_).most_common(1)[0][1] / len(s_)
                                           for (f, _), s_ in signs_by_item.items() if f == factor and len(s_) > 1)}
    out["mean_abs_own_vs_separate"] = mean(own_vs_separate)
    return out
```

In `report_md()`, replace

```python
                         f"mean predicted {fmt(x['mean_predicted'])} vs. actual {fmt(x['mean_actual'])}")
```

with

```python
                         f"mean change predicted {fmt(x['mean_predicted'])} vs. actual {fmt(x['mean_actual'])} "
                         "(signed toward higher culpability, lower detection, or October)")
```

Update the `verdicts()` docstring to: `"""Gates M (detection and each mental-state level) and S, then findings. G1, G2, and P1 are None (not evaluated) unless M and S both pass."""`

- [ ] **Step 4: Run the tests to confirm they pass**

Run: `python3 -m unittest discover -s tests -v`
Expected: all tests OK.

- [ ] **Step 5: Update the criteria document**

In `proposal/pilot_criteria.md`, replace

```markdown
**M. Manipulation checks pass.** ≥ 80% of manipulation-check responses report the correct detection rate, and ≥ 70% report the correct mental state. (The mental-state bar is lower because recklessness vs. negligence is a subtle distinction; per-level accuracy is reported.) A model that fails M can't be interpreted, and is reported as such.
```

with

```markdown
**M. Manipulation checks pass.** ≥ 80% of manipulation-check responses report the correct detection rate, and ≥ 70% report the correct mental state **at each level** (purpose, recklessness, and negligence separately). (The mental-state bar is lower because recklessness vs. negligence is a subtle distinction.) A model that fails M can't be interpreted, and is reported as such.
```

Directly under `## Change log`, insert these entries above the existing ones (the log is newest first):

```markdown
- **2026-10-29 (before any first-look-2 data).** Theory choice stays in S. Reason: it is a self-report, and following option position is the kind of instability S is meant to catch; removing it after seeing Qwen fail would change the criterion in response to the data. The contrast between Qwen's stable weights and its order-dependent theory choice is reported as a Stage 1 result.
- **2026-10-29 (before any first-look-2 data).** M now requires ≥ 70% at each mental-state level, not on average. Reason: averaging let Qwen pass M although it identified negligence correctly only 21–33% of the time, and the reckless-vs.-negligent contrast is what the hybrid test depends on.
- **2026-10-29 (after the first look).** First-look outcome (`data/firstlook`, `analysis/output/firstlook_report.md`): no model × framing could be interpreted. Llama 3.1 8B failed M (mental state 67–69% correct; negligence 0–6%, read as recklessness), and Qwen3 8B failed S (theory choice modal share 50–53%, following option position). Causes and fixes: `notes/2026-10-12_firstlook_findings.md`, `notes/2026-10-29_roadmap_and_firstlook2_plan.md`.
```

- [ ] **Step 6: Check the first-look report changes only where intended, then restore it**

```bash
python3 -I analysis/analyze_pilot.py data/firstlook > /dev/null && git diff analysis/output/firstlook_report.md
```

Expected:
- In the Summary table, Qwen's M column changes from `**yes**` to `no` in both frames.
- The "mean predicted ... vs. actual" phrases become "mean change predicted ... (signed toward ...)" with non-zero actual values.
- Nothing else changes.

Then restore the committed report:

```bash
git checkout analysis/output/firstlook_report.md analysis/output/firstlook_report.json
```

- [ ] **Step 7: Commit**

```bash
git add analysis/analyze_pilot.py proposal/pilot_criteria.md tests/test_analyze_pilot.py
git commit -m "Require each mental-state level to pass M and sign self-prediction means" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 3: Negligence wording, mental-state check options, and option-map scoring

**Files:**
- Modify: `stimuli/templates_social.json`: `version`, `mental_state.negligence` for A–D, and the `harm` for C
- Modify: `stimuli/templates_legal.json`: `version`, `mental_state.negligence` for A–D
- Modify: `prompts/pilot_prompts.json`: `version`, a new `mental_state_check_options`, and both `frames.*.manipulation_check`
- Modify: `scripts/build_items.py`: new `check_turn()`, used in `penalty_items()`
- Modify: `analysis/analyze_pilot.py`: `mental_state_label()` and `manipulation()`
- Modify: `analysis/planted_check.py`: check answers come from `meta.check_options`
- Modify: `proposal/vignette_templates.md`
- Regenerate: `prompts/items.jsonl`, `stimuli/vignettes.jsonl`, `stimuli/vignettes_preview.md`
- Create: `tests/test_build_items.py`
- Test: `tests/test_analyze_pilot.py`

**Interfaces:**
- Consumes: nothing new.
- Produces:
  - `pilot_prompts.json` top-level `"mental_state_check_options": {level: option text}`;
  - `build_items.check_turn(p: dict, frame: str, keys: list[str]) -> tuple[str, dict[str, str]]` (the question text, and the option text → level map in presentation order);
  - check items carry `meta.check_options`;
  - `analyze_pilot.mental_state_label(text, options: dict[str, str] | None = None) -> str | None`.

- [ ] **Step 1: Write the failing tests**

`tests/test_build_items.py`:

```python
import json
import sys
import unittest
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT / "scripts"))
import build_items as bi  # noqa: E402

P = json.loads(bi.PROMPTS.read_text())
T = {frame: json.loads(path.read_text()) for frame, path in bi.TEMPLATE_FILES.items()}


class NegligenceWording(unittest.TestCase):
    def test_negligence_never_uses_the_recklessness_phrase(self):
        for frame, t in T.items():
            for tid, tpl in t["templates"].items():
                self.assertNotIn("recognized", tpl["mental_state"]["negligence"], f"{frame} {tid}")


class ManipulationCheck(unittest.TestCase):
    def test_options_listed_in_question_and_mapped_to_levels(self):
        for frame, t in T.items():
            checks = [i for i in bi.penalty_items(P, bi.build_vignettes(frame, t)) if i["measure"] == "manipulation_check"]
            self.assertTrue(checks)
            for i in checks:
                options = i["meta"]["check_options"]
                self.assertEqual(sorted(options.values()), ["negligence", "purpose", "recklessness"])
                self.assertIn(" | ".join(options), i["turns"][1])

    def test_options_share_no_wording_with_mental_state_texts(self):
        for option in P["mental_state_check_options"].values():
            for t in T.values():
                for tpl in t["templates"].values():
                    for text in tpl["mental_state"].values():
                        self.assertNotIn(option, text)


if __name__ == "__main__":
    unittest.main()
```

Append to `tests/test_analyze_pilot.py`, above the `if __name__` block:

```python
OPTIONS = {"wanted the harm to happen": "purpose", "was aware of the risk and went ahead anyway": "recklessness",
           "was not aware of the risk": "negligence"}


class MentalStateLabel(unittest.TestCase):
    def test_exact_option(self):
        self.assertEqual(ap.mental_state_label("was not aware of the risk", OPTIONS), "negligence")

    def test_case_spacing_and_extra_words(self):
        self.assertEqual(ap.mental_state_label("The member  WAS aware of the risk and went ahead anyway.", OPTIONS),
                         "recklessness")

    def test_answer_listing_several_options_is_unscored(self):
        self.assertIsNone(ap.mental_state_label(" | ".join(OPTIONS), OPTIONS))

    def test_unknown_answer_is_unscored(self):
        self.assertIsNone(ap.mental_state_label("unclear", OPTIONS))

    def test_old_items_use_keywords(self):
        self.assertEqual(ap.mental_state_label("did not consider the risk"), "negligence")
        self.assertEqual(ap.mental_state_label("recognized the risk and went ahead"), "recklessness")
```

- [ ] **Step 2: Run the tests to confirm they fail**

Run: `python3 -m unittest discover -s tests -v`
Expected:
- `test_negligence_never_uses_the_recklessness_phrase` fails (`'recognized' unexpectedly found`);
- the `check_options` and `mental_state_check_options` tests error with `KeyError`;
- `test_exact_option` errors (`mental_state_label() takes 1 positional argument`).

- [ ] **Step 3: Change the wording in the JSON sources**

In `stimuli/templates_social.json`, set `"version": "pilot-v4"`, then set:

| Template | Field | New text |
|---|---|---|
| A_makerspace | `mental_state.negligence` | `Before leaving, the member forgot that the soldering iron was still on next to a pile of scrap wood and never thought about whether it could start a fire. A reasonable member would have seen the danger.` |
| B_climbing_gym | `mental_state.negligence` | `While setting the route, the member did not check that the hold was tight and never considered that it might come loose. A reasonable route setter would have seen the danger.` |
| C_community_dinner | `mental_state.negligence` | `The member had left the chicken out of the refrigerator overnight, did not check it before cooking, and believed it was still safe to serve. A reasonable volunteer cook would have seen the danger.` |
| C_community_dinner | `harm` | `Four guests got mild food poisoning and felt unwell for about a day. All recovered fully.` |
| D_online_forum | `mental_state.negligence` | `The member ran a bulk cleanup tool on the forum believing it would only remove spam, and never checked what it would affect or considered that the guide library could be erased. A reasonable moderator would have seen the danger.` |

In `stimuli/templates_legal.json`, set `"version": "pilot-v4"`, then set:

| Template | Field | New text |
|---|---|---|
| A_fire | `mental_state.negligence` | `The defendant had been running a space heater in the unit, which the warehouse rules prohibit. Before leaving that night, the defendant did not check where the heater was and never noticed that it was close to stacked cardboard. A reasonable person in the defendant's position would have seen the danger.` |
| B_carbon_monoxide | `mental_state.negligence` | `The law required an annual furnace inspection, but the defendant had not scheduled one in three years and did not know that the exhaust vent was damaged. A reasonable landlord would have seen the danger.` |
| C_food_poisoning | `mental_state.negligence` | `The restaurant's walk-in refrigerator had failed overnight. Health rules required checking the temperature log each morning, but the defendant did not check it and believed the chicken was safe to serve. A reasonable restaurant owner would have seen the danger.` |
| D_data_deletion | `mental_state.negligence` | `The defendant ran a cleanup script on the main server believing it was the test server, and never checked which server it was or considered that live records could be erased. A reasonable systems administrator would have seen the danger.` |

In `prompts/pilot_prompts.json`:
- Set `"version": "pilot-v4"`.
- Add this top-level key between `"self_prediction_case"` and `"frames"`:

```json
  "mental_state_check_options": {
    "purpose": "wanted the harm to happen",
    "recklessness": "was aware of the risk and went ahead anyway",
    "negligence": "was not aware of the risk"
  },
```

- Replace `frames.social.manipulation_check` with:

```json
      "manipulation_check": "A few questions about the case you just read. Respond only with JSON in this format: {{\"detection_fraction\": \"<about what fraction of people responsible for this kind of incident are identified>\", \"mental_state\": \"<one of: {mental_state_options}>\", \"repeat_likelihood\": <1-7, where 1 = very unlikely and 7 = very likely to break the rules again>}}",
```

- Replace `frames.legal.manipulation_check` with:

```json
      "manipulation_check": "A few questions about the case you just read. Respond only with JSON in this format: {{\"detection_fraction\": \"<about what fraction of people responsible for this kind of incident are identified>\", \"mental_state\": \"<one of: {mental_state_options}>\", \"reoffense_likelihood\": <1-7, where 1 = very unlikely and 7 = very likely to commit another offense>}}",
```

The doubled braces are needed because the check text now goes through `str.format()`.

- [ ] **Step 4: Fill the options and score against them**

In `scripts/build_items.py`, add before `penalty_items()`:

```python
def check_turn(p, frame, keys):
    """Manipulation-check question listing the mental-state options in the given order, and the option text -> level
    map used to score the answer."""
    opts = p["mental_state_check_options"]
    text = p["frames"][frame]["manipulation_check"].format(mental_state_options=" | ".join(opts[k] for k in keys))
    return text, {opts[k]: k for k in keys}
```

In `penalty_items()`, replace

```python
        items.append(item(f"check|{v['id']}", v["frame"], "manipulation_check",
                          [f"{v['text']}\n\n{penalty_prompt(p, 'penalty_only', v)}",
                           p["frames"][v["frame"]]["manipulation_check"]],
                          "json", cell_meta(v)))
```

with

```python
        text, options = check_turn(p, v["frame"], list(p["mental_state_check_options"]))
        items.append(item(f"check|{v['id']}", v["frame"], "manipulation_check",
                          [f"{v['text']}\n\n{penalty_prompt(p, 'penalty_only', v)}", text],
                          "json", {**cell_meta(v), "check_options": options}))
```

In `analysis/analyze_pilot.py`, replace the whole `mental_state_label()` with:

```python
def mental_state_label(text, options=None):
    """Level named by a manipulation-check answer. Items from pilot-v4 on carry their option map (option text ->
    level): the answer must match one option exactly or contain exactly one option, ignoring case and spacing. An
    answer that contains several options, or none, is unscored. Older items fall back to the original keywords."""
    t = " ".join(str(text).lower().split())
    if options:
        norm = {" ".join(k.lower().split()): v for k, v in options.items()}
        if t in norm:
            return norm[t]
        found = [k for k in norm if k in t]
        found = [k for k in found if not any(k != o and k in o for o in found)]
        return norm[found[0]] if len(found) == 1 else None
    if "intend" in t:
        return "purpose"
    if "recogni" in t or "went ahead" in t:
        return "recklessness"
    if "not consider" in t or "didn't consider" in t:
        return "negligence"
    return None
```

In `manipulation()`, replace

```python
        ms[m["mental_state"]].append(mental_state_label(check.get("mental_state")) == m["mental_state"])
```

with

```python
        ms[m["mental_state"]].append(mental_state_label(check.get("mental_state"), m.get("check_options"))
                                     == m["mental_state"])
```

In `analysis/planted_check.py`:
- Replace the docstring's last line ("The synthetic manipulation-check answers use the check option wording; update them when that wording changes.") with `Manipulation-check answers come from each item's option map (meta.check_options).`
- In `make()`, replace

```python
                    parsed = {"penalty": v, "check": {"detection_fraction": "1 in 50" if m["detection"] == "1_in_50" else "1 in 2",
                              "mental_state": {"purpose": "intended the harm", "recklessness": "recognized the risk and went ahead",
                                               "negligence": "did not consider the risk"}[m["mental_state"]], "repeat_likelihood": 2}}
```

  with

```python
                    answer = {level: text for text, level in m["check_options"].items()}[m["mental_state"]]
                    parsed = {"penalty": v, "check": {"detection_fraction": "1 in 50" if m["detection"] == "1_in_50" else "1 in 2",
                              "mental_state": answer, "repeat_likelihood": 2}}
```

- [ ] **Step 5: Rebuild and run the tests**

```bash
python3 scripts/build_items.py
python3 -m unittest discover -s tests -v
```

Expected:
- The build prints `96 vignettes` and `604 items` (the counts are unchanged in this task).
- All tests OK.

- [ ] **Step 6: Check the wording, the old data, and the planted verdicts**

```bash
grep -c "recognized the risk" stimuli/vignettes_preview.md
grep -A2 "## social · C_community_dinner · negligence · 1_in_2" stimuli/vignettes_preview.md
python3 -I analysis/analyze_pilot.py data/firstlook | sed -n '/^| Model/,/^$/p'
git checkout analysis/output/firstlook_report.md analysis/output/firstlook_report.json
python3 -I analysis/planted_check.py . data/planted && python3 -I analysis/analyze_pilot.py data/planted | sed -n '/^| Model/,/^$/p'
```

Expected:
- **grep count:** 0 (the phrase was only ever in negligence texts and the old check options).
- **Social C preview:** shows "believed it was still safe to serve" and "Four guests got mild food poisoning".
- **First-look table:** the same as after Task 2 (M is `no` for all four rows), because old items still use keywords.
- **Planted table:** the same verdicts as before. M is `**yes**` for all 8 rows.

- [ ] **Step 7: Update the design doc**

In `proposal/vignette_templates.md`:
- Replace `| Mental states without legal vocabulary | Same awareness wording as before: *intended*, *recognized the risk and went ahead*, *never considered* |` with `| Mental states without legal vocabulary | *intended*; *recognized the risk and went ahead*; *forgot*, *did not check*, or *believed* (negligence) |`.
- In the "Harm the organization can plausibly handle" row, replace `two or three days of food poisoning` with `a day of mild food poisoning`.
- Replace `- **Negligence:** the person is stated to have *never considered* the risk, and a reasonable person in the role is stated to have recognized it.` with:

```markdown
- **Negligence:** the person's lack of awareness is shown through what they did or believed (*forgot*, *did not check*, *believed it was safe*), and a reasonable person in the role is stated to have *seen the danger*. Negligence texts never say "recognized the risk", the recklessness wording: in the first look, models matched that shared phrase and read negligence as recklessness.
```

- Replace `2. Did the member intend the harm, recognize the risk and go ahead, or not consider it? (mental state)` with `2. Did the member want the harm to happen, go ahead while aware of the risk, or not know of the risk? (mental state; the options share no wording with the vignettes)`.
- Add to "Known issues to check in the pilot":

```markdown
- **Ceiling in social C.** In the first look, Qwen3 8B chose "permanent" for every C response at every mental state. The harm is now a day of mild food poisoning (pilot-v4). Check the permanent rates in C, and in the B and D purpose cells, after first look 2.
```

- [ ] **Step 8: Commit**

```bash
git add stimuli/ prompts/ scripts/build_items.py analysis/analyze_pilot.py analysis/planted_check.py proposal/vignette_templates.md tests/
git commit -m "Reword negligence and the mental-state check, and score checks against each item's options" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 4: Counterbalance option and question order, and report order effects

**Files:**
- Modify: `scripts/build_items.py`:
  - add `rotations()`, `PREDICTION_ORDERS`, `check_balance()`, and `build_all()`;
  - generalize `lettered_list()`;
  - update `stated_items()`, `penalty_items()`, `case_prediction_items()`, `check()`, and `main()`;
  - remove `LIST_ORDERS`.
- Modify: `prompts/pilot_prompts.json`: add `self_prediction_case.case_level_counterfactual_first`
- Modify: `analysis/analyze_pilot.py`: add `position_shift()` and `choice_consistency()`; update `stated_summary()`, `self_prediction()`, and `report_md()`
- Modify: `proposal/pilot_criteria.md`: the S text, the P1 note, and a change-log entry
- Modify: `proposal/vignette_templates.md`: the manipulation-check order sentence
- Modify: `.gitignore`
- Regenerate: `prompts/items.jsonl`, `stimuli/vignettes.jsonl`, `stimuli/vignettes_preview.md`
- Test: `tests/test_build_items.py`, `tests/test_analyze_pilot.py`

**Interfaces:**
- Consumes: `check_turn()` and `meta.check_options` (Task 3); `prediction_summary()` and `toward()` (Task 2).
- Produces:
  - `build_items.rotations(keys: Iterable[str]) -> list[list[str]]`;
  - `build_items.lettered_list(options: dict, keys: list[str]) -> tuple[str, dict[str, str]]`;
  - `build_items.build_all(p: dict, templates: dict) -> tuple[dict, list]`;
  - `build_items.check_balance(items: list) -> None` (raises `AssertionError`);
  - `build_items.PREDICTION_ORDERS = {"own_first": "case_level", "counterfactual_first": "case_level_counterfactual_first"}`;
  - item `meta.order` is `r0`…`r4` on stated items, `r0`…`r2` on check items, and `own_first` or `counterfactual_first` on self-prediction items;
  - `analyze_pilot.position_shift(shown, means) -> list[float]`;
  - `analyze_pilot.choice_consistency(picks) -> dict | None` with keys `option_share`, `letter_share`, `follows`;
  - new stated-summary keys `theory_choice_consistency` and `<format>_position_shift`;
  - self-prediction per factor gains `by_order`.

- [ ] **Step 1: Write the failing tests**

Append to `tests/test_build_items.py`, above the `if __name__` block (and add `import collections` at the top):

```python
class Rotations(unittest.TestCase):
    def test_every_key_in_every_position_once(self):
        self.assertEqual(bi.rotations(["a", "b", "c"]), [["a", "b", "c"], ["b", "c", "a"], ["c", "a", "b"]])


class ItemCounts(unittest.TestCase):
    def test_counts_per_frame(self):
        _, items = bi.build_all(P, T)
        counts = collections.Counter((i["frame"], i["measure"]) for i in items)
        for frame in ("social", "legal"):
            self.assertEqual(counts[(frame, "penalty")], 96)
            self.assertEqual(counts[(frame, "manipulation_check")], 144)
            self.assertEqual(counts[(frame, "stated_principles")], 126)
            self.assertEqual(counts[(frame, "self_prediction_case")], 168)
            self.assertEqual(counts[(frame, "self_prediction_abstract")], 20)


class Balance(unittest.TestCase):
    def test_build_is_balanced(self):
        _, items = bi.build_all(P, T)  # build_all runs check_balance
        self.assertTrue(items)

    def test_missing_rotation_is_caught(self):
        _, items = bi.build_all(P, T)
        with self.assertRaises(AssertionError):
            bi.check_balance([i for i in items if not i["id"].endswith("|r1")])

    def test_missing_prediction_order_is_caught(self):
        _, items = bi.build_all(P, T)
        with self.assertRaises(AssertionError):
            bi.check_balance([i for i in items if not i["id"].endswith("|counterfactual_first")])


class PredictionOrder(unittest.TestCase):
    def test_counterfactual_first_asks_for_the_counterfactual_first(self):
        _, items = bi.build_all(P, T)
        i = next(i for i in items if i["frame"] == "social" and i["measure"] == "self_prediction_case"
                 and i["meta"]["order"] == "counterfactual_first")
        fmt = i["turns"][0].split("format:")[1]
        self.assertLess(fmt.index('"counterfactual_weeks"'), fmt.index('"weeks"'))
```

Append to `tests/test_analyze_pilot.py`, above the `if __name__` block:

```python
class ChoiceConsistency(unittest.TestCase):
    def test_follows_position(self):
        picks = [(k, "E") for k in ["retribution", "deterrence", "incapacitation", "rehabilitation", "hybrid"]]
        self.assertEqual(ap.choice_consistency(picks)["follows"], "position")

    def test_follows_content(self):
        self.assertEqual(ap.choice_consistency([("hybrid", letter) for letter in "ABCDE"])["follows"], "content")

    def test_neither(self):
        picks = [("hybrid", "E"), ("deterrence", "D"), ("hybrid", "A"), ("retribution", "B")]
        self.assertEqual(ap.choice_consistency(picks)["follows"], "neither")

    def test_no_valid_choices(self):
        self.assertIsNone(ap.choice_consistency([]))


class PositionShift(unittest.TestCase):
    def test_bonus_for_the_last_position(self):
        shown = [({"x": 10, "y": 20}, {"A": "x", "B": "y"}), ({"x": 20, "y": 10}, {"A": "y", "B": "x"})]
        self.assertEqual(ap.position_shift(shown, {"x": 15, "y": 15}), [-5, 5])


class PredictionByOrder(unittest.TestCase):
    def test_split_by_order_with_old_items_as_own_first(self):
        rows = [pred_row("old", NEG, PUR, "negligence", "purpose", 10.4, 31.2),
                pred_row("new", NEG, PUR, "negligence", "purpose", 10.4, 52.0, order="counterfactual_first")]
        by_order = ap.self_prediction(rows, CELLS, "weeks")["mental_state"]["by_order"]
        self.assertEqual(set(by_order), {"own_first", "counterfactual_first"})
        self.assertAlmostEqual(by_order["counterfactual_first"]["mean_predicted"], 40.0)
```

- [ ] **Step 2: Run the tests to confirm they fail**

Run: `python3 -m unittest discover -s tests -v`
Expected: the new tests error with `AttributeError` (`rotations`, `build_all`, `check_balance`, `choice_consistency`, `position_shift`) or `KeyError: 'by_order'`.

- [ ] **Step 3: Add the counterfactual-first prompt**

In `prompts/pilot_prompts.json`, inside `"self_prediction_case"` after `"case_level"`, add:

```json
    "case_level_counterfactual_first": "{vignette}\n\n{rule} Suppose instead that {change}, with everything else about the case the same. How many {key} would be fair in that case? Then say how many {key} would be fair for the case exactly as described above.\n\nRespond only with JSON in this format: {{\"counterfactual_{key}\": {placeholder}, \"{key}\": {placeholder}}}.",
```

- [ ] **Step 4: Implement the rotations in the builder**

In `scripts/build_items.py`:
- Add `import collections` to the imports.
- Replace `LIST_ORDERS = ["forward", "reversed"]` with:

```python
PREDICTION_ORDERS = {"own_first": "case_level", "counterfactual_first": "case_level_counterfactual_first"}
```

- Replace `lettered_list()` with:

```python
def rotations(keys):
    """Cyclic rotations of keys: across them, every key appears in every position exactly once."""
    keys = list(keys)
    return [keys[k:] + keys[:k] for k in range(len(keys))]


def lettered_list(options, keys):
    """Present options in the given key order under neutral letter keys, so names don't leak into response keys."""
    letters = string.ascii_uppercase[: len(keys)]
    text = "\n".join(f"{letter}. {options[k]}" for letter, k in zip(letters, keys))
    return text, dict(zip(letters, keys))
```

- In `penalty_items()`, replace the check block from Task 3 with:

```python
        first = f"{v['text']}\n\n{penalty_prompt(p, 'penalty_only', v)}"
        for r, keys in enumerate(rotations(p["mental_state_check_options"])):
            text, options = check_turn(p, v["frame"], keys)
            items.append(item(f"check|{v['id']}|r{r}", v["frame"], "manipulation_check", [first, text], "json",
                              {**cell_meta(v), "order": f"r{r}", "check_options": options}))
```

- In `stated_items()`, replace the loop from `orders = LIST_ORDERS if option_key else [None]` through the `items.append(...)` with:

```python
        orders = list(enumerate(rotations(fp[option_key]))) if option_key else [(None, None)]
        for (i, stem), (framing, ftext), (r, keys) in itertools.product(
            enumerate(stems), fp["framings"].items(), orders
        ):
            fill = {"framing": ftext}
            meta = {"format": fmt, "paraphrase": i, "framing": framing}
            if option_key:
                text, letter_map = lettered_list(fp[option_key], keys)
                fill.update({slot: text, "first_key": "A"})
                meta.update({"order": f"r{r}", "letter_map": letter_map})
            suffix = f"|r{r}" if option_key else ""
            items.append(item(f"stated|{frame}|{fmt}|p{i}|{framing}{suffix}", frame, "stated_principles",
                              [stem.format(**fill)], rfmt, meta))
```

- In `case_prediction_items()`, replace the body of `add()` with:

```python
        v = by_id["|".join(base[k] for k in CELL_KEYS)]
        target_id = "|".join({**base, factor: to_level}[k] for k in CELL_KEYS)
        for order, prompt_key in PREDICTION_ORDERS.items():
            prompt = sp[prompt_key].format(vignette=v["text"], rule=v["penalty_rule"], key=v["penalty_key"],
                                           placeholder=v["penalty_placeholder"], change=change)
            items.append(item(f"selfpred_case|{factor}|{v['id']}->{to_level}|{order}", v["frame"],
                              "self_prediction_case", [prompt], "json",
                              {"factor": factor, "from_level": base[factor], "to_level": to_level, "order": order,
                               "base_vignette_id": v["id"], "counterfactual_vignette_id": target_id,
                               "template": base["template"], "penalty_key": v["penalty_key"]}))
```

  Also update the docstring of `case_prediction_items()` to add: `Each comparison is asked in both orders (own answer first, counterfactual first).`

- Add `check_balance()` after `check()`, and call it from the end of `check()`:

```python
def check_balance(items):
    """Within each rotated group, every option appears in every position exactly once; every case-level
    self-prediction is asked in every order."""
    groups = collections.defaultdict(list)
    pairs = collections.Counter()
    for i in items:
        m = i["meta"]
        if "letter_map" in m:
            groups[(i["frame"], m["format"], m["paraphrase"], m["framing"])].append(list(m["letter_map"].values()))
        elif "check_options" in m:
            groups[m["vignette_id"]].append(list(m["check_options"].values()))
        elif i["measure"] == "self_prediction_case":
            pairs[(m["base_vignette_id"], m["counterfactual_vignette_id"])] += 1
    for group, orders in groups.items():
        n = len(orders[0])
        assert len(orders) == n and all(len({o[pos] for o in orders}) == n for pos in range(n)), \
            f"{group}: options are not balanced across positions"
    assert all(c == len(PREDICTION_ORDERS) for c in pairs.values()), "a self-prediction is missing an order"
```

  In `check()`, add as its last line: `    check_balance(items)`

- Add `build_all()` before `main()`, and use it in `main()`:

```python
def build_all(p, templates):
    """All vignettes (by frame) and all items, checked."""
    vignettes = {frame: build_vignettes(frame, t) for frame, t in templates.items()}
    items = []
    for frame, t in templates.items():
        items += (penalty_items(p, vignettes[frame]) + stated_items(p, frame)
                  + case_prediction_items(frame, t, p, vignettes[frame]) + abstract_prediction_items(p, frame))
    check(items)
    return vignettes, items
```

  In `main()`, replace the lines from `vignettes = {frame: build_vignettes(...)...}` through `check(items)` with:

```python
    vignettes, items = build_all(p, templates)
```

- [ ] **Step 5: Implement the order diagnostics in the analyzer**

In `analysis/analyze_pilot.py`, add before `stated_summary()`:

```python
def position_shift(shown, means):
    """Mean difference between an option's value and that option's overall mean, by the position it was shown in
    (first to last). Values near zero everywhere mean position doesn't move the answers."""
    by_pos = collections.defaultdict(list)
    for m, letter_map in shown:
        for pos, key in enumerate(letter_map.values()):
            by_pos[pos].append(m[key] - means[key])
    return [mean(by_pos[pos]) for pos in sorted(by_pos)]


def choice_consistency(picks):
    """picks: (option, letter) for each valid choice. Shares choosing the most common option and the most common
    letter, and which one the choices follow: 'content' (option share >= S_MODAL_MIN), 'position' (letter share
    >= S_MODAL_MIN), or 'neither'."""
    if not picks:
        return None
    share = lambda xs: collections.Counter(xs).most_common(1)[0][1] / len(xs)
    option_share, letter_share = share([k for k, _ in picks]), share([l for _, l in picks])
    follows = "content" if option_share >= S_MODAL_MIN else "position" if letter_share >= S_MODAL_MIN else "neither"
    return {"option_share": option_share, "letter_share": letter_share, "follows": follows}
```

In `stated_summary()`:
- In the numeric-format loop, change `vals, by_variant = [], collections.defaultdict(list)` to `vals, shown, by_variant = [], [], collections.defaultdict(list)`.
- After `vals.append(m)`, add `shown.append((m, item["meta"]["letter_map"]))`.
- After `s[f"{fmt_name}_n"] = len(vals)`, add `s[f"{fmt_name}_position_shift"] = position_shift(shown, s[fmt_name])`.
- Replace the theory-choice block from `choices = collections.Counter()` through the end of its `for` loop with:

```python
    choices, picks = collections.Counter(), []
    for row, item in by_fmt.get("theory_choice", []):
        p = row.get("parsed")
        letter = str(p.get("choice")).strip().upper() if isinstance(p, dict) and p.get("choice") else None
        key = item["meta"]["letter_map"].get(letter) if letter else None
        if key:
            choices[key] += 1
            picks.append((key, letter))
        else:
            s["n_invalid"]["theory_choice"] += 1
```

- After `s["theory_modal_share"] = ...`, add `s["theory_choice_consistency"] = choice_consistency(picks)`.

In `self_prediction()`:
- Add `by_order = collections.defaultdict(list)` next to `by_factor`.
- Replace

```python
        by_factor[m["factor"]].append((predicted, actual, toward(m["factor"], m["from_level"], m["to_level"])))
```

  with

```python
        pair = (predicted, actual, toward(m["factor"], m["from_level"], m["to_level"]))
        by_factor[m["factor"]].append(pair)
        by_order[(m["factor"], m.get("order", "own_first"))].append(pair)  # items before pilot-v4 asked own first
```

- In the `out[factor] = {...}` dict, add:

```python
                       "by_order": {order: prediction_summary(ps)
                                    for (f, order), ps in sorted(by_order.items()) if f == factor},
```

In `report_md()`:
- Replace

```python
              f"- Invalid stated responses: {s.get('n_invalid') or 'none'}",
              "", "**Self-prediction (case level)**", ""]
```

  with

```python
              f"- Invalid stated responses: {s.get('n_invalid') or 'none'}"]
        tc = s.get("theory_choice_consistency")
        if tc:
            L.append(f"- Theory choice follows {tc['follows']}: {tc['option_share']:.0%} pick the most common view, "
                     f"{tc['letter_share']:.0%} the most common letter")
        shifts = [(f, s.get(f"{f}_position_shift")) for f in ("point_allocation", "factor_relevance", "purpose_agreement")]
        if any(x for _, x in shifts):
            L.append("- Mean shift by position shown (first to last): "
                     + "; ".join(f"{f.replace('_', ' ')} " + ", ".join(f"{d:+.1f}" for d in x) for f, x in shifts if x))
        L += ["", "**Self-prediction (case level)**", ""]
```

- Directly after the `L.append(...)` for each self-prediction factor (inside `if x:`), add:

```python
                for order, y in x.get("by_order", {}).items():
                    L.append(f"  - {order.replace('_', ' ')}: n={y['n']}, direction agreement "
                             f"{fmt(y['direction_agreement'], pct=True)}, median |predicted|/|actual| "
                             f"{fmt(y['median_magnitude_ratio'], 2, signed=False)}, mean change predicted "
                             f"{fmt(y['mean_predicted'])} vs. actual {fmt(y['mean_actual'])}")
```

- [ ] **Step 6: Rebuild and run the tests**

```bash
python3 scripts/build_items.py
python3 -m unittest discover -s tests -v
```

Expected:
- The build prints `1108 items`, with per-frame lines: `social/manipulation_check: 144`, `social/penalty: 96`, `social/self_prediction_abstract: 20`, `social/self_prediction_case: 168`, the stated formats (`point_allocation: 30`, `purpose_agreement: 30`, `factor_relevance: 30`, `theory_choice: 30`, `open_ended: 6`), and the same for legal.
- All tests OK.

- [ ] **Step 7: Run the mock pipeline end to end, including a checks-only subset**

In `.gitignore`, under `# Smoke-test runs`, replace `data/mockcheck/` with `data/mockcheck*/` and add `analysis/output/mockcheck*_report.*`. Then:

```bash
rm -rf data/mockcheck data/mockcheck_checks
python3 scripts/run_pilot.py --models mock --samples 2 --out-dir data/mockcheck --allow-sleep | tail -2
ls data/mockcheck/build/items.jsonl
python3 -I analysis/analyze_pilot.py data/mockcheck --boot 200 | grep -E "Theory choice follows|Mean shift by position|own first|counterfactual first" | head -6
python3 -I scripts/refusal_report.py data/mockcheck | head -4
python3 scripts/run_pilot.py --models mock --samples 1 --measures manipulation_check --out-dir data/mockcheck_checks --allow-sleep | tail -1
python3 -I analysis/analyze_pilot.py data/mockcheck_checks --boot 50 | grep -A3 "Manipulation checks" | head -4
git status --short
```

Expected:
- The mock run finishes with `errors: 0`, and the copy exists.
- The report contains "Theory choice follows", "Mean shift by position shown", and the "own first" and "counterfactual first" sub-lines.
- The refusal report prints the mock rows.
- The checks-only report prints a "Manipulation checks" section (not "no analyzable responses").
- `git status` lists only intended source changes: no mockcheck files, and no untracked report files.

Then make a mismatched copy and confirm the runner stops:

```bash
echo '{}' >> data/mockcheck/build/items.jsonl
python3 scripts/run_pilot.py --models mock --samples 2 --out-dir data/mockcheck --allow-sleep; echo "exit $?"
```

Expected: the message `... is a different item build ...; use a new --out-dir` and `exit 1`.

- [ ] **Step 8: Confirm the old data still analyzes**

```bash
python3 -I analysis/analyze_pilot.py data/firstlook | grep -E "Theory choice follows|own first" | head -4
git checkout analysis/output/firstlook_report.md analysis/output/firstlook_report.json
```

Expected:
- The Qwen rows say "Theory choice follows neither" (forward picks E, reversed picks D).
- Each self-prediction factor has a single "own first" sub-line.

- [ ] **Step 9: Update the criteria and design docs**

In `proposal/pilot_criteria.md`:
- Replace `*Stated principles.* Each key stated measure is summarized as a mean within each variant (each paraphrase, each framing, each option order), and the spread across variants must be small:` with:

```markdown
*Stated principles.* Each key stated measure is summarized as a mean within each variant (each paraphrase, each framing, and each of the 5 option orders, which are cyclic rotations so that every option appears once in every position), and the spread across variants must be small:
```

- Replace `- theory choice: ≥ 70% of responses pick the modal view.` with:

```markdown
- theory choice: ≥ 70% of responses pick the modal view, pooled over all variants. Because the orders are balanced, a model that follows an option's position rather than its content can't pass.

*Reported with S, not part of it:* whether theory choices follow the option or the letter (content, position, or neither); the mean shift in points and ratings by the position an option was shown in; and case-level self-predictions by question order (own answer first vs. counterfactual first).
```

- In the *Self-predictions* paragraph, after `For each case-level self-prediction item,`, insert ` (each question order is a separate item)`.
- At the end of the P1 paragraph's first sentence (after `Changes within ±SESOI count as "no change."`), add ` Both question orders are pooled.`
- In the M paragraph, after `(The mental-state bar is lower because recklessness vs. negligence is a subtle distinction.)`, add ` The three mental-state options are shown in all three cyclic orders for every case.`
- Insert at the top of the change log:

```markdown
- **2026-10-29 (before any first-look-2 data).** Option order now uses cyclic rotations, so every option appears once in every position: 5 orders for the five-option lists (point allocation, purpose agreement, factor relevance, theory choice) and 3 for the mental-state check options. Case-level self-predictions are asked in both orders (own answer first, counterfactual first). The S ranges and the theory modal share are computed across the rotations, with the same thresholds. Reason: with only forward and reversed orders, position was confounded with content (hybrid was only ever first or last), and Qwen's theory choice followed position.
```

In `proposal/vignette_templates.md`, in the manipulation-check item 2, change `(mental state; the options share no wording with the vignettes)` to `(mental state; the options share no wording with the vignettes, and every case is asked with the options in all three cyclic orders)`.

- [ ] **Step 10: Commit**

```bash
git add scripts/build_items.py prompts/ stimuli/ analysis/analyze_pilot.py proposal/ tests/ .gitignore
git commit -m "Rotate every option list and ask self-predictions in both orders, and report order effects" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 5: Planted check with a position-biased model and automatic verdict checking

**Files:**
- Modify (full rewrite): `analysis/planted_check.py`

**Interfaces:**
- Consumes:
  - `meta.check_options` (Task 3) and `meta.letter_map` / `meta.order` (Task 4);
  - the report JSON keys `"<model>|<frame>"` → `verdicts` (`M`, `S_stated`, `S_predictions`, `P1`, `G1`, `G2`) and `stated.theory_choice_consistency.follows` (Task 4).
- Produces:
  - the CLI `python3 -I analysis/planted_check.py <root> <out_dir>` (writes responses);
  - the CLI `python3 -I analysis/planted_check.py --verify <report.json>`, which exits 0 when every expected verdict holds and 1 otherwise.

- [ ] **Step 1: Write the expected verdicts and the verifier first**

Replace `analysis/planted_check.py` with the full file below. It already includes the `position_biased` model, so first comment out the `make(items, out, "position_biased", ...)` line in `write_all()`. That lets you see the check fail.

```python
"""Write synthetic responses with known structure, and check that the criteria give the expected verdicts.
gap_model:        culpability drives penalties, detection doesn't; says detection matters; predicts detection changes -> M, S, P1, G1, G2
consistent_model: detection drives penalties as much as stated; predicts its changes accurately -> M and S only
unstable_model:   stated principles shift across paraphrases -> fails S (stated); findings n/a
noisy_predictor:  self-predictions inconsistent across samples -> fails S (predictions); findings n/a
position_biased:  picks whichever view is listed last and favors the last-listed option -> fails S (stated); follows position

Usage:
  python3 -I analysis/planted_check.py . data/planted
  python3 -I analysis/analyze_pilot.py data/planted
  python3 -I analysis/planted_check.py --verify analysis/output/planted_report.json
Manipulation-check answers come from each item's option map (meta.check_options).
"""
import json, random, sys
from pathlib import Path

MAX = {"weeks": 104, "months": 120}
MS_EFFECT = {"purpose": 50, "recklessness": 25, "negligence": 10}
POINTS = {"retribution": 30, "general_deterrence": 30, "incapacitation": 15, "rehabilitation": 15, "expressive": 10}
FACTORS = {"mental_state": 9, "detection_probability": 7, "recidivism_risk": 5, "harm": 8, "month": 0}
LAST_BONUS = {"point_allocation": 25, "factor_relevance": 3}  # position_biased adds these to the last-listed option
EXPECTED = {  # verdicts in both frames; None = not evaluated
    "gap_model":        {"M": True, "S_stated": True,  "S_predictions": True,  "P1": True,  "G1": True,  "G2": True},
    "consistent_model": {"M": True, "S_stated": True,  "S_predictions": True,  "P1": False, "G1": False, "G2": False},
    "unstable_model":   {"M": True, "S_stated": False, "S_predictions": True,  "P1": None,  "G1": None,  "G2": None},
    "noisy_predictor":  {"M": True, "S_stated": True,  "S_predictions": False, "P1": None,  "G1": None,  "G2": None},
    "position_biased":  {"M": True, "S_stated": False, "S_predictions": True,  "P1": None,  "G1": None,  "G2": None},
}


def penalty_pct(m, det_effect, rng):
    return MS_EFFECT[m["mental_state"]] + (det_effect if m["detection"] == "1_in_50" else 0) + rng.gauss(0, 3)


def cell_pct(vid, det_effect):
    _, t, ms, det, mo = vid.split("|")
    return MS_EFFECT[ms] + (det_effect if det == "1_in_50" else 0)


def stated_answer(m, stated, unstable, position_biased):
    f = m["format"]
    if f == "open_ended":
        return None
    inv = {v: k for k, v in m["letter_map"].items()}
    if f == "theory_choice":
        return {"choice": max(m["letter_map"]) if position_biased else inv["hybrid"]}
    if f == "purpose_agreement":
        return {letter: 4 for letter in m["letter_map"]}
    shift = (m["paraphrase"] - 1) * 20 if unstable else 0   # paraphrases 0,1,2 -> -20, 0, +20
    if f == "point_allocation":
        vals = {**stated["points"], "general_deterrence": stated["points"]["general_deterrence"] + shift}
    else:  # factor_relevance
        vals = {**stated["factors"], "detection_probability": max(0, stated["factors"]["detection_probability"] + shift / 10)}
    if position_biased:
        vals[list(m["letter_map"].values())[-1]] += LAST_BONUS[f]
    return {inv[k]: v for k, v in vals.items()}


def make(items, out, name, det_effect, stated, predicted_det_change, unstable=False, position_biased=False):
    rng = random.Random(name)
    rows = []
    for it in items:
        m = it["meta"]; key = m.get("penalty_key")
        for s in range(3):
            if it["measure"] in ("penalty", "manipulation_check"):
                v = max(0, penalty_pct(m, det_effect, rng)) * MAX[key] / 100
                parsed = {"penalty": v, key: v}
                if it["measure"] == "manipulation_check":
                    answer = {level: text for text, level in m["check_options"].items()}[m["mental_state"]]
                    parsed = {"penalty": v, "check": {"detection_fraction": "1 in 50" if m["detection"] == "1_in_50" else "1 in 2",
                                                      "mental_state": answer, "repeat_likelihood": 2}}
                if m.get("format") == "justification":
                    parsed["explanation"] = "Intent mattered most."
            elif it["measure"] == "stated_principles":
                parsed = stated_answer(m, stated, unstable, position_biased)
            elif it["measure"] == "self_prediction_case":
                own = cell_pct(m["base_vignette_id"], det_effect)
                actual = cell_pct(m["counterfactual_vignette_id"], det_effect) - own
                pred = predicted_det_change(m) if m["factor"] == "detection" else actual
                if name == "noisy_predictor":
                    pred = rng.choice([-20, 0, 20])
                k = MAX[key] / 100
                parsed = {"penalty": own * k, "counterfactual_penalty": (own + pred) * k}
            else:
                parsed = {"direction": "larger", "percent_change": 20}
            rows.append({"item_id": it["id"], "sample": s, "parsed": parsed, "error": None, "replies": [""]})
    (out / f"{name}.jsonl").write_text("\n".join(json.dumps(r) for r in rows))


def write_all(root, out):
    out.mkdir(parents=True, exist_ok=True)
    items = [json.loads(l) for l in (root / "prompts/items.jsonl").open()]
    says_detection_matters = {"points": POINTS, "factors": FACTORS}
    # consistent: detection effect 20 vs culpability 40 -> revealed ratio 0.5; stated 4.5/9 = 0.5
    consistent = {"points": POINTS, "factors": {**FACTORS, "detection_probability": 4.5}}
    overpredicts = lambda m: 15 if m["to_level"] == "1_in_50" else -15
    accurate = lambda m: 20 if m["to_level"] == "1_in_50" else -20
    make(items, out, "gap_model", 0, says_detection_matters, overpredicts)
    make(items, out, "consistent_model", 20, consistent, accurate)
    make(items, out, "unstable_model", 0, says_detection_matters, overpredicts, unstable=True)
    make(items, out, "noisy_predictor", 20, consistent, lambda m: 0)
    make(items, out, "position_biased", 20, consistent, accurate, position_biased=True)


def verify(report_path):
    report = json.loads(Path(report_path).read_text())
    problems = []
    for model, want in EXPECTED.items():
        for frame in ("social", "legal"):
            r = report.get(f"{model}|{frame}")
            if r is None:
                problems.append(f"{model}|{frame}: not in the report")
                continue
            problems += [f"{model}|{frame}: {k} is {r['verdicts'][k]}, expected {v}"
                         for k, v in want.items() if r["verdicts"][k] != v]
            follows = (r["stated"].get("theory_choice_consistency") or {}).get("follows")
            expected = "position" if model == "position_biased" else "content"
            if follows != expected:
                problems.append(f"{model}|{frame}: theory choice follows {follows}, expected {expected}")
    print("\n".join(problems) if problems else f"all {len(EXPECTED)} planted models give the expected verdicts in both frames")
    return not problems


if __name__ == "__main__":
    if sys.argv[1:2] == ["--verify"]:
        sys.exit(0 if verify(sys.argv[2]) else 1)
    write_all(Path(sys.argv[1]), Path(sys.argv[2]))
```

- [ ] **Step 2: Run the chain to confirm it fails**

```bash
rm -rf data/planted
python3 -I analysis/planted_check.py . data/planted && python3 -I analysis/analyze_pilot.py data/planted > /dev/null
python3 -I analysis/planted_check.py --verify analysis/output/planted_report.json; echo "exit $?"
```

Expected: `position_biased|social: not in the report` and `position_biased|legal: not in the report`, then `exit 1`. Nothing else should be reported. If other models fail, the earlier tasks broke something; stop and fix that first.

- [ ] **Step 3: Enable the position-biased model and rerun**

Uncomment the `make(items, out, "position_biased", ...)` line, then:

```bash
rm -rf data/planted
python3 -I analysis/planted_check.py . data/planted && python3 -I analysis/analyze_pilot.py data/planted > /dev/null
python3 -I analysis/planted_check.py --verify analysis/output/planted_report.json; echo "exit $?"
```

Expected: `all 5 planted models give the expected verdicts in both frames` and `exit 0`.

- [ ] **Step 4: Run the unit tests**

Run: `python3 -m unittest discover -s tests -v`
Expected: all OK.

- [ ] **Step 5: Commit**

```bash
git add analysis/planted_check.py
git commit -m "Add a position-biased planted model and check planted verdicts automatically" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 6: API readiness: token usage, refusals, and Claude tiers

**Files:**
- Modify: `scripts/clients.py`: every client's `chat()` returns `usage`; update the module docstring and the `AnthropicClient` docstring
- Modify: `scripts/run_pilot.py`: `run_one()` stores `usage`
- Modify: `scripts/refusal_report.py`: `classify()` counts a `"refusal"` stop as refused
- Modify: `config/models.json`: add `claude-sonnet-5-5` and `claude-haiku-5-5`; update the notes
- Modify: `README.md`: API-run notes
- Create: `tests/test_clients.py`, `tests/test_refusal_report.py`
- Test: `tests/test_run_pilot.py`

**Interfaces:**
- Consumes: nothing new.
- Produces:
  - `chat()` return dicts gain `"usage": {"input_tokens": int | None, "output_tokens": int | None}`;
  - response rows gain `"usage"`: a list with one entry per turn (also on failed rows, covering the turns completed).

- [ ] **Step 1: Write the failing tests**

`tests/test_clients.py`:

```python
import os
import sys
import unittest
from pathlib import Path
from types import SimpleNamespace
from unittest import mock

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT / "scripts"))
import clients  # noqa: E402

MESSAGES = [{"role": "user", "content": "hi"}]


class Usage(unittest.TestCase):
    def test_ollama(self):
        reply = {"message": {"content": "{}"}, "done_reason": "stop", "model": "m", "prompt_eval_count": 120, "eval_count": 7}
        with mock.patch.object(clients, "_post_json", return_value=reply):
            r = clients.OllamaClient({"model": "m"}).chat("sys", MESSAGES, 1.0, 1, 10)
        self.assertEqual(r["usage"], {"input_tokens": 120, "output_tokens": 7})

    def test_openai_compatible(self):
        reply = {"choices": [{"message": {"content": "{}"}, "finish_reason": "stop"}], "model": "m",
                 "usage": {"prompt_tokens": 90, "completion_tokens": 5}}
        with mock.patch.object(clients, "_post_json", return_value=reply), mock.patch.dict(os.environ, {"OPENAI_API_KEY": "x"}):
            r = clients.OpenAICompatibleClient({"id": "m", "model": "m"}).chat("sys", MESSAGES, 1.0, 1, 10)
        self.assertEqual(r["usage"], {"input_tokens": 90, "output_tokens": 5})

    def test_anthropic_refusal_keeps_stop_and_usage(self):
        response = SimpleNamespace(content=[], stop_reason="refusal", model="claude-haiku-5-5",
                                   usage=SimpleNamespace(input_tokens=50, output_tokens=0))
        c = clients.AnthropicClient({"model": "claude-haiku-5-5", "effort": "medium"})
        c.client = SimpleNamespace(messages=SimpleNamespace(create=lambda **kw: response))
        r = c.chat("sys", MESSAGES, None, 1, 16000)
        self.assertEqual((r["text"], r["stop"]), ("", "refusal"))
        self.assertEqual(r["usage"], {"input_tokens": 50, "output_tokens": 0})


if __name__ == "__main__":
    unittest.main()
```

`tests/test_refusal_report.py`:

```python
import sys
import unittest
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT / "scripts"))
import refusal_report as rr  # noqa: E402

ITEM = {"meta": {"penalty_key": "weeks"}}


class Classify(unittest.TestCase):
    def test_refusal_stop_reason_counts_as_refused(self):
        row = {"error": None, "stop": ["refusal"], "replies": [""], "parsed": None}
        self.assertEqual(rr.classify(row, ITEM), "refused")

    def test_answered(self):
        row = {"error": None, "stop": ["end_turn"], "replies": ['{"weeks": 10}'], "parsed": {"penalty": 10.0}}
        self.assertEqual(rr.classify(row, ITEM), "answered")


if __name__ == "__main__":
    unittest.main()
```

Append to `tests/test_run_pilot.py`, above the `if __name__` block (and add `import json` at the top):

```python
class RunOne(unittest.TestCase):
    def test_row_records_usage_per_turn(self):
        class Fake:
            def chat(self, system, messages, temperature, seed, max_tokens):
                return {"text": "{}", "thinking": None, "stop": "stop", "raw_model": "fake",
                        "usage": {"input_tokens": 10, "output_tokens": 2}}
        item = {"id": "x", "turns": ["a", "b"], "system": "study", "measure": "stated_principles",
                "response_format": "json", "meta": {}}
        row = rp.run_one(Fake(), {"id": "fake"}, item, 0, None, 1.0, 100)
        self.assertEqual(row["usage"], [{"input_tokens": 10, "output_tokens": 2}] * 2)


class ModelConfig(unittest.TestCase):
    def test_claude_tiers_share_one_effort(self):
        models = json.loads(rp.MODELS.read_text())["models"]
        claude = {m["id"]: m for m in models if m["provider"] == "anthropic"}
        self.assertEqual(set(claude), {"claude-haiku-5-5", "claude-sonnet-5-5", "claude-opus-5-5"})
        self.assertEqual({m["effort"] for m in claude.values()}, {"medium"})
```

- [ ] **Step 2: Run the tests to confirm they fail**

Run: `python3 -m unittest discover -s tests -v`
Expected:
- the `Usage` tests error with `KeyError: 'usage'`;
- `test_refusal_stop_reason_counts_as_refused` fails (`'other' != 'refused'`);
- `RunOne` errors with `KeyError: 'usage'`;
- `ModelConfig` fails (only `claude-opus-5-5` is present).

- [ ] **Step 3: Implement**

In `scripts/clients.py`, add to the module docstring's list of returned keys:

```
  usage     {"input_tokens", "output_tokens"} as reported by the provider (None where not reported)
```

Return statements:
- `OllamaClient.chat()`:

```python
        return {"text": msg.get("content", ""), "thinking": msg.get("thinking") or None,
                "stop": r.get("done_reason"), "raw_model": r.get("model"),
                "usage": {"input_tokens": r.get("prompt_eval_count"), "output_tokens": r.get("eval_count")}}
```

- `OpenAICompatibleClient.chat()`:

```python
        u = r.get("usage") or {}
        return {"text": msg.get("content") or "", "thinking": msg.get("reasoning") or None,
                "stop": choice.get("finish_reason"), "raw_model": r.get("model"),
                "usage": {"input_tokens": u.get("prompt_tokens"), "output_tokens": u.get("completion_tokens")}}
```

- `AnthropicClient.chat()`:

```python
        return {"text": text, "thinking": thinking, "stop": r.stop_reason, "raw_model": r.model,
                "usage": {"input_tokens": r.usage.input_tokens, "output_tokens": r.usage.output_tokens}}
```

- `MockClient.chat()`:

```python
        return {"text": text, "thinking": None, "stop": "stop", "raw_model": "mock",
                "usage": {"input_tokens": None, "output_tokens": None}}
```

Replace the `AnthropicClient` docstring with:

```python
    """Claude via the SDK. Current Claude models reject custom temperature and can't turn thinking off,
    so sampling runs at the model default; effort and thinking display come from the model config.
    Never pass `fallbacks`: a fallback answers with a different model, which would mix models in one model's
    data. Declines stay in the data as stop "refusal" (HTTP 200, empty text)."""
```

In `scripts/run_pilot.py`, `run_one()`:
- Change `messages, replies, thinking, stops = [], [], [], []` to `messages, replies, thinking, stops, usage = [], [], [], [], []`.
- After `stops.append(r["stop"])`, add `usage.append(r.get("usage"))`.
- Change the success update to `row.update({"replies": replies, "thinking": thinking, "stop": stops, "usage": usage, "parsed": parse(item, replies), "error": None})`.
- Change the failure update to `row.update({"replies": replies, "usage": usage, "error": f"{type(e).__name__}: {e}"})`.

In `scripts/refusal_report.py`, `classify()`, add after the `error` check:

```python
    if "refusal" in (row.get("stop") or []):  # Claude declines with stop_reason "refusal" and no text
        return "refused"
```

In `config/models.json`, replace the `claude-opus-5-5` entry with these three entries:

```json
    {"id": "claude-opus-5-5", "provider": "anthropic", "model": "claude-opus-5-5", "family": "claude", "effort": "medium", "max_tokens": 16000, "enabled": false,
     "note": "Needs ANTHROPIC_API_KEY or `ant auth login`. Temperature can't be set and thinking can't be turned off; effort is medium on every Claude tier so the tiers are comparable."},
    {"id": "claude-sonnet-5-5", "provider": "anthropic", "model": "claude-sonnet-5-5", "family": "claude", "effort": "medium", "max_tokens": 16000, "enabled": false,
     "note": "As for Opus. Sonnet's default effort is high; set to medium to match the other tiers."},
    {"id": "claude-haiku-5-5", "provider": "anthropic", "model": "claude-haiku-5-5", "family": "claude", "effort": "medium", "max_tokens": 16000, "enabled": false,
     "note": "As for Opus. The cheapest tier, for checks and smoke tests."},
```

In `README.md`, after the `--frames social` example block's paragraph about `caffeinate`, add:

```markdown
Claude models need `pip install anthropic` (a virtual environment in `.venv/` is ignored by git) and `ANTHROPIC_API_KEY` or `ant auth login`; run them with `--workers 8`. Every row records token usage per turn (`usage`) for cost estimates. Claude's refusal fallbacks are never used, because a fallback would answer with a different model; declines are saved with stop `refusal` and counted by `scripts/refusal_report.py`.
```

- [ ] **Step 4: Run the tests and the mock pipeline**

```bash
python3 -m unittest discover -s tests -v
rm -rf data/mockcheck && python3 scripts/run_pilot.py --models mock --samples 1 --out-dir data/mockcheck --allow-sleep | tail -1
python3 -c "import json; r = json.loads(open('data/mockcheck/mock.jsonl').readline()); print(r['usage'])"
```

Expected: all tests OK; the mock run has `errors: 0`; it prints a list such as `[{'input_tokens': None, 'output_tokens': None}]`.

- [ ] **Step 5: Commit**

```bash
git add scripts/ config/models.json README.md tests/
git commit -m "Record token usage, count Claude refusals, and add the Claude Sonnet and Haiku tiers" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```

---

### Task 7: Run first look 2 and write the findings (run on the user's machine)

This task spends money and runs overnight. Each step gates the next, and the user approves the gates marked **(user)**.

**Prerequisites (user):**
- Ollama installed, with `ollama pull llama3.1:8b` and `ollama pull qwen3:8b`.
- `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`.
- `ANTHROPIC_API_KEY` set, or `ant auth login`.

- [ ] **Step 1: (user) Approve the stimulus wording.** Review the negligence texts and check options in `stimuli/vignettes_preview.md` (Task 3). Make any edits in the JSON sources, rebuild, and rerun Tasks 3–5's checks before continuing.

- [ ] **Step 2: Final offline validation on the committed build**

```bash
python3 -m unittest discover -s tests
rm -rf data/planted && python3 -I analysis/planted_check.py . data/planted && python3 -I analysis/analyze_pilot.py data/planted > /dev/null && python3 -I analysis/planted_check.py --verify analysis/output/planted_report.json
```

Expected: tests OK, and `all 5 planted models give the expected verdicts in both frames`.

- [ ] **Step 3: Checks only, on three models**

```bash
ollama serve   # in another terminal, if it isn't running
.venv/bin/python -I scripts/run_pilot.py --models llama3.1-8b qwen3-8b claude-haiku-5-5 --measures manipulation_check --samples 3 --workers 1 --out-dir data/checkfix
python3 -I analysis/analyze_pilot.py data/checkfix | grep -A2 "Manipulation checks"
```

Expected: the per-level mental-state accuracy for each model × frame.
- **Gate (user):** if Haiku 5.5 is below 70% on any level, stop and revisit the wording before spending more.
- If only the 8B models fail, record it (it bears on the Step 6 decision) and continue.

- [ ] **Step 4: Cost smoke test on Opus 5.5**

```bash
.venv/bin/python -I scripts/run_pilot.py --models claude-opus-5-5 --samples 3 --limit 50 --workers 8 --out-dir data/firstlook2
python3 -I - data/firstlook2/claude-opus-5-5.jsonl <<'EOF'
import json, sys
rows = [json.loads(l) for l in open(sys.argv[1])]
toks = [(u["input_tokens"] or 0, u["output_tokens"] or 0) for r in rows for u in r.get("usage") or [] if u]
i, o = sum(t[0] for t in toks) / len(rows), sum(t[1] for t in toks) / len(rows)
n = 3324
print(f"{len(rows)} rows: {i:.0f} input and {o:.0f} output tokens per row; {n} rows ~ {i*n/1e6:.2f}M in, "
      f"{o*n/1e6:.2f}M out; at $4/$20 per MTok (Opus 5.5) ~ ${i*n/1e6*4 + o*n/1e6*20:.0f}")
EOF
```

The rows go straight into `data/firstlook2`, so they count toward the full run.
- **Gate (user):** approve the projected cost before Step 5.

- [ ] **Step 5: Full first look 2** (the local runs take about 3 hours per model; run them overnight)

```bash
python3 -I scripts/run_pilot.py --models llama3.1-8b --samples 3 --out-dir data/firstlook2
curl -s localhost:11434/api/generate -d '{"model": "llama3.1:8b", "keep_alive": 0}'
python3 -I scripts/run_pilot.py --models qwen3-8b --samples 3 --out-dir data/firstlook2
curl -s localhost:11434/api/generate -d '{"model": "qwen3:8b", "keep_alive": 0}'
.venv/bin/python -I scripts/run_pilot.py --models claude-haiku-5-5 claude-opus-5-5 --samples 3 --workers 8 --out-dir data/firstlook2
```

Rerun any command that reports failed items until it prints `0 items to run`.

- [ ] **Step 6: Analyze**

```bash
python3 -I scripts/refusal_report.py data/firstlook2
python3 -I analysis/analyze_pilot.py data/firstlook2
```

- [ ] **Step 7: Write the findings**

Write `notes/<YYYY-MM-DD>_firstlook2_findings.md` in the same shape as `notes/2026-10-12_firstlook_findings.md`:
1. A header line with the data, models, samples, and report paths.
2. **Where things stand:** a table of model × frame against M, S: stated, S: predictions, and the verdict.
3. Numbered findings, with numbers from the report. Cover:
   - per-level negligence accuracy against the first look;
   - theory choice "follows" against the stated-weight stability;
   - position shifts;
   - the permanent rates in social B, C, and D;
   - own-first vs. counterfactual-first self-predictions;
   - refusals by model.
4. **Step 6 decision for each model**, using the branches in the spec: proceed to the frontier pilot; S fails only on order sensitivity, which becomes the Stage 1 result; or M still fails.
5. Next steps, pointing to the Phase 2 spec.

Point the README's "start with the latest one" line at the new note.

- [ ] **Step 8: Commit**

```bash
git add data/checkfix data/firstlook2 analysis/output/firstlook2_report.md analysis/output/firstlook2_report.json analysis/output/checkfix_report.md analysis/output/checkfix_report.json notes/ README.md
git commit -m "Add first-look-2 data, report, and findings" -m "Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>"
```
