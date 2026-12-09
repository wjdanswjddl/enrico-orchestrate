# v1 open-source de-novo cross-section benchmark

This is the **public scoring contract** for the nuflow model (and for other LLMs that try the
same task). The PET loop in this repo *uses* this scoreboard; it does not redefine it.

A run’s `corpus/summary.txt` after bootstrap (`model_version: v0`) is the v1 score of the
untuned generator. Later model versions are scored the same way on the **same ten corpus ids**.
Measurements the experimentalist adds during a loop are loop artefacts, not part of this
contract, until a later benchmark version says otherwise.

Implemented by `loop.yaml` `seed_measurements`, `measurement/xsec/xsec/corpus.py`
(`MAX_FRAC_UNC`, `metrics.json`), and the no-GENIE checks in `scripts/state.py` /
`.claude/settings.json`. Changing any of those for a published score is a new benchmark
version, not a silent tweak.

Bootstrap clones this fork’s remotes (`github_owner: wjdanswjddl` →
`enrico-model` / `enrico-measurement`, ref `master`). Gray Putnam’s
`gputnam/enrico-model` and `gputnam/enrico-measurement` remain upstream.

## Data (v1)

MINERvA open-data **ME FHC νμ on CH only** (1.057e21 POT, ⟨Eν⟩ ≈ 6 GeV). Four analysis
directories — the `seed_measurements` list in `loop.yaml` — expand to **ten** corpus ids:

| Directory (`loop.yaml`) | Corpus id(s) | Observable |
|---|---|---|
| `ccinc_2d_me_fhc` | `ccinc_2d_me_fhc` | CC inclusive d²σ / dp_T dp_∥ |
| `ccqelike_3d_me_fhc` | `ccqelike_3d_me_fhc` | QE-like d³σ / dΣT_p dp_T dp_∥ |
| `ccqelike_3d_le_me_fhc` | `ccqelike_3d_le_me_fhc` | QE-like 3D, LE/ME paper binning |
| `ccpip_me_fhc` | `ccpip_me_fhc_tpi`, `ccpip_me_fhc_thetapi`, `ccpip_me_fhc_pmu`, `ccpip_me_fhc_pzmu`, `ccpip_me_fhc_ptmu`, `ccpip_me_fhc_thetamu`, `ccpip_me_fhc_q2` | CC1π⁺ (W_exp < 1.4 GeV) |

Out of v1 (explicit non-goals): NOvA, T2K, MicroBooNE / other nuclei, other beams or
targets. Those are later benchmark versions if they are added at all.

## Metric (v1)

Primary: **χ² / ndf with the full covariance**, over bins whose total fractional
uncertainty is **< 100%** (`MAX_FRAC_UNC = 1.0` in `xsec.corpus`). Report it per corpus
id from `metrics.json` → `model.chi2` / `model.ndf`.

Always report these companions (already in `metrics.json` / `corpus/summary.txt`):

- median \|pull\| (`median_abs_pull`)
- integrated normalisation ratio model/data (`norm_ratio` ± `norm_ratio_err`)

**Peelle’s pertinent puzzle (PPP).** Full-covariance χ² on flux-averaged, highly
correlated cross sections can be large even when the shape is reasonable. v1 does
**not** replace χ² with a shape-only or PPP-robust alternative. Use the companions
and the 1D projections to interpret the number; do not read absolute χ² as a p-value.
A different primary metric is a new benchmark version.

## Guardrails (v1)

The model is judged against **data only**.

- The agent-visible corpus contains only data and the model under study. MINERvA
  GENIE / MnvTune (`truth_xsec`) lives in the human-only `plots/_genie/` store
  (`$MVA_PRIVATE`) and is stripped from saved results.
- `scripts/state.py validate` fails if `result.npz` contains names starting `genie` or
  `truth`.
- `.claude/settings.json` denies reading `runs/*/plots/**`,
  `measurements/*/reference/**`, and the seed-result / source-checkout paths that
  still carry GENIE predictions.
- Prompts forbid porting GENIE, NEUT, NuWro, or GiBUU code or tunings, and forbid
  using their predictions (including paper curves) as a target.

**Folding caveat (not a silent metric input).** Iteration-1 data are unfolded to true
space with D’Agostini using MnvTune for efficiency, migration, and backgrounds. That
couples the *extracted data* to MvA-GENIE v2. It is **not** an agent-visible
prediction and is **not** a GENIE χ² on the scoreboard. Forward-folding to reco space
is a later change to this contract, not v1.

## What v1 does not include

No published v0 numerical score is attached here: producing one needs the Fermilab
MINERvA DFs (or seed pickles) and CVMFS, which this contract does not assume. The
scoreboard is the ten ids, the χ² definition, the companions, and the guardrails
above.
