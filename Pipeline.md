# Pipeline

High-level overview of the analysis pipeline and links to scripts / workflows.

Overview
The pipeline performs:
1. Preprocessing / QC
2. Alignment / mapping
3. Quantification
4. Statistical analysis
5. Figure generation

Workflow engine
- If you use Snakemake / Nextflow / plain scripts, list the entrypoint:
  - Snakemake: `snakemake --cores N`
  - Script: `python scripts/run_pipeline.py --input data/raw --out results/`

Key commands
- Full run (example):
  scripts/run_all.sh --out results/

Important scripts
- scripts/trim_and_qc.sh
- scripts/map_reads.sh
- scripts/quantify.py
- scripts/run_analysis.R

Software & versions
- List important tools and versions used (e.g., bowtie2 2.5.2, samtools 1.17)
- Capture versions in environment.yml or Dockerfile.

Debugging tips
- Use verbose/logging flags for tools.
- Check intermediate directories (data/processed, logs/) for failures.