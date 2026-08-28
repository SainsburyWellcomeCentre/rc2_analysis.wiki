# Running the pipeline

Day-to-day pipeline work: sorting, curation, quality control, formatting and analysis.

Before starting, make sure [Installation](Installation) is done and `setup_paths` has been run
once from the repo root in MATLAB. See [Configuration](Configuration) for what each path means
and how to fill in the experiment list.

---

### 0. Add the session to the experiment list

Add one row per session to `experiment_list_csv` (path set in `path_config.m`) — see
[Configuration](Configuration) for the columns.

### 1. Create the controller object

```matlab
>> ctl = RC2Preprocess();
```

### 2. Run stage 1 (sorting + preprocessing)

```matlab
>> ctl.preprocess_step_1(<probe_id>);
```

where `<probe_id>` is e.g. `'CAA-1115688_rec1_rec2'`. This runs seven steps in order:

1. `move_raw_to_local` — copy raw data from storage to the fast (SSD) drive.
2. `patch_meta_NP2013` — patch the SpikeGLX meta file where needed.
3. `si_sorting` — run the **SpikeInterface** pipeline: bandpass filter + phase shift → IBL
   destriping (per shank) → **Kilosort 4** → SortingAnalyzer (waveforms, template & quality
   metrics) → **Bombcell** curation labels → Phy export.
4. `create_check_clusters_csv` — write the cluster table to review.
5. `create_trigger_file` — extract the probe sync/trigger channel.
6. `create_driftmap` — build the driftmap.
7. `process_camera_data` — compute camera motion energy.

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
(good / mua / noise / non-soma) and wrote both files into `<ks4_dir>`:

- `clusters_to_check.csv` — one row per cluster (`cluster_id`, `bombcell_group`,
  `is_non_somatic`, `keep_pipeline`, `keep`)
- `selected_clusters.txt` — the units kept, derived from the automated `keep` decision if `keep_pipeline` is edited
  (Bombcell `good`, somatic)

**Trust that only once you've checked the thresholds fit your data.** Bombcell's defaults were
calibrated on cortical/hippocampal recordings, and a region with atypical waveforms (cerebellum in
particular) can have a whole class of real units labelled as noise. The 18 adjustable thresholds,
what each one means, and where to edit them in
[lib/np2/sorting/spikeGLX_pipeline_np2.py](lib/np2/sorting/spikeGLX_pipeline_np2.py) are on the
[Bombcell curation](Bombcell-curation) page.

Start there, using the plots in `<ks4_dir>\bombcell\` to see how the thresholds landed on *your*
recording:

- `metric_histograms.png` — one panel per metric, with the threshold drawn on it. Shows whether a
  cut falls in an empty gap (fine) or slices through the middle of the distribution (suspicious).
- `noise_units_upset.png`, `mua_units_upset.png`, `non_somatic_units_upset.png` — which metrics
  actually caused the rejections in each category, and which combinations co-occur. If one metric
  is responsible for nearly everything, that's the one to reconsider.
- `waveform_classification.png` — the mean waveforms behind each label, so you can see what
  Bombcell called noise.

Only look at individual clusters once these look right.

After changing a threshold, re-run just the labelling (no re-sorting):

```matlab
>> ctl.run_from_step(<probe_id>, 'bombcell');
```

**Then, if a few individual clusters still disagree**, inspect them and override by hand.

a. Open the results in **Phy**:

```bash
conda activate spikeinterface
cd <ks4_dir>\phy
phy template-gui params.py
```

b. Or plot cluster information in MATLAB:

```matlab
>> cluster_info = ctl.cluster_info(<probe_id>);
>> cluster_info.plot(<cluster_id>);   % <cluster_id> is an integer, not a string
```

Edit the **`keep`** column of `clusters_to_check.csv` (`1` to force a cluster in, `0` to force it
out), then regenerate `selected_clusters.txt` from your edits:

```matlab
>> ctl.create_selected_clusters_txt(<probe_id>);
```

> [!NOTE]
> `keep_pipeline` always holds the original, untouched automated decision — a reference to check
> what you changed (`sum(tbl.keep ~= tbl.keep_pipeline)` in MATLAB), never edit it by hand. Only
> `keep` is read by `create_selected_clusters_txt`.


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
depend on Bombcell's thresholds).

**Run only the sorting step**, without chaining to the later stage-1 steps (trigger, driftmap,
camera data):

```matlab
>> ctl.run_sorting_from_step(<probe_id>);
```

See `help RC2Preprocess.run_sorting_from_step` for its `start_step` options.

---

## Optional: cross-session unit tracking

For chronic recordings, track the same units across several sessions of one animal with
**UnitMatch**. This is optional and independent from sorting — any session not yet sorted is
sorted first:

```matlab
>> ctl.match_sessions({probe_id_1, probe_id_2, ...});   % chronological order, N >= 2
```

Each session's SortingAnalyzer for matching is built on its `bandpass_only.ap/` recording (not
the destriped one used for sorting), since destriping removes the cross-channel spatial footprint
UnitMatch matches on. Results are saved next to the first session by default (`MatchTable.csv`,
`MatchingOverview.png`, ...). Full options and outputs are documented in
[lib/np2/matching/README.txt](lib/np2/matching/README.txt).

> [!TIP]
> Before matching, check each session's `ks4_motion.png` (in its `imec0_ks4/`) to see how much
> probe drift Kilosort4 corrected for within that session — UnitMatch does its own, separate
> drift correction *between* sessions, so this is only relevant if you're deciding whether to
> re-sort with `nblocks=0`. See
> [lib/np2/sorting/README.txt, "KILOSORT4 DRIFT CORRECTION AND CROSS-SESSION MATCHING"](lib/np2/sorting/README.txt).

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
