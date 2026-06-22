# Single-Cell Transcriptomic Analysis of CRC Tumor Microenvironment

---

## Motivation

My primary research quantifies germline genetic risk for colorectal cancer through polygenic risk scoring (PRS) in the UK Biobank and All of Us Research Programs. This project is an extension that bridges that germline work with what's happening at the expression level inside the tumor itself.

scRNA-seq lets me resolve individual cell types within the tumor microenvironment (TME).

---

## Dataset

**Lee et al. 2020, Nature Genetics** — *Lineage-dependent gene expression programs influence the immune landscape of colorectal cancer*

- GEO Accession: [GSE132465](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132465)
- 63,689 cells (post-QC) from 23 CRC patients
- 22 tumor samples (SMC##-T) + 11 normal mucosa samples (SMC##-N)
- Raw UMI count matrix: genes × cells

> Raw data files are not committed to this repo. See `data/README.md` for download instructions.

---

## Technical Highlight: Memory-Efficient Data Loading

The raw count matrix is 4.1 GB uncompressed. I engineered a chunked sparse loading pipeline to read 1,000 genes at a time, converting each chunk to a CSR sparse matrix immediately, then stacking and transposing at the end. Peak RAM per chunk stays under 2 GB. The final AnnData object is sparse and loads in a few seconds from the `.h5ad` checkpoint.

---

## Project Phases

### Phase 1: QC & Preprocessing
**Notebook:** `notebooks/01_QC_preprocessing.ipynb`

**Key Filters:**

| Filter | Threshold | Rationale |
|--------|-----------|-----------|
| Min genes per cell | > 500 | Data-driven: 1st percentile = 412 |
| Max genes per cell | < 6,000 | Matches paper. Aligns with 99th percentile (5,690): removes likely doublets |
| Min UMI counts | > 1,000 | From Lee et al. methods |
| Mitochondrial % | < 20% | From Lee et al. |
| Min cells per gene | ≥ 3 cells | Standard. Removes genes with no signal |

**Results:** 63,689 → 61,903 cells · 33,694 → 25,645 genes

**Normalization:** CP10K (`normalize_total`, target_sum=1e4) → log1p transform

**HVG selection:** Top 2,000 highly variable genes using `batch_key='sample'`. Ensures genes are selected for within-patient biological variation, not between-patient technical differences across 33 samples.

**Checkpoint saved:** `GSE132465_preprocessed.h5ad`

---

### Phase 2: Dimensionality Reduction & Clustering
`notebooks/02_clustering.ipynb` *(in progress)*

Workflow: scaling → PCA → neighbor graph → UMAP → Leiden clustering

---

### Phase 3: Cell Type Annotation
`notebooks/03_cell_annotation.ipynb`

Workflow: marker gene identification → annotation against canonical CRC TME markers → validation against Lee et al. published annotations

---

### Phase 4: Differential Expression
`notebooks/04_differential_expression.ipynb`

Workflow: tumor vs. normal epithelial DE → volcano plot → pathway enrichment (Enrichr)

---

### Phase 5: TME Characterization
`notebooks/05_TME_characterization.ipynb`

Workflow: cell type composition per sample · CD8+/Treg ratio · T cell exhaustion markers

---

## Environment

```bash
pip install scanpy anndata leidenalg umap-learn matplotlib seaborn pandas numpy scipy jupyter
```

Python 3.14 · Scanpy · AnnData · WSL2 (Ubuntu)

---

## Repo Structure

```
notebooks/          # One notebook per phase
figures/            # Output plots organized by phase
data/README.md      # Download instructions (raw data not committed)
```

---

Maintained by:
Lasya Pasumarthy
MS Bioinformatics
Georgia Institute of Technology (Dec 2025)
