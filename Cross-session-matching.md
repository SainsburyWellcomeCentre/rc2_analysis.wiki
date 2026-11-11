# Unit tracking (UnitMatch)

Track the same units across several recordings of one animal, for chronic experiments. Optional
and independent from sorting.

This pipeline uses UnitMatchPy's official
SpikeInterface integration. See the [UnitMatch repo](https://github.com/EnnyvanBeest/UnitMatch)
for the method itself; this page covers how it is wired in here.

---

## Running it

**From MATLAB** (recommended — sorts any missing session automatically):

```matlab
>> ctl = RC2Preprocess();
>> ctl.match_sessions({probe_id_1, probe_id_2, ...});   % chronological order, N >= 2
```

**Standalone** (all sessions must already be sorted):

```bash
conda activate spikeinterface
cd <repo>\lib\np2\matching
python match_sessions.py <imec0_ks4_dir_1> <imec0_ks4_dir_2> [...]
```

Options:

| Flag | Default | What it does |
|---|---|---|
| `--save-dir DIR` | `unit_match\` two levels above session 1's `<ks4_dir>`, i.e. `preprocessed_<probe_id>_g0\unit_match` | Output folder |
| `--threshold 0.75` | `0.75` | Match-probability threshold |
| `--unitmatch-repo DIR` | `C:\Users\Lab\SWC\UnitMatch` (hard-coded in `match_sessions.py`) | Clone of `EnnyvanBeest/UnitMatch` |

> [!WARNING]
> Standalone, pass `--unitmatch-repo` unless your clone is at that exact path. The
> `unitmatch_repo_dir` in `path_config.m` is only used when you run from MATLAB.

> [!IMPORTANT]
> With more than 2 sessions, pass them **all in one call** — UnitMatchPy's `assign_unique_id`
> does the transitive closure across the whole group. A 10-day chronic experiment is one call with
> 10 paths, not 9 pairwise runs. Match order follows the order given, so always list them
> chronologically.

## What it does

1. Checks every session has a completed sort (`sorting_analyzer/`, `cluster_groups.csv`,
   `selected_clusters.txt`, `bandpass_only.ap/`).
2. Builds a sparse SortingAnalyzer per session on its `bandpass_only` recording, and a UnitMatch
   input folder from it.
3. Overwrites each session's `bombcell_labels.tsv` so "good" means *in that session's
   `selected_clusters.txt`* — your actual curation result, including any manual `keep` edit — not
   Bombcell's defaults recomputed on the spot.
4. Runs UnitMatchPy: waveform properties → metric scores → Naive Bayes → matches → unique IDs
   across sessions.
5. Saves the results.

## Outputs

In the save dir:

- `MatchTable.csv` — unit pairs with match probability
- `MatchingOverview.png` — total-score / probability / final-match matrices
- `ClusInfo.pickle`, `UMparam.pickle`, `MatchProb.npy`, `Matches.npy`, `UM Scores.npz`,
  `WaveformInfo.npz` — intermediate data (also what the review GUI reloads)

## Reviewing the matches (GUI)

`match_sessions.py` runs headless, so it cannot open a GUI itself. Review a finished run
separately, from a machine with a display:

```bash
conda activate spikeinterface
cd <repo>\lib\np2\matching
python browse_matches.py <unit_match_save_dir> --unitmatch-repo <UnitMatch clone>
```

This opens UnitMatchPy's own GUI on the saved results — per-pair waveform overlay, multi-channel
footprint, score histograms, spatial trajectory and ACG for whichever candidate pair you select.
It reloads what the run already saved rather than re-running the classifier, so it starts in
seconds.

Controls: `q`/`m` confirm a match, `e`/`n` confirm a non-match, arrow keys navigate pairs.

> [!NOTE]
> Closing the window **prints** the curated match/non-match lists but does not save them —
> `MatchTable.csv` is unchanged. To persist manual curation, see UnitMatchPy's
> `util.curate_matches` + `save_to_output(matches_curated=...)`.

## Notes on the setup

**Why `bandpass_only`, not the destriped recording.** Destriping deliberately removes the
cross-channel spatial structure UnitMatch matches on, so matching uses the band-pass + phase-shift
recording kept alongside the sort. The analyzer is built sparse (`radius_um=150`) to match
UnitMatchPy's own internal channel radius — a denser footprint adds computation, not accuracy.

**DeepUnitMatch is not used.** UnitMatchPy's SpikeInterface integration
(`make_UnitMatch_folder_from_sorting_analyzers`) only exists for classic UnitMatchPy;
DeepUnitMatch still expects hand-built `RawWaveforms/` files. Revisit if that changes upstream.

**The UnitMatch clone** is needed for its source, imported directly rather than via the pip
package — so a `git pull` there picks up upstream fixes without reinstalling. From MATLAB its
location is `unitmatch_repo_dir` in `path_config.m`; standalone, pass it with `--unitmatch-repo`.

> [!TIP]
> Before matching, check each session's `ks4_motion.png` (in its `imec0_ks4/`) to see how much
> probe drift Kilosort4 corrected *within* that session. UnitMatch does its own, separate drift
> correction *between* sessions, so this only matters if you're deciding whether to re-sort with
> `nblocks=0`.
