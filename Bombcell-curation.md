# Automatic curation — thresholds and tuning

Bombcell labels every unit automatically during sorting (good / mua / noise / non-soma), and
`selected_clusters.txt` is generated from those labels — see [Running the pipeline](Usage) step 3
for the normal flow.

**The defaults are a starting point, not a setting you inherit.** They were calibrated on generic
cortical and hippocampal recordings. Neurons in other regions have waveform shapes those
thresholds never accounted for, and a mismatch doesn't announce itself: you get a plausible
number of `good` units and no warning that a whole class of real cells was silently binned as
noise. Look at the diagnostic plots for every new region or preparation before trusting the
labels.

**The clearest example — cerebellum.** Purkinje complex spikes carry several positive peaks, so
they fail the default `num_positive_peaks` threshold and are labelled noise. Relax it, or review
those units by hand ([Bombcell wiki](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#number-of-waveform-peaks)).

Nothing there is specific to the cerebellum — any region whose waveforms differ from the
calibration set fails the same silent way.

---

## Which Bombcell is this?

Not the standalone [Bombcell package](https://github.com/Julie-Fabre/bombcell), but
**SpikeInterface's reimplementation** of its labelling logic
(`spikeinterface.curation.bombcell_label_units`, documented in SI's
[Automatic labeling units](https://spikeinterface.readthedocs.io/en/stable/how_to/auto_label_units.html#bombcell)
guide). Same idea, same published method — but SI rewrote it against its own metrics, so:

- **Parameter names differ.** `param.maxNPeaks` in Bombcell's docs is
  `thresholds['noise']['num_positive_peaks']['less']` here.
- **The threshold structure differs.** Bombcell has one value per parameter; SI uses inclusive
  interval bounds (`{'greater': ..., 'less': ...}`), either side optional, `None` to disable it.
- **Three metrics are computed differently** — see [Three metrics worth knowing in
  detail](#three-metrics-worth-knowing-in-detail).

**Where to look things up.** Three sources, three questions:

- [Bombcell wiki](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics)
  — *why* a metric matters physiologically. It explains each one better than we could restate here.
- [SpikeInterface metrics reference](https://spikeinterface.readthedocs.io/en/stable/modules/metrics.html)
  — *how* the metric that actually runs is computed, one page per metric, with formulas and
  source references.
- **This page** — what it's called here, what value the pipeline applies, and where the two
  implementations diverge. The table below maps between all three.

None of them can tell you the right threshold for your data — that comes from your own
distributions, see [Reading the diagnostic plots](#reading-the-diagnostic-plots).

---

## Reading the diagnostic plots

Written to `<ks4_dir>\bombcell\` on every sorting run. Read them in this order.

### 1. `metric_histograms.png`

One panel per metric: the distribution across your units, with the threshold drawn on it. A
coloured bar under each panel marks the accept/reject regions — **green** = passes, no effect on
the label; **red / orange / blue** = fails, pushing the unit towards noise / mua / non-soma
respectively; **grey** = metric computed but not used in labelling.

**What to look for.** A threshold falling in an empty gap between two modes is doing its job. One
slicing through the middle of a dense, single-peaked distribution is arbitrary — small changes
would move many units. If nearly all units sit on one side, that metric isn't discriminating
anything on your data.

Use the **Plot label** column of the table below to find the panel matching a threshold.

### 2. The upset plots

`noise_units_upset.png`, `mua_units_upset.png`, `non_somatic_units_upset.png` — one per category.

For noise and mua, a unit fails the category if it fails *any one* of its metrics; non-somatic
uses a compound rule (see [All adjustable thresholds](#all-adjustable-thresholds)). These plots show **which
metrics actually did the rejecting**: each column is a combination of failed metrics, and the bar
above it is how many units failed exactly that combination.

**What to look for.** If one metric causes nearly every rejection in a category, reconsider it
first — especially if its threshold cuts through a dense region in the histograms. Large
intersection bars mean several metrics flag the same units, so relaxing only one will change
little.

### 3. `waveform_classification.png`

Mean waveforms grouped by the label they received.

**What to look for.** Noise units should look irregular and non-stereotypical; good units clean
and consistent; non-somatic units often positive-going or with unusual peak patterns. Real units
sitting in the noise panel is the clearest sign a threshold needs moving — and the fastest way to
spot the cerebellar case above.

---

## Where to edit the thresholds

In the `bombcell_thresholds` dictionary, in the **"User input"** section near the top of
[lib/np2/sorting/spikeGLX_pipeline_np2.py](lib/np2/sorting/spikeGLX_pipeline_np2.py).

Then re-run just the labelling — no re-sorting, no SortingAnalyzer rebuild:

```matlab
>> ctl.run_from_step(<probe_id>, 'bombcell');
```

> [!WARNING]
> Not on a session already curated with `apply_curation.py`. Every sorting run, from any
> `start_step` including `'bombcell'`, copies the uncurated Kilosort 4 output back over the
> `.npy` files in `<ks4_dir>`, which undoes the curation. See [Running the pipeline](Usage) step 3.

---

## All adjustable thresholds

`greater`/`less` are inclusive PASS bounds — a unit passes a metric if
`greater <= value <= less`, either bound optional. Set a bound to `None` to disable that side.

For noise and mua, a unit fails the category if it fails *any one* of its metrics. Non-somatic
combines its metrics differently (SpikeInterface's `bombcell_label_units`): a unit is non-somatic
if `peak_before_width` and `trough_width` are **both** narrow **and** `peak_before_to_trough_ratio`
or `peak_before_to_peak_after_ratio` is large, **or** if `main_peak_to_trough_ratio` alone is
large.

**Default** is what this pipeline applies. **Plot label** is how the metric appears in
`metric_histograms.png`. **Bombcell name** is the equivalent in
[their wiki](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics),
for the physiological explanation.

> [!TIP]
> **Where Bombcell's own docs say to tune.** They single out two metrics: `amplitude_median`
> ("strongly recommend adjusting... rather than relying on default values") and `snr` — both are
> proxies for isolation quality whose right cut-off shifts with region, depth and probe. They also
> flag `num_positive_peaks` / `num_negative_peaks` for regions with atypical waveforms
> (cerebellum). The rest are left at their defaults unless your plots say otherwise.

| Category | Metric (here) | Plot label | Default | Bombcell name | Meaning |
|---|---|---|---|---|---|
| noise | `num_positive_peaks` | `# peaks` | `less: 2` | `nPeaks` / `maxNPeaks` | passes with 0-1 positive peaks; 2+ → noise |
| noise | `num_negative_peaks` | `# troughs` | `less: 1` | `nTroughs` / `maxNTroughs` | passes with 0-1 troughs; 2+ → noise |
| noise | `peak_to_trough_duration` | `waveform duration` | `greater: 0.0001, less: 0.00115` (s) | `waveformDuration_peakTrough` | spike duration must be in this window |
| noise | `waveform_baseline_flatness` | `baseline flatness` | `less: 0.5` | `waveformBaselineFlatness` | baseline around the spike must be reasonably flat |
| noise | `peak_after_to_trough_ratio` | `peak₂/trough` | `less: 0.8` | `maxScndPeakToTroughRatio` | rebound peak must not be too large vs. the trough |
| noise | `exp_decay` | `spatial decay` | `greater: 0.01, less: 0.1` | `spDecay` / `spatialDecaySlope` | waveform decay across channels must be in this window |
| mua | `amplitude_median` | `amplitude` | `greater: 30` (µV) | `rawAmplitude` / `minAmplitude` — Bombcell defaults to **40**, different estimator ([see below](#three-metrics-worth-knowing-in-detail)) | minimum median spike amplitude |
| mua | `snr` | `SNR` | **`greater: 4.5`** *(SI default: 5)* | `signalToNoiseRatio` / `minSNR` | minimum signal-to-noise ratio |
| mua | `amplitude_cutoff` | `spikes missing` | `less: 0.2` | `percentageSpikesMissing_symmetric` ([see below](#three-metrics-worth-knowing-in-detail)) | estimated fraction of missed sub-threshold spikes |
| mua | `num_spikes` | `# spikes` | `greater: 300` | `nSpikes` / `minNumSpikes` | minimum spike count over the recording |
| mua | `rp_contamination` | `frac. RPVs` | **`less: 0.15`** *(SI default: 0.1)* | `fractionRPVs_estimatedTauR` ([see below](#three-metrics-worth-knowing-in-detail)) | refractory-period violation rate |
| mua | `presence_ratio` | `presence ratio` | `greater: 0.7` | `presenceRatio` | unit must be present through most of the recording |
| mua | `drift_ptp` | `maximum drift` | `less: 100` (µm) | `maxDriftEstimate` | peak-to-peak drift must be limited |
| non-somatic | `peak_before_to_trough_ratio` | `peak₁/trough` | `less: 3` | `troughToPeak2Ratio` | detects axonal/dendritic waveform shape |
| non-somatic | `peak_before_width` | `peak₁ width` | `greater: 0.00015` (s) | `mainPeak_before_width` | pre-trough peak width |
| non-somatic | `trough_width` | `trough width` | `greater: 0.0002` (s) | `mainTrough_width` | trough width |
| non-somatic | `peak_before_to_peak_after_ratio` | `peak₁/peak₂` | `less: 3` | `peak1ToPeak2Ratio` | detects axonal/dendritic waveform shape |
| non-somatic | `main_peak_to_trough_ratio` | `peak_main/trough` | `less: 0.8` | `mainPeakToTroughRatio` | large positive peak vs. trough flags non-somatic origin |

> [!NOTE]
> Two thresholds are relaxed from SpikeInterface's defaults in this pipeline: `snr` (5 → 4.5) and
> `rp_contamination` (0.1 → 0.15). The units recovered by the relaxation were spot-checked in Phy
> (ISI view) before settling on these values — see the comment above `bombcell_thresholds` in
> [spikeGLX_pipeline_np2.py](lib/np2/sorting/spikeGLX_pipeline_np2.py) and
> [lib/np2/sorting/README.txt](lib/np2/sorting/README.txt), "Adjusting Bombcell thresholds".

## Computed but not adjustable

Bombcell also computes and plots these three — their histogram panels carry a grey bar, since
there is no threshold to set. Confirmed against Bombcell's own `classification.py`: none of them
ever affects the label.

| Metric | Plot label | Meaning |
|---|---|---|
| `drift_std` | `cum. drift` | cumulative drift over the recording (vs. `drift_ptp`'s single worst excursion) |
| `isolation_distance` | `isolation dist.` | separation from neighbouring units in PCA feature space |
| `l_ratio` | `L-ratio` | estimated fraction of borderline spikes possibly belonging to a neighbour |

---

## Three metrics worth knowing in detail

Most metrics carry over from Bombcell unchanged. These three are computed by SpikeInterface's own
estimators, so their behaviour differs from what Bombcell's wiki describes.

### `amplitude_median` — spike amplitude

SI takes the **median of every detected spike amplitude** for the unit (ported from IBL). Bombcell
natively averages a sample of raw waveforms pulled straight from the binary file (`rawAmplitude`,
over `nRawSpikesToExtract` spikes). Same physical quantity, different estimators — so the numbers
don't transpose between the two, and neither do thresholds quoted in papers using native Bombcell.
The defaults differ accordingly: **30 µV here, 40 µV in Bombcell.**

Amplitude is a proxy for isolation quality, not a measure of it: units closer to the probe tend to
be better isolated, but the right cut-off shifts with region, depth and probe. Both projects say
the same thing — tune this one per dataset rather than trusting any default.

### `rp_contamination` — refractory-period violations

Uses the **Llobet & Wyngaard (2022)** estimator — the method Bombcell's own docs call the correct
one (their `hillOrLlobetMethod = false`), which accounts for contamination from Poisson sources
like electrical noise or several nearby neurons, rather than assuming a single contaminating
neuron. So this matches Bombcell's recommended setting, not its legacy Hill formula.

Fixed parameters here: refractory period **1.0 ms**, censored period **0 ms**. Bombcell natively
scans a range of `tauR` values and keeps whichever gives the smallest estimate — SI does not, so
expect slightly different numbers on the same data even though the method agrees.

Counts every violating *pair*: three spikes inside the refractory window count as three
violations, not one.

### `amplitude_cutoff` — fraction of spikes missing

**This is where the two implementations genuinely differ.** SI fits the amplitude histogram
assuming a **symmetric** distribution — its docstring states this is *not valid in the presence of
drift*. Bombcell natively classifies on a Gaussian-with-cutoff fit
(`percentageSpikesMissing_gaussian`) and keeps the symmetric variant as a secondary metric it
never classifies on. This pipeline therefore classifies on what Bombcell treats as the weaker
estimate.

**What this means for you.** On a drifting recording, `amplitude_cutoff` overestimates the missing
fraction and pushes real units into `mua`. It also returns `NaN` (metric skipped for that unit)
below roughly 500 spikes — 100 histogram bins with a minimum 5:1 amplitude-to-bin ratio.

**How to check.** Look at the `spikes missing` panel of `metric_histograms.png` alongside
`mua_units_upset.png`. If `amplitude_cutoff` causes a large share of the `mua` rejections *and*
the session's `ks4_motion.png` shows substantial drift, the metric is measuring drift rather than
spike detection. Relax it (`0.2` → `0.3`–`0.4`), or drop it from the mua thresholds for that
session and rely on `snr`, `presence_ratio` and `num_spikes` instead.

Bursty cells (striatal MSNs, for instance) violate the underlying assumption regardless of drift —
another reason not to over-tighten this one.

---

## Non-somatic units

This pipeline runs with `split_non_somatic_good_mua=True`, so non-somatic units keep their
good/mua distinction (`non_soma_good` / `non_soma_mua` rather than a single `non_soma`) — a unit's
quality isn't lost just because it was flagged axonal/dendritic.

`ClusterSelectionTable.m` surfaces this as the `is_non_somatic` column and **excludes non-somatic
units from `keep` by default**. Hand-edit `keep` to include a specific one, e.g. for axonal signal
analyses.


