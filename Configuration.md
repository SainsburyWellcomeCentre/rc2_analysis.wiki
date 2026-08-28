# Configuration

Reference page — what each setting means, not a setup checklist.

- **`path_config.m`** is written entirely by the install script. Nothing to fill in by hand: use
  this page when you need to check a path, move data to another drive, or understand what the
  pipeline is reading.
- **The experiment list CSV** is the one thing you do maintain yourself — the script only creates
  it with the right header. You add a row every time you record a new session.
---

## path_config.m

### Code & repos

| Entry | What it points to |
|---|---|
| `git_work_tree_dir` | The folder holding rc2_analysis's `.git`. Used to stamp the commit SHA1 onto saved data and figures. |
| `npy_matlab_dir` | Local clone of [npy-matlab](https://github.com/kwikteam/npy-matlab) |
| `spikes_dir` | Local clone of [spikes](https://github.com/cortex-lab/spikes) |
| `unitmatch_repo_dir` | Local clone of [UnitMatch](https://github.com/EnnyvanBeest/UnitMatch), used by `RC2Preprocess.match_sessions` for cross-session unit tracking |

### Raw data (read-only, usually on ceph `Z:`)

| Entry | Layout underneath it |
|---|---|
| `raw_probe_dir` | `<animal_id>\<probe_id>_g0\<probe_id>_g0_imec0\<probe_id>_g0_t0.imec0.ap.bin` (NP 2.0, current SpikeGLX)<br>`<animal_id>\<probe_id>_g0_t0.imec.ap.bin` (NP Phase 3A, older SpikeGLX) |
| `raw_camera_dir` | `<animal_id>_<session_suffix>\camera0.avi` |
| `raw_rc2_dir` | `<animal_id>\<animal_id>\<animal_id>_<session_suffix>_001.bin` (NIDAQ) |
| `motion_clouds_root` | Motion Clouds stimulus files — only used if you run that protocol |

### Outputs

| Entry | What goes there |
|---|---|
| `processed_probe_fast_dir` | Initial preprocessing of the probe data. Put this on an **SSD** — it works on the large `.ap.bin` files. |
| `processed_probe_slow_dir` | Long-term storage for preprocessed probe data, accessed rarely once formatted. Can be a slower drive. |
| `processed_camera_fast_dir` / `processed_camera_slow_dir` | Same fast/slow split, for camera data. |
| `formatted_data_dir` | Final `.mat` files, one per recording: `<formatted_data_dir>\<probe_id>.mat` |
| `figure_dir` | Where figures are saved. |
| `experiment_list_csv` | Full path to the CSV described below. |

> [!TIP]
> `fast` and `slow` may point at the same folder if you don't need the split — the pipeline
> doesn't require them to differ.

### Sorting pipeline (SpikeInterface / Kilosort 4)

| Entry | What it points to |
|---|---|
| `si_np2_scripts_dir` | Where the modified copy of the sorting template is written before running |
| `si_np2_template` | The template sorting script (`spikeGLX_pipeline_np2.py`), copied and edited per run |
| `si_np2_python_exe` | `python.exe` of the `spikeinterface` conda env (SpikeInterface + KS4 + Bombcell) |
| `runningmouse_python_exe` | `python.exe` of the runningmouse env |
| `runningmouse_main_script` | runningmouse entry point (`difference_video/main.py`) |

> [!NOTE]
> Older docs list six `ecephys_*` entries (`ecephys_scripts_dir`, `ecephys_template`,
> `ecephys_python_exe` and their `_np2_` variants). Those are gone — `ecephys_spike_sorting` was
> replaced by the SpikeInterface pipeline, and the three `si_np2_*` entries above are their
> equivalent.

---

## Experiment list CSV

One row per RC2 session. Path is set by `experiment_list_csv` above.

| Column | Content |
|---|---|
| `animal_id` | Animal used for the session |
| `date` | Session date |
| `probe_id` | Probe recording linked to the session — `<animal_id>_<suffix1>_<suffix2>_...` |
| `session_id` | `<animal_id>_<session_suffix>_001` |
| `protocol` | e.g. `mismatch_nov20`, `sparse_noise` |
| `experiment_group` | Groups recordings together; decides which probe IDs get loaded during analysis |
| `np_probe_type` | `24` for NP 2.0. `3A` still works for reading older recordings, but this pipeline only sorts NP 2.0. |
| `git_commit` | SHA1 of the RC2 acquisition commit (reference only) |
| `discard` | Whether to discard the experiment |

> [!IMPORTANT]
> The column is `np_probe_type`, **not** `probe_type` (its older name). The install script writes
> the correct header when it creates the file — but if you pointed it at an existing CSV, it was
> left untouched, so check the header yourself. A renamed column fails at the very first pipeline
> step (`move_raw_to_local`).
