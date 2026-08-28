# rc2_analysis — Installation guide for a new machine

Every step below was verified against the actual code, on 2026-08-14 (only on Alexia-pipeline for now).

---

## 0. Hardware prerequisites

- Windows 10 (tested). 
- An NVIDIA GPU is strongly recommended (Kilosort4 runs ~10x slower on CPU only).
- **Run `nvidia-smi` in Git Bash.** The script needs the NVIDIA *driver* to detect your GPU.
  No table = no driver = the script silently installs CPU-only. Get it from
  [nvidia.com](https://www.nvidia.com/Download/index.aspx).

## 0b. Software prerequisites — must already be on the machine

`install_pipeline.sh` automates almost everything (see Step 2), but it is not a bootstrapper —
these three tools must already be installed and on `PATH` before you run it, or it will fail
partway through:

| Tool | Why the script needs it | Get it |
|---|---|---|
| **Git Bash** | The script is a bash script (`.sh`) — it must be run from Git Bash, not `cmd.exe`, PowerShell, or the Anaconda Prompt | [git-scm.com/downloads](https://git-scm.com/downloads) (includes `git` itself) |
| **Git** | Used for every clone (`rc2_analysis`, `npy-matlab`, `spikes`, `runningmouse`, `UnitMatch`) | Bundled with Git Bash above |
| **conda** (Miniconda or Anaconda) | The script *creates* conda environments and installs into them, but does not install conda itself | [docs.conda.io/en/latest/miniconda.html](https://docs.conda.io/en/latest/miniconda.html) |

Everything else — Python itself, CUDA, SpikeInterface, Kilosort 4, PyTorch, `runningmouse`,
UnitMatchPy, `npy-matlab`/`spikes` — is installed *by* the script; you don't need any of it
beforehand. MATLAB is the one major exception, and stays fully manual (Step 3).

## 1. Clone the repo

```bash
mkdir C:\my_project
cd C:\my_project
git clone -b alexia-pipeline https://github.com/SainsburyWellcomeCentre/rc2_analysis
cd rc2_analysis
```

## 2. Run the install script

`install_pipeline.sh` (repo root, run from **Git Bash as administrator**) automates almost everything:

```bash
./install_pipeline.sh
```

It will:
- Interactively ask where to put things (working directory, raw/processed data, figures,
  experiment list CSV) — press Enter to accept each suggested default.
- Detect your GPU/CUDA and download + silently install a matching CUDA Toolkit (requires
  **Administrator** privileges — see note below).
- Clone the MATLAB helper repos (`npy-matlab`, `spikes`).
- Create the `spikeinterface` conda environment and install SpikeInterface, Kilosort 4, PyTorch
  (matching CUDA build), Phy, `upsetplot`, and apply the BLAS/LAPACK fix (see note below).
- Clone and install `runningmouse` (camera motion-energy processing) in its own conda environment.
- Install `UnitMatchPy` and clone `UnitMatch` (cross-session unit tracking).
- Write `path_config.m` with every path filled in automatically.

Useful flags: `--skip-cuda`, `--skip-clone`, `--skip-runningmouse`, `--skip-unitmatch`,
`--torch-cuda <cu118|cu121|cu124|cpu>`, `--non-interactive`. Run `./install_pipeline.sh --help`
for the full list.

> [!CAUTION]
> When answering the script's prompts, press **Enter** to accept a default rather than retyping it.

Accepting every default gives you this layout (`C:\my_project` = the folder you picked in Step 1):

```
C:\my_project\
├── rc2_analysis\              # this repo (cloned in Step 1)
├── helpers\                   # external repos, cloned by the script
│   ├── npy-matlab\
│   ├── spikes\
│   ├── runningmouse\
│   └── UnitMatch\
└── data\
    ├── experiment_list.csv     # created here unless you pointed to an existing one 
    ├── figures\
    └── processed_data\
        ├── probe\             # Kilosort4 / Bombcell output
        ├── cameras\           # motion energy
        └── formatted_data\
```

Raw data is **not** under `C:\my_project` — it defaults to the shared drive:

| Prompt | Default |
|---|---|
| Raw probe data | `Z:\mvelez\mateoData_probe` |
| Raw camera data | `Z:\mvelez\mateoData_cameras` |
| Raw RC2 NIDAQ data | `Z:\mvelez\mateoData_rc2` |
| Motion Clouds root | `Z:\mvelez\mateoData_mc` |

## 3. Install MATLAB (manual — not automated)

MathWorks requires a license and GUI install, so this step can't be scripted. Install MATLAB
(R2021a+ should work) with these **5 required toolboxes** (verified by grepping
actual usage in `lib/` and `scripts/`, not assumed):

| Toolbox | Why |
|---|---|
| Signal Processing | `bandpower`, filtering (HF power profile) |
| Statistics and Machine Learning | `prctile`, `fitlm`, `ttest`, `anova1` — throughout tuning/plotting |
| Image Processing | `imgaussfilt`, `imresize`, `regionprops` — receptive-field scripts |
| Parallel Computing | `parfor`/`parpool` — GLM analysis, tuning-curve fitting |
| Optimization | `lsqcurvefit`, `optimoptions` — `AsymmetricGaussianFit.m`, `ModelSelectionTuning.m` |

Check installed toolboxes with `ver` in the MATLAB command window.

## 4. Finish configuration

1. `path_config.m` was already written by the script — spot-check it.
2. Run `setup_paths.m` from MATLAB, from the repo root:
   ```matlab
   >> setup_paths
   ```
3. Fill in the experiment list CSV if new file:
 
Each RC2 session has a row in the .csv. The details that need to be inserted are:

animal_id: ID of the animal used for the session.

probe_id: ID of the probe recording linked to the RC2 session (of form

<probe_id> = <animal_id>_<session_suffix1>_<session_suffix2>_...

session_id: ID of the RC2 session (of form <session_id> = <animal_id>_<session_suffix>_001)

protocol: The protocol used for the session (e.g. mismatch_nov20 or sparse_noise)

experiment_group: Each probe recording is part of an 'experiment group' which is used when determining which probe IDs to load during analysis

probe_type: Type of probe used (only '24' available with this pipeline)

git_commit: SHA1 of the git commit used for the RC2 acquisition (only for reference)

discard: Whether we are discarding the experiment

## End-to-end test

```matlab
>> ctl = RC2Preprocess();
>> ctl.preprocess_step_1('<probe_id>');
```

If a step fails, enable debug mode to see the Python traceback (otherwise the window closes
without showing anything):
```matlab
>> ctl.leave_window_open_on_error = true;
```
then resume from the right place with `ctl.run_from_step('<probe_id>', '<start_step>')` rather
than starting over from scratch.

---

*This guide was built by verifying every step against the actual source code (Python imports,
`path_config.m`, `RC2Analysis.m`, `CameraProcessingHelper.m`, `setup_paths.m`) rather than
copying existing documentation. For day-to-day pipeline usage (curation, formatting, analysis)
once installed, see [README.md](README.md).*
