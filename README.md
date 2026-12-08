## A repo with code and data for Techniques in Marine Science 1 (MB5370) - R for Marine Science
# R for Marine Science

## Scientific Background & Aims
Ecological and organismal datasets collected across marine field surveys and automated sensors are inherently noisy, often suffering from wide table layouts, inconsistent taxonomic or site naming, missing values, and unaligned spatial metadata. The aim of this repository is to implement reproducible `tidyverse` and spatial R workflows that transform raw marine datasets into tidy, statistically valid structures and publication-quality figures.

## Repository Structure
```text
├── scripts/            # Annotated R scripts (.R) for data wrangling and spatial mapping
├── qmd/                # Reproducible Quarto documents (.qmd) combining code, prose, and outputs
├── data/               # Input datasets and reference dictionaries (raw vs. cleaned)
└── outputs/            # Exported publication-ready figures (.png) and summary tables
