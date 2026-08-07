# Reproducing results

Exact steps and commands to reproduce figures and tables.

1. Install environment (see [Installation](Installation)).
2. Obtain data and place in `data/raw/` (see [Data](Data)).
3. Prepare data:
   scripts/prepare_data.sh data/raw data/processed
4. Run pipeline:
   scripts/run_all.sh --out results/
5. Build figures:
   python notebooks/generate_figures.py --input results/ --out figures/

Containerized reproduction (optional)
- Use Docker to run the entire pipeline in a container:
  docker run --rm -v $(pwd):/work rc2-analysis:latest /work/scripts/run_all.sh --out /work/results/

Notes
- Some steps require external credentials (e.g., access to S3). Document these in Data.