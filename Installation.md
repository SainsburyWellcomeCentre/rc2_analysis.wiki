# rc2_analysis installation guide for a new machine

Every step below was verified against the actual code, on 2026-08-14 (only on Alexia-pipeline for now).

---

## 0. Hardware prerequisites

- Windows 10 (tested). 
- An NVIDIA GPU is strongly recommended (Kilosort4 runs ~10x slower on CPU only).
- **Run `nvidia-smi` in Git Bash.** The script needs the NVIDIA *driver* to detect your GPU.
  No table = no driver = the script prints a warning and installs CPU-only PyTorch. Get it from
  [nvidia.com](https://www.nvidia.com/Download/index.aspx).

## 0b. Software prerequisites

`install_pipeline.sh` installs almost everything, but not these two — they must already be on
`PATH` or the script fails partway through:

- **[Git Bash](https://git-scm.com/downloads)** (includes Git) — the script is a `.sh`, so run it
  from Git Bash, not `cmd.exe` or PowerShell.
- **[Miniconda or Anaconda](https://docs.conda.io/en/latest/miniconda.html)** — the script creates
  conda environments but can't install conda itself.

Everything else — Python, CUDA, SpikeInterface, Kilosort 4, PyTorch, `runningmouse`, UnitMatchPy,
`npy-matlab`/`spikes` — is installed by the script. MATLAB is the exception: fully manual (Step 3).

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

Run `./install_pipeline.sh --help` for the full list of useful flags.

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

Raw data is **not** under `C:\my_project` — it defaults to the shared drive `Z:\mvelez\`:
`mateoData_probe`, `mateoData_cameras`, `mateoData_rc2`, `mateoData_mc`.

## 3. Install MATLAB manually

MathWorks requires a license and a GUI install, so this step can't be scripted. Install MATLAB
(R2021a+ should work) with these 6 toolboxes:

- Signal Processing
- Statistics and Machine Learning
- Image Processing
- Parallel Computing
- Optimization
- Curve Fitting 

Check what you already have with `ver` in the MATLAB command window.

## 4. Finish configuration

1. `path_config.m` was already written by the script — spot-check it.
2. Run `setup_paths.m` from MATLAB, from the repo root:
   ```matlab
   >> setup_paths
   ```
3. Fill in the experiment list CSV — see [Configuration](Configuration) for the columns.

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

Once installed:
- [Usage](Usage) — day-to-day pipeline work (curation, formatting, analysis).
- [Configuration](Configuration) — what each `path_config.m` path means, and how to fill in the
  experiment list CSV.