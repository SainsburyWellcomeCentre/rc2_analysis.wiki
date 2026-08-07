# Data

Overview
Describe the datasets used in the analyses, their formats, and where to obtain them.

Data layout (recommended)
- data/raw/ — original immutable files (FASTQ, BAM, CSV, etc.)
- data/processed/ — results of preprocessing
- data/metadata/ — sample sheets and README files

Datasets (fill in specifics)
- Dataset A — short description, location (S3 path / shared drive / DOI), any credentials needed
- Dataset B — description and link

Data access & privacy
- Note any access restrictions, consent requirements, or storage instructions.
- If a dataset requires credentials, point to the institution's data access guide.

Data dictionary
- sample_id: unique sample identifier
- date_collected: YYYY-MM-DD
- assay_type: e.g., scRNA-seq

Preparing data
- Include any scripts to place raw files in expected directories:
  scripts/prepare_data.sh data/raw data/processed