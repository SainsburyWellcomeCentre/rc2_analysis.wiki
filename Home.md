# rc2_analysis

Preprocessing, sorting and analysis pipeline for Neuropixels 2.0 recordings from the RC2
(rollercoaster) setup. It orchestrates **SpikeInterface + Kilosort 4 + Bombcell** on the Python
side, with MATLAB helpers for formatting, quality control and visualisation.

This wiki walks you through using it, from a bare machine to formatted data and figures.

> [!IMPORTANT]
> These pages document the **`alexia-pipeline`** branch. It is not merged into `master` yet — make
> sure you cloned that branch (`git clone -b alexia-pipeline ...`), or nothing here will match what
> you have.

---

## Where to start

**Setting up a new machine?** Read the pages in order:

1. **[Installation](Installation)** — prerequisites, cloning, the install script, MATLAB.
   Done once per machine.
2. **[Configuration](Configuration)** — what each `path_config.m` path means, and how to fill in
   the experiment list CSV. The install script writes the config for you; this page is what you
   check it against.
3. **[Running the pipeline](Usage)** — the day-to-day workflow: sorting, curation, trigger, LFP
   power and anatomy, formatting, loading the data, figures.

**Already installed?** Go straight to [Running the pipeline](Usage). The two reference pages below
are for when the defaults don't fit your data:

- **[Bombcell curation](Bombcell-curation)** — the automatic curation labels every unit for you.
  Read this when a whole class of units looks mislabelled and you need to adjust the thresholds
  (cerebellum in particular).
- **[Cross-session matching](Cross-session-matching)** — optional. Track the same units across
  several sessions of one animal with UnitMatch, for chronic recordings.

---

## Citing and contributing

If you use this pipeline in a publication, please cite the associated paper (Velez-Fort et al.,
202x) and include the repository commit SHA used to produce your results — the pipeline records it
automatically alongside every saved dataset and figure.

If you find this project useful, star the repository. For problems or suggestions, open an issue
via the repository's Issues tab.
