# Human Endometriosis Single Cell RNA-seq Pipeline

This repository contains a single cell (sc) transcriptomics workflow, featuring QC, clustering, integration, and annotation. 

---

## About the Data

The workflow processes Illumina-platform scRNA-seq data obtained from human endometrium across three phenotypes:

* **Original paper:** [Fonseca et al., *Nature Genetics* (2023)](https://www.nature.com/articles/s41588-022-01254-1)
* **scRNA-seq data:** [GEO Accession GSE213216](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213216)

| GEOID | sample_name | condition |
| :--- | :--- | :--- |
| **GSM6574511** | sample7 | Endometriosis |
| **GSM6574512** | sample8 | Eutopic Endometrium |
| **GSM6574514** | sample10 | Endometriosis |
| **GSM6574515** | sample11 | Endometriosis |
| **GSM6574516** | sample12 | Endometrioma |
| **GSM6574519** | sample15 | Endometrioma |
| **GSM6574525** | sample21 | Endometrioma |
| **GSM6574535** | sample31 | Eutopic Endometrium |
| **GSM6574536** | sample32 | Eutopic Endometrium |

---

## Repository Structure

```text
.
├── 1_qc.ipynb                    # Quality control, filtering, & mitochondrial metrics
├── 2_clustering.ipynb            # Normalization, HVG selection, & initial clustering
├── 3_integration.ipynb           # Batch-effect correction (scVI / Harmony / Combined)
├── 4_annotation.ipynb            # Cell type identification & marker dotplots
├── requirements.txt              # Dependencies for standard analysis (Python 3.13)
├── requirements_integration.txt  # Dependencies for integration (Python 3.11)
└── README.md
```

## Dependencies & Environment Setup

Because `scVI` and deep-learning integration frameworks require Python 3.11, while the rest of the workflow runs on current Python 3.13, this pipeline utilizes **two isolated virtual/Conda environments**.

### 1. Main Analysis Environment (Python 3.13)
Used for notebooks `1_qc.ipynb`, `2_clustering.ipynb`, and `4_annotation.ipynb` with `requirements.txt`.

```bash
# Create and activate environment
conda create -n endo_main python=3.13 -y
conda activate endo_main

# Install dependencies
pip install -r requirements.txt

# Register kernel for Jupyter Notebooks
python -m ipykernel install --user --name=endo_main --display-name "Python 3.13 (endo_main)"
```

### 2. Integration Environment (Python 3.11)
Used for notebooks `3_integration.ipynb` with `requirements_integration.txt`.

```bash
# Create and activate environment
conda create -n endo_integration python=3.11 -y
conda activate endo_integration

# Install dependencies
pip install -r requirements_integration.txt

# Register kernel for Jupyter Notebooks
python -m ipykernel install --user --name=endo_integration --display-name "Python 3.11 (endo_integration)"
```
