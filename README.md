
# Genetic Analysis of the X Chromosome and Parkinson's Disease Across European Populations

`GP2 ❤️ Open Science 😍`

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24763711.svg)](https://doi.org/10.5281/zenodo.24763711)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Last Updated:** December 2026

> This repository is a fork of [nvk23/GP2_XWAS](https://github.com/nvk23/GP2_XWAS). See the original repository for more information and ongoing updates to the pipeline.

---

## **Summary**

This repository contains the code, data workflows, and results associated with the manuscript titled:  
**"Genetic Analysis of the X Chromosome and Parkinson's Disease Across European Populations."**

Sex chromosomes remain largely underexplored in Parkinson's disease (PD) because of the specialized quality control (QC) and imputation they require. In this study, we systematically evaluated X-chromosome-specific QC and preprocessing strategies to optimize genotype imputation and prepare data for an X-chromosome-wide association study (XWAS). We analyzed 137,774 European samples (43,159 cases; 94,615 controls) and 5,030 Ashkenazi Jewish (AJ) samples (2,664 cases; 2,366 controls) from the Global Parkinson's Genetics Program (GP2) and the Fox Insight Genetics Study (FIGS). Preparation was sex- and region-specific, including removal of invalid male heterozygous calls, harmonization of pseudoautosomal (PAR) boundaries, and separate imputation by sex and region. Sex-stratified and sex-combined association studies were performed per ancestry and meta-analyzed across cohorts.

Highlights of this work include:

- A chromosome-aware QC and imputation workflow that eliminates all biologically implausible diploid calls in hemizygous male non-PAR data (1,123,687 to 0 problematic variants post-imputation)
- Replication of previously reported sex-combined associations at the *GPM6B* and *RPL10* gene-dense region, with *GPM6B* reaching genome-wide significance in sex-stratified analyses for the first time
- Sex-stratified and sex-combined genome-wide significant associations at *RTL9*, strengthening a previously suggestive signal
- Six novel loci across the X chromosome, including a pseudoautosomal association at the *DHRSX* locus in PAR1

---

## **Data Statement**

- **Genotype and phenotype data** were obtained from the following cohorts:
  - [Global Parkinson's Genetics Program (GP2) Release 12](https://gp2.org/) — Tier 2 data (DOI: [10.5281/zenodo.20932193](https://doi.org/10.5281/zenodo.20932193)), genotyped on the Illumina NeuroBooster Array v1.0
  - [Fox Insight Genetics Study (FIGS)](https://foxinsight.michaeljfox.org/) — PD cases, genotyped on the Illumina Global Screening Array, combined with population controls from the National Cancer Institute (NCI)

- All cohorts underwent standardized sample- and variant-level quality control and ancestry inference using the [GenoTools](https://github.com/dvitale199/GenoTools) pipeline, followed by the X-chromosome-specific QC implemented in this repository.
- Analyses of the PAR regions were restricted to GP2 samples because of insufficient PAR coverage on the FIGS array.
- Imputation was performed with the [TOPMed Imputation Server](https://imputation.biodatacatalyst.nhlbi.nih.gov/) (TOPMed-r3 reference panel).
- Access to each dataset must be requested from the respective data platforms. GP2 data can be applied for through the [AMP®-PD website](https://amp-pd.org/register-for-amp-pd). Fox Insight data can be requested [here](https://foxinsight.michaeljfox.org/register).

---

## **Citation**

If you use this repository or find it helpful for your research, please cite the corresponding manuscript:

> **Genetic Analysis of the X Chromosome and Parkinson's Disease Across European Populations**  
> *Global Parkinson's Genetics Program (GP2), 2026*  
> *(DOI: pending)*

---

## **Repository Orientation**

```bash
.
├── 00_pre_imputation.ipynb
├── 01_post_imputation.ipynb
├── 02_gwas_prep.ipynb
├── 03_run_gwas.ipynb
├── 04_gwas_results.ipynb
├── 05_run_METAL.ipynb
├── extra/
│   ├── COJO.ipynb
│   ├── forest_plots.ipynb
│   ├── sex_het.ipynb
│   └── wgs_concordance.ipynb
├── plots/
│   ├── locusCompare_setAxes.R
│   ├── manhattan.R
│   ├── miami.R
│   ├── plotting.py
│   └── ref/
│       └── nearest_genes.csv
├── src/
│   └── run_metal_plink2.py
├── requirements.txt
├── requirements_R.txt
└── README.md
```

---

## Overview
GP2 XWAS is a collection of notebooks for preparing and running X-chromosome-wide association analyses: ingesting and annotating sample information, performing pre- and post-imputation QC, staging GWAS inputs (principal components and phenotype files), running association tests, and summarizing results with chromosome-focused visualizations.

## Installation
### Clone the repository:

```bash
git clone https://github.com/nvk23/GP2_XWAS.git

cd GP2_XWAS
```

### [Optional] Create a Conda environment:

```bash
conda create -n "gp2_xwas" python=3.11

conda activate gp2_xwas
```

### Install the required Python packages:

```bash
pip install -r requirements.txt
```

### [Optional] Install the R packages:

```bash
Rscript -e 'install.packages(grep("^[^#]", readLines("requirements_R.txt"), value = TRUE))'
```
```bash
Rscript -e 'remotes::install_github("boxiangliu/locuscomparer")'
```

## Running the Pipeline

- `00_pre_imputation.ipynb`: prepare inputs and sample annotations ahead of imputation.
- `01_post_imputation.ipynb`: convert imputed VCFs to PLINK2 files and perform post-imputation checks and filtering.
- `02_gwas_prep.ipynb`: stage files for association testing.
- `03_run_gwas.ipynb`: execute the XWAS run.
- `04_gwas_results.ipynb`: review summary statistics and visualizations.
- `05_run_METAL.ipynb`: meta-analyze the per-ancestry results with METAL and annotate the output with LocusZoom.

The notebooks in `extra/` are optional follow-ups, each independent of the others:

- `COJO.ipynb`: conditional and joint analysis of the PAR1 signal with GCTA.
- `forest_plots.ipynb`: per-study forest plots for variants of interest.
- `sex_het.ipynb`: test male vs female effect-size heterogeneity.
- `wgs_concordance.ipynb`: NBA vs WGS genotype concordance on chrX.

## Plotting
`plots/plotting.py` generates chrX Miami or Manhattan plots directly from PLINK2 `.glm` output or METAL meta-analyses, either as a library or from the command line.

The `.R` scripts in `plots/` are standalone figure scripts, and need the R packages listed in `requirements_R.txt`.

- `manhattan.R`: chrX Manhattan plot of the sex-combined results, with nearest-gene labels.
- `miami.R`: the same, as a male vs female Miami plot.
- `locusCompare_setAxes.R`: LocusCompare scatter plus per-sex LocusZoom panels for one locus. r² shading comes from the Ensembl REST LD endpoint, so it needs network access but no API token.

`plots/ref/nearest_genes.csv` maps each labelled rsID to its nearest gene and whether the signal is novel or previously identified; edit it to add or correct an entry.

---

## Key Analyses
1. X-Chromosome-Specific Quality Control
    * Male and female samples processed separately within each ancestry; heterozygous calls in the male non-PAR region set to missing; PAR boundaries harmonized to the TOPMed-r3 reference panel (GRCh38: PAR1 < 2,781,479 bp; non-PAR 2,781,479–155,701,383 bp; PAR2 > 155,701,383 bp)
2. Sex- and Region-Specific Imputation
    * TOPMed imputation run separately by sex, and separately for PAR and non-PAR in males; male non-PAR VCFs converted to PLINK2 without dosages to preserve hemizygous genotypes
3. Association Analysis
    * Male-only, female-only, and combined-sex logistic regression in PLINK2 per ancestry and region, using a random X-inactivation model (`--xchr-model 2`) and autosomal PCs as covariates
4. Meta-Analysis
    * Fixed- and random-effects (DerSimonian-Laird) meta-analysis across cohorts and ancestries with METAL, I² < 80% heterogeneity filter; lead variants defined with GWASlab in 150 kb windows (P < 5E-8)
5. Follow-Up Analyses
    * Conditional and joint analysis (GCTA-COJO) of the PAR1 signal, male vs female effect-size heterogeneity (two-sample Z-test), forest plots, and NBA vs WGS genotype concordance on chrX

## Analysis Notebooks / Scripts
| **Scripts**                    | **Description**                                                                 |
| ------------------------------ | ------------------------------------------------------------------------------- |
| `00_pre_imputation.ipynb`      | Sample sex annotation, region-specific QC for PAR and non-PAR, VCF preparation, and submission to TOPMed imputation |
| `01_post_imputation.ipynb`     | Download imputed VCFs, convert to PLINK2, and run post-imputation checks and filtering |
| `02_gwas_prep.ipynb`           | Generate principal components and prepare covariate and phenotype files         |
| `03_run_gwas.ipynb`            | Sex-stratified and combined-sex, region-stratified XWAS in PLINK2               |
| `04_gwas_results.ipynb`        | Miami, Manhattan, PAR1, and QQ plots; top variants; genomic inflation (λ, λ₁₀₀₀) |
| `05_run_METAL.ipynb`           | Meta-analysis with METAL, rsID annotation via LocusZoom exports, GWASlab lead variants, and PAR/non-PAR plots |
| `extra/COJO.ipynb`             | Conditional and joint analysis of the PAR1 (*DHRSX*/*XG*) signal with GCTA-COJO |
| `extra/forest_plots.ipynb`     | Per-study forest plots with fixed- and random-effects summaries for variants of interest |
| `extra/sex_het.ipynb`          | Male vs female effect-size heterogeneity using a two-sample Z-test              |
| `extra/wgs_concordance.ipynb`  | Concordance of NeuroBooster Array vs WGS heterozygous calls on chrX by sex and region |
| `src/run_metal_plink2.py`      | Prepares PLINK2 logistic output for METAL and runs fixed- and random-effects meta-analysis in the GP2 container |
| `plots/plotting.py`            | chrX Miami or Manhattan plots from PLINK2 `.glm` or METAL output, as a library or from the command line |
| `plots/manhattan.R`            | chrX Manhattan plot of the combined-sex results with nearest-gene labels        |
| `plots/miami.R`                | Male vs female Miami plot with nearest-gene labels                              |
| `plots/locusCompare_setAxes.R` | LocusCompare scatter plus per-sex LocusZoom panels for one locus (r² shading from the Ensembl REST LD endpoint; needs network access) |
| `plots/ref/nearest_genes.csv`  | Maps each labeled rsID to its nearest gene and whether the signal is novel or previously identified |

## Software
| Software  | Version   | Resource URL                                                               | RRID              | Notes                                  |
| --------- | --------- | -------------------------------------------------------------------------- | ----------------- | -------------------------------------- |
| Python    | 3.11      | [python.org](http://www.python.org/)                                       | RRID:SCR_008394 | Notebooks and plotting script; dependencies in `requirements.txt` |
| R         | 4.4.1     | [r-project.org](https://www.r-project.org/)                                | RRID:SCR_001905 | Figure scripts in `plots/`; dependencies in `requirements_R.txt` |
| PLINK     | 1.9       | [cog-genomics.org/plink/1.9/](https://www.cog-genomics.org/plink/1.9/)     | RRID:SCR_001757 | Merging                                |
| PLINK2    | 2.0       | [cog-genomics.org/plink/2.0/](https://www.cog-genomics.org/plink/2.0/)     | RRID:SCR_001757 | chrX preprocessing, VCF to PGEN conversion, and association testing |
| GenoTools | -         | [github.com/dvitale199/GenoTools](https://github.com/dvitale199/GenoTools) | -                 | Sample/variant QC, relatedness (KING), and ancestry prediction |
| imputationbot | 2.0.0 | [github.com/lukfor/imputationbot](https://github.com/lukfor/imputationbot) | -                 | Submitting and retrieving TOPMed Imputation Server jobs |
| METAL (random-metal build) | 0.1.0 | [github.com/explodecomputer/random-metal](https://github.com/explodecomputer/random-metal) | RRID:SCR_002013 | Fixed- and random-effects meta-analysis, run in the GP2 container; fork of [standalone METAL](https://csg.sph.umich.edu/abecasis/metal/) |
| GWASlab   | -         | [github.com/Cloufield/gwaslab](https://github.com/Cloufield/gwaslab)       | -                 | Lead variant identification            |
| LocusZoom | -         | [my.locuszoom.org](https://my.locuszoom.org/)                              | RRID:SCR_021374 | Regional association plots and rsID-annotated exports |
| GCTA-COJO | 1.94.3    | [yanglab.westlake.edu.cn/software/gcta](https://yanglab.westlake.edu.cn/software/gcta/) | -    | Conditional and joint analysis of the PAR region |
| Ensembl REST API (LD endpoint) | REST 15.12; release 116 | [rest.ensembl.org](https://rest.ensembl.org/documentation/info/ld_id_get) | RRID:SCR_002344 | r² shading via `/ld/human/:rsid/1000GENOMES:phase_3:EUR`; used because LDlink's 1000 Genomes panel is autosome-only |

---

> *For questions, please open an issue or contact the corresponding author at dawg@gp2.org.*
