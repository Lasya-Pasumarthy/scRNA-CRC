# Single-Cell Transcriptomic Analysis of CRC Tumor Microenvironment

**Lasya Pasumarthy** · Independent Project · 2026

---

## Motivation

My primary research quantifies germline genetic risk for colorectal cancer through polygenic risk scoring (PRS) in the UK Biobank. This project is a deliberate extension — bridging that germline work with what's happening at the expression level inside the tumor itself.

scRNA-seq lets me resolve individual cell types within the tumor microenvironment (TME), something bulk RNA-seq can't do. CRC is my domain; this is not a random dataset choice.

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

The raw count matrix is 4.1 GB uncompressed — too large to load as a dense pandas DataFrame on a 16 GB machine (~17 GB required). 

Rather than moving to a cloud environment, I engineered a chunked sparse loading pipeline: reading 1,000 genes at a time, converting each chunk to a CSR sparse matrix immediately, then stacking and transposing at the end. Peak RAM per chunk stays under 2 GB. The final AnnData object is sparse and loads in seconds from the `.h5ad` checkpoint.

---

## Project Phases

### ✅ Phase 1: QC & Preprocessing
**Notebook:** `notebooks/01_QC_preprocessing.ipynb`

**Key decisions:**

| Filter | Threshold | Rationale |
|--------|-----------|-----------|
| Min genes per cell | > 500 | Data-driven: 1st percentile was 412; paper used 200 but our distribution starts at ~500 |
| Max genes per cell | < 6,000 | Matches paper; aligns with 99th percentile (5,690) — removes likely doublets |
| Min UMI counts | > 1,000 | From Lee et al. methods |
| Mitochondrial % | < 20% | From Lee et al.; consistent with our 99th percentile (18.7%) |
| Min cells per gene | ≥ 3 cells | Standard; removes genes with no signal |

**Results:** 63,689 → 61,903 cells · 33,694 → 25,645 genes

**Normalization:** CP10K (`normalize_total`, target_sum=1e4) → log1p transform

**HVG selection:** Top 2,000 highly variable genes using `batch_key='sample'` — ensures genes are selected for within-patient biological variation, not between-patient technical differences across 33 samples.

**Checkpoint saved:** `GSE132465_preprocessed.h5ad`

---

### 🔄 Phase 2: Dimensionality Reduction & Clustering
`notebooks/02_clustering.ipynb` *(in progress)*

Planned: scaling → PCA → neighbor graph → UMAP → Leiden clustering

---

### ⏳ Phase 3: Cell Type Annotation
`notebooks/03_cell_annotation.ipynb`

Planned: marker gene identification → annotation against canonical CRC TME markers → validation against Lee et al. published annotations

---

### ⏳ Phase 4: Differential Expression
`notebooks/04_differential_expression.ipynb`

Planned: tumor vs. normal epithelial DE → volcano plot → pathway enrichment (Enrichr)

---

### ⏳ Phase 5: TME Characterization
`notebooks/05_TME_characterization.ipynb`

Planned: cell type composition per sample · CD8+/Treg ratio · T cell exhaustion markers

---

## Environment

```bash
pip install scanpy anndata leidenalg umap-learn matplotlib seaborn pandas numpy scipy jupyter
```

Python 3.14 · Scanpy · AnnData · WSL2 (Ubuntu) on ASUS ROG Zephyrus 14

---

## Repo Structure

```
notebooks/          # One notebook per phase
figures/            # Output plots organized by phase
data/README.md      # Download instructions (raw data not committed)
```

---

## Connection to Primary Research

My primary work ([CRC PRS study, UK Biobank](https://github.com/Lasya-Pasumarthy)) identifies who is genetically at risk for CRC using polygenic scores. This project asks a different question: once a tumor forms, what does its cellular landscape look like? Together they span the arc from germline risk to somatic tumor biology.
