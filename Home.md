# RC2_analysis — Wiki Home

Welcome to the RC2_analysis wiki!

RC2_analysis is the preprocessing, sorting and analysis pipeline for Neuropixels 2.0 recordings collected with the RC2 (rollercoaster) setup. The pipeline orchestrates SpikeInterface + Kilosort 4 + Bombcell and provides MATLAB helpers for formatting, QC and visualization.

If you use this pipeline in a publication, please cite the associated paper (Velez‑Fort et al., 202x) and include the repository commit SHA used to produce your results.

If you find this project useful, please star the repository. If you have issues or suggestions, open a GitHub issue via the repository Issues tab.

Table of contents (clickable)
- [Installation](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Installation)
- [Configuration](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Configuration)
- [Processing workflow](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Processing-workflow)
- [Debug tips](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Debug-tips)
- [Outputs & structure](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Outputs-%26-structure)
- [Bombcell & curation](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Bombcell-%26-curation)
- [UnitMatch (cross-session matching)](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/UnitMatch)
- [Figures & scripts](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Figures-%26-scripts)
- [Troubleshooting](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Troubleshooting)
- [Changelog / Important changes](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Changelog)
- [Contact & Support](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Contact-%26-Support)
- [Clone this wiki locally](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Clone-this-wiki-locally)

Quick start (2–5 minutes)
1. Clone the repository (choose the branch you work from, e.g. `alexia-pipeline`):
   git clone -b alexia-pipeline https://github.com/SainsburyWellcomeCentre/rc2_analysis
2. Follow the [Installation](https://github.com/SainsburyWellcomeCentre/rc2_analysis/wiki/Installation) page to create the conda environment (Python 3.10), install SpikeInterface, Kilosort 4 and a PyTorch wheel matching your CUDA.
3. In MATLAB (run from the repo root):
   - run `setup_paths` to add helper folders to the MATLAB path,
   - edit `path_config.m` to point to your data directories and the Python executable for the SpikeInterface conda env,
   - create the controller and run a sort: `ctl = RC2Preprocess(); ctl.preprocess_step_1('<probe_id>');`

What belongs here vs README
- Keep the repository README short (project summary, status, links). Put full, step‑by‑step instructions, configuration examples, troubleshooting, and extended explanations in this wiki so they are easier to organize and maintain.

Support
- For help, open an issue on the repo. When reporting installation or run-time problems, include:
  - OS (Windows/Linux), GPU model and driver / CUDA version
  - PyTorch and SpikeInterface versions (or outputs from the verification commands)
  - the `git commit` SHA you are running
  - a short description of the problem and any relevant logs or screenshots

Next actions
- To migrate the README into the wiki, we can split the README into pages matching the table above (Installation, Configuration, Processing workflow, Debug tips). If you want that, say “Yes — split README” and I will prepare the `.md` pages ready to paste into the wiki.