# Running the pipeline

Day-to-day pipeline work: sorting, curation, quality control, formatting and analysis.

Assumes [Installation](Installation) is done, and that your sessions are already filled into the
`experiment_list_csv` (path set in `path_config.m`). See [Configuration](Configuration) for what
each path means and how to fill in that CSV.

---

### 0. Set up the MATLAB path


```matlab
>> setup_paths
```

### 1. Create the controller object

```matlab
>> ctl = RC2Preprocess();
```

### 2. Run stage 1 (sorting + preprocessing)

```matlab
>> ctl.preprocess_step_1(<probe_id>);
```

where `<probe_id>` is e.g. `'CAA-1115688_rec1_rec2'`. This runs eight steps in order:

1. `move_raw_to_local` — copy raw data from storage to the fast (SSD) drive.
2. `patch_meta_NP2013` — patch the SpikeGLX meta file where needed.
3. `si_sorting` — run the **SpikeInterface** pipeline: bandpass filter + phase shift → IBL
   destriping (per shank) → **Kilosort 4** → SortingAnalyzer (waveforms, template & quality
   metrics) → **Bombcell** curation labels → Phy export.
4. `create_check_clusters_csv` — write the cluster table to review.
5. `create_trigger_file` — extract the probe sync/trigger channel.
6. `create_driftmap` — build the driftmap.
7. `process_camera_data` — compute camera motion energy.
8. `process_pupil_data` — compute pupil diameter and position from the DeepLabCut eye tracking.

To resume part-way (e.g. after fixing something), use `run_from_step`, which always runs from the
chosen step **to the end**:

```matlab
>> ctl.run_from_step(<probe_id>, 'si_sorting');
```

To run **only** the sorting step, optionally resuming from a later sub-step (see
`help RC2Preprocess.run_sorting_from_step`):

```matlab
>> ctl.run_sorting_from_step(<probe_id>);                                    % full sort
>> ctl.run_sorting_from_step(<probe_id>, 'start_step', 'kilosort4');         % re-sort, skip preprocessing
```

The Kilosort 4 / SpikeInterface output for each probe is written to a directory of the form:

`<processed_probe_fast_dir>\<animal_id>\output\preprocessed_<probe_id>_g0\<probe_id>_g0_imec0\imec0_ks4`

referred to below as `<ks4_dir>`. It contains the standard Phy/Kilosort `.npy` files plus
`cluster_groups.csv` (Bombcell labels), a `csv/` folder with `metrics.csv` and
`waveform_metrics.csv`, a reloadable `sorting_analyzer/`, and `phy/` and `bombcell/` folders.
Next to it, `bandpass_only.ap/` holds the band-pass + phase-shifted (not destriped) recording
used for cross-session matching. See [lib/np2/sorting/README.txt](lib/np2/sorting/README.txt)
for the full output description.


### 3. Check the clusters

Nothing to run here: step 2 already labelled every unit with Bombcell
(good / mua / noise / non-soma), and its `create_check_clusters_csv` step wrote two files from
those labels:

- `<ks4_dir>\csv\clusters_to_check.csv` — one row per cluster (`cluster_id`, `bombcell_group`,
  `is_non_somatic`, `keep_pipeline`, `keep`)
- `<ks4_dir>\selected_clusters.txt` — the units kept, derived from the `keep` column (Bombcell
  `good`, somatic)

**Check the thresholds fit your data before trusting those labels.** Bombcell's defaults were
calibrated on cortical/hippocampal recordings; a region with atypical waveforms (cerebellum in
particular) can have a whole class of real units labelled as noise. Start from the diagnostic
plots in `<ks4_dir>\bombcell\` — `metric_histograms.png`, the three `*_upset.png`, and
`waveform_classification.png`. How to read them, the 18 adjustable thresholds, and where to edit
them are on the [Bombcell curation](Bombcell-curation) page.

After changing a threshold, re-run just the labelling (no re-sorting):

```matlab
>> ctl.run_from_step(<probe_id>, 'bombcell');
```

**Only then, if a few individual clusters still disagree**, inspect and override them by hand.

a. Manual curation in SpikeInterface-GUI (you need to install spikeinterface-GUI in your environment):

```bash
conda activate spikeinterface
python <rc2_analysis>\lib\np2\sorting\sigui_curate.py "<ks4_dir>"
```

Check clusters and include **clusters with low rp_violations**.  To find these, run:

```bash
conda activate spikeinterface
D:
cd <ks4_dir>\bombcell
python -c "import pandas as pd; l=pd.read_csv('unit_labels.csv',index_col=0); m=pd.read_csv('all_metrics.csv',index_col=0); x=m.loc[l.index[l.failed_thresholds=='mua: rp_contamination'], ['num_spikes','firing_rate','rp_violations','rp_contamination','isi_violations_count','isi_violations_ratio','snr']]; print(x.sort_values('rp_violations').head(20).round(3).to_string())"
```

Check clusters and include **clusters with low SNR**.  To find these, run:

```bash
conda activate spikeinterface
D:
cd <ks4_dir>\bombcell
python -c "import pandas as pd; l=pd.read_csv('unit_labels.csv',index_col=0); m=pd.read_csv('all_metrics.csv',index_col=0); x=m.loc[l.index[l.failed_thresholds=='mua: snr'], ['num_spikes','firing_rate','amplitude_median','snr','rp_contamination','isi_violations_ratio','amplitude_cutoff','presence_ratio']]; x['amplitude_median']=x.amplitude_median.abs(); print(x.sort_values('snr',ascending=False).round(3).to_string()); print('ids:', ' '.join(map(str, sorted(x.index))))"
```

Curate. If you have mergers, press Save in analyzer. Then apply:

```bash
python <rc2_analysis>\lib\np2\sorting\apply_curation.py "<ks4_dir>"
```

This backs up everything with merged clusters.  It overwrites to curation_backup_<timestamp>\ and updates the analyzer, Bombcell outputs, .csv and .npy files. 

> [!WARNING]
> Once a session is curated this way, don't re-run its sorting from any `start_step`, `'bombcell'`
> included. Every sorting run copies the uncurated Kilosort 4 output back over the `.npy` files in
> `<ks4_dir>`, which undoes the curation. The docstring of `apply_curation.py` says the same.

b. Alternatively, plot cluster information in MATLAB:

```matlab
>> cluster_info = ctl.cluster_info(<probe_id>);
>> cluster_info.plot(<cluster_id>);   % <cluster_id> is an integer, not a string
```

c. Or open the results in **Phy**. `apply_curation.py` does not update `phy/`, so it is out of
date after a curation:

```bash
conda activate spikeinterface
D:
cd <ks4_dir>\phy
phy template-gui params.py
```

Once happy with curation, add the merged clusters to the check_clusters_csv by runnning:

```matlab
ctl.create_check_clusters_csv(<probe_id>);
```

Check again all clusters in spikeinterface-GUI and edit the **`keep`** column of `<ks4_dir>\csv\clusters_to_check.csv` (`1` to force a cluster in, `0` to force it
out).

Then regenerate `selected_clusters.txt` from your edits:

```matlab
>> ctl.create_selected_clusters_txt(<probe_id>);
```

### 4. Check the trigger

RC2 sessions that were accidentally started (then stopped) appear as extra triggers on the sync
channel but have no protocol. Remove them with:

```matlab
>> ctl.correct_trigger_file(<probe_id>);
```

This opens a small GUI where you drag across the triggers to remove and save the result.

### 5. Check LFP power profile and anatomy

Run per shank (provide the shank ID even for a single shank — it would be `0`):

```matlab
>> hf_power = ctl.hf_power(<probe_id>, <shank_id>);
>> hf_power.run();
>> ctl.save_hf_power(hf_power);
```

Output goes to `<ks4_dir>\tracks\`:

- `offset_<shank_id>.txt` — offset between anatomical and electrophysiological layer 5 (0 if no
  anatomy present).
- `hf_power_<shank_id>.pdf` — HF power depth profile (per-batch, averaged, and multi-unit
  histogram), with the electrophysiological peak marked. Region boundaries are shown if anatomy
  is present.
- `hf_power_<shank_id>.mat` — parameters and per-channel power (reloadable).

*Anatomy* — optional. If anatomy from `brainreg-segment` is available, place it in
`<ks4_dir>\tracks\track_<shank_id>.csv` and re-run the steps above. When tracing the probe track:
always start at the pia, and choose a number of sampling points equal to the insertion depth in
µm (e.g. 1750 points for a 1750 µm insertion).

*Selecting batches* — most recordings need some manual exploration:

```matlab
>> hf_power.plot_raw_batches();                    % see which batches have a clear L5 peak
>> hf_power.batches_to_use = [2, 4, 6, 8:10];      % restrict to these batches
>> hf_power.search_above = 600;                    % restrict L5 peak search range (µm above tip)
>> hf_power.search_below = 1000;
>> hf_power.interactive_plot();                    % interactively shift anatomy vs. power
```

### 6. Format the data

```matlab
>> ctl.format(<probe_id>);
```

Creates `<formatted_data_dir>\<probe_id>.mat` — a single structure with the whole recording,
including trial splitting, synchronisation to the probe, and allocation of clusters to brain
regions (from the anatomy `track_<shank_id>.csv` and any offset from step 5).

Summary CSVs are also written:

- `<formatted_data_dir>\csvs\trial_matched_offsets\<probe_id>.csv` — per replay-trial alignment
  offset (samples).
- `<formatted_data_dir>\csvs\stationary_vs_motion_fr\<probe_id>.csv` — per-cluster firing rate in
  motion vs. stationary periods.

### 7. Load the formatted data

```matlab
>> experiment = ctl.load_formatted_data(<probe_id>);
```

Returns a `FormattedData` object with access to the full recording.

> Work in progress: if you use "protocol always vis", add the `<session_id>` in
> `lib/data_cleansing.m`.

---

## Tips for debugging

The commands above are meant to be enough for a normal run — the pipeline is designed to run
start to finish in one call. The following are for when something goes wrong partway through and
you need to re-run only part of it, or see what actually failed.

**See the Python traceback on failure.** By default the sorting script's console window closes as
soon as it finishes, whether it succeeded or failed, so a Python error is easy to miss. Set:

```matlab
>> ctl.leave_window_open_on_error = true;
```

before calling `preprocess_step_1`/`run_from_step`/`run_sorting_from_step` and the window stays
open on completion (success or failure) so you can read the traceback. Close it manually when
done.

**Resume from a specific step**, instead of re-running everything from scratch:

```matlab
>> ctl.run_from_step(<probe_id>, <start_step>);
```

`help RC2Preprocess` lists the valid `start_step` names, in execution order, and how to resume
partway through sorting specifically -- e.g. re-run SortingAnalyzer + Bombcell without redoing
Kilosort4 via `run_from_step(probe_id, 'postprocess')`, or, if you only changed a Bombcell
threshold, skip SortingAnalyzer too via `run_from_step(probe_id, 'bombcell')` (its metrics do not
depend on Bombcell's thresholds). Not on a session already curated with `apply_curation.py`: see
the warning in step 3.

**Run only the sorting step**, without chaining to the later stage-1 steps (cluster table, trigger,
driftmap, camera and pupil data):

```matlab
>> ctl.run_sorting_from_step(<probe_id>);
```

See `help RC2Preprocess.run_sorting_from_step` for its `start_step` options.

---

## Optional: cross-session unit tracking

For chronic recordings, track the same units across several sessions of one animal with
UnitMatch — optional, and independent from sorting:

```matlab
>> ctl.match_sessions({probe_id_1, probe_id_2, ...});   % chronological order, N >= 2
```

Any session not yet sorted is sorted first — **and matched immediately, with no chance to curate
it**. Curate each session (step 3) before calling this if you want your `keep` edits to count.

See [Cross-session matching](Cross-session-matching) for the standalone mode, options, outputs,
and the review GUI.

---

## Figures

Common plotting scripts under `rc2_analysis\scripts\plot\`:

1. Trial structure — `trial_structure.m`
2. Overlay aligned trials — `overlay_aligned_trials.m`
3. Rasters around motion onset / mismatch — `rasters.m`
4. Heatmaps + population average trace — `heatmaps.m`
5. Unity plots (`unity_plots`) — mismatch baseline vs. response; stationary vs. motion; motion vs.
   motion; for population and single clusters.
6. MI vs. depth plots (`unity_plots`) — same comparisons as above.
7. Tuning curves.
