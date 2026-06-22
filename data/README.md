# Data

Raw data files are not committed to this repository due to file size (4.1 GB uncompressed).

## Download Instructions

1. Go to: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132465
2. Download: `GSE132465_GEO_processed_CRC_10X_raw_UMI_count_matrix.txt.gz`
3. Direct link: https://ftp.ncbi.nlm.nih.gov/geo/series/GSE132nnn/GSE132465/suppl/GSE132465%5FGEO%5Fprocessed%5FCRC%5F10X%5Fraw%5FUMI%5Fcount%5Fmatrix%2Etxt%2Egz
4. Unzip: `gunzip GSE132465_GEO_processed_CRC_10X_raw_UMI_count_matrix.txt.gz`
5. Place the `.txt` file in this `data/` directory

## Loading the Data

The raw matrix is 4.1 GB and cannot be loaded as a dense DataFrame on most laptops.
See `notebooks/01_QC_preprocessing.ipynb` for the chunked sparse loading pipeline.

After running Phase 1, a preprocessed checkpoint is saved as `GSE132465_preprocessed.h5ad`.
All subsequent phases load from this checkpoint — you only need to run the chunked loader once.
