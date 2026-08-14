# rc2_analysis — Installation guide for a new machine

Every step below was verified against the actual code (not just the old README), on 2026-08-14.

---

## 0. Hardware prerequisites

- Windows 10 (tested). An NVIDIA GPU is strongly recommended (Kilosort4 runs ~10x slower on CPU only).
- Identify your GPU (right-click desktop → Display settings → Advanced display) and check which
  CUDA version(s) it supports on the [NVIDIA table](https://developer.nvidia.com/cuda-gpus) — the
  install script uses this to auto-select a matching CUDA/PyTorch build.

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

> [!TIP]
> After installing Miniconda, make sure a fresh Git Bash window can actually run `conda --version`
> before starting Step 2 — the Miniconda installer's "Add to PATH" option is often left unchecked,
> which is exactly the `conda: command not found` case covered in Step 2's tip box below.

## 1. Clone the repo

```bash
mkdir C:\SWC
cd C:\SWC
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

> [!IMPORTANT]
> **CUDA needs Administrator.** If you're not running Git Bash as Administrator, the CUDA
> install step will fail with a permission error — the rest of the script still completes.
> Rerun with `--skip-cuda`, then either install CUDA manually from
> [developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads), or reopen
> Git Bash **as Administrator** and rerun `./install_pipeline.sh --skip-clone` (the other steps
> are idempotent and safe to rerun).

> [!TIP]
> **`conda: command not found`?** If conda is installed but Git Bash can't find it even after
> adding it to `~/.bashrc`, that only affects *new* shells — open a fresh Git Bash window (or run
> `source ~/.bashrc`) before rerunning the script. The script itself also searches common install
> locations (`~/miniconda3`, `~/anaconda3`, etc.) as a fallback.

> [!CAUTION]
> When answering the script's prompts, press **Enter** to accept a default rather than retyping
> it — retyping is easy to fumble (stray `[`/`]` characters left over from the displayed default
> will end up literally in the path and create a wrongly-named folder).

## 3. Install MATLAB (manual — not automated)

MathWorks requires a license and GUI install, so this step can't be scripted. Install MATLAB
(R2025b tested; R2021a+ should work) with these **5 required toolboxes** (verified by grepping
actual usage in `lib/` and `scripts/`, not assumed):

| Toolbox | Why |
|---|---|
| Signal Processing | `bandpower`, filtering (HF power profile) |
| Statistics and Machine Learning | `prctile`, `fitlm`, `ttest`, `anova1` — throughout tuning/plotting |
| Image Processing | `imgaussfilt`, `imresize`, `regionprops` — receptive-field scripts |
| Parallel Computing | `parfor`/`parpool` — GLM analysis, tuning-curve fitting |
| Optimization | `lsqcurvefit`, `optimoptions` — `AsymmetricGaussianFit.m`, `ModelSelectionTuning.m` |

Curve Fitting Toolbox is **no longer required** (no `fit()`/`fittype()` calls anywhere in the
code — curve fitting uses `lsqcurvefit`, Optimization Toolbox, instead).

Check installed toolboxes with `ver` in the MATLAB command window.

> No more Visual Studio, MATLAB Kilosort repo, `mexGPUall`, or MATLAB Engine for Python — MATLAB
> no longer compiles anything; the GPU is used on the Python side (Kilosort4/PyTorch).

## 4. Finish configuration

1. `path_config.m` was already written by the script — spot-check it, especially any path you
   typed with a stray `[`/`]` character during the prompts.
2. Run `setup_paths.m` from MATLAB, from the repo root:
   ```matlab
   >> setup_paths
   ```
3. Fill in the experiment list CSV (the script already created it with the correct header):
   ```
   animal_id, date, probe_id, session_id, protocol, experiment_group, np_probe_type, git_commit, discard
   ```
   The probe-type column is named `np_probe_type`, not `probe_type` — a differently-named column
   breaks `get_probe_type_from_experimentlist`, used from the very first pipeline step
   (`move_raw_to_local`).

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
