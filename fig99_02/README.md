FIGURE TITLE
====================================
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](../LICENSE)

Figure X.X  From the IPCC Working Group I Contribution to the Seventh Assessment Report: Chapter X

## Contents

- [Contents](#contents)
- [Published figure](#published-figure)
- [Description](#description)
- [Data and code](#data-and-code)
- [Installation](#installation)
- [Expected output path](#expected-output-path)
- [How to cite](#how-to-cite) 
  - [Repository Citation](#repository-citation)
  - [Figure Citation](#figure-citation)
- [License](#license)
- [Disclaimer](#disclaimer)


## Published figure

> **To be completed by the TSU.** Authors: leave the placeholders in this section as they are.

The figure image is not stored in this repository. The official version is available here once the report is published:

- Figure: <LINK_TO_PUBLISHED_FIGURE>
- Chapter DOI: <CHAPTER_DOI>
- Figure and final data in the CEDA catalogue (once available): <CEDA_RECORD_LINK>

Published IPCC figures are subject to [IPCC copyright](https://www.ipcc.ch/copyright/).

Example:

- Figure: [Figure 3.4, IPCC AR6 WGI Chapter 3](https://www.ipcc.ch/report/ar6/wg1/figures/chapter-3/figure-3-4)
- Chapter DOI: [10.1017/9781009157896.005](https://doi.org/10.1017/9781009157896.005)


## Description

Write a clear, concise, and self-contained description of the figure:

- What does the figure show?

- What datasets/models are used?

- What time period does it cover?

- Any important features or highlights?


## Data and code

Describe the data and code used to produce the figure:

- **Data:** the metadata of the input and final data are submitted through the [IPCC Data Delivery Service on CEDA](https://arrivals.ceda.ac.uk/ipcc/intro/). The TSU adds the validated input data metadata to [`data/input_data/`](./data/input_data/). Relevant intermediate data are documented in [`data/intermediate_data/`](./data/intermediate_data/).
- **Code:** the scripts are in [`code/`](./code/). State which script to run to produce the figure.

If the figure shares data or code with other figures:

- **Shared intermediate data:** link to the corresponding folder in [`data/`](../data/) at the repository root instead of duplicating the metadata.
- **Shared code:** indicate which code in [`src/`](../src/) is used, and which script in `code/` calls it with the settings of this figure.


## Installation

example:

1. Clone the repository

```bash
git clone https://github.com/YOUR_ORG/YOUR_REPO.git
cd YOUR_REPO
```

2. Create the environment

```bash
conda env create -f env/environment.yml
```
This will create a new conda environment with the name defined in the `env/environment.yml` file (e.g., ipcc-fig-env).

3. Activate the environment

```bash
conda activate ipcc-fig-env
```

4. Run the figure generation pipeline

......


## Expected output path

The generated figure should not be committed. Provide the expected output file paths from the tool's run:

- Include multiple paths if the figure has multiple sub-panels.

example:
- recipe_ipccwg1ar6ch3_atmosphere_YYYYMMDD_HHMMSS/plots/fig_3_4_cmip5/fig-3-4/gsat_Global_CMIP5_historical-rcp45_anom_1850-2020.eps
- recipe_ipccwg1ar6ch3_atmosphere_YYYYMMDD_HHMMSS/plots/fig_3_4_cmip6/fig-3-4/gsat_Global_CMIP6_historical-ssp245_anom_1850-2020.eps
- recipe_ipccwg1ar6ch3_atmosphere_YYYYMMDD_HHMMSS/plots/fig_3_4_collect/collect/gsat_Global_multimodel_anom_1850-2020.eps


## How to cite

If you use this repository or any of its contents in your work, please cite it appropriately.

### Repository Citation
To cite the repository, use the [`CITATION.cff`](../CITATION.cff) file at the repository root. You can generate a citation in your preferred format by running the following command from the repository root:

```bash
cffconvert --format bibtex
```

### Figure Citation

> **To be completed by the TSU.** Authors: leave the placeholders in this section as they are.

If you use Figure <figure number eg 3.4> from the IPCC report, please cite it as:

<FULL_CITATION_OF_THE_CHAPTER> (according to the IPCC editorial citation rules)


## License

The contents of this figure folder (code, documentation and metadata files) are released under the repository license, the Apache License 2.0 (see [`LICENSE`](../LICENSE)).

If the code in this folder is under a different license (e.g. it includes third-party code), add a `LICENSE` file to this folder and state the license of the code here.

Datasets described in the metadata keep the license set by their provider (see the metadata in [`data/`](./data/)).

The figure image is not part of this repository: the published IPCC figure is subject to IPCC copyright.


## Disclaimer
Please note that figures generated with the code in this repository may differ from the published versions due to the editorial process. The repository contains the latest available versions prior to publication.


# 🟡Checklist Before Finalizing (delete when you complete the README.md)

- Updated title (and license badge, if the license of this folder is different)

- Correct figure number and chapter

- No figure images committed to the repository

- Example metadata file (`intermediate_data_example.yml`) deleted from `data/intermediate_data/`

- Descriptive summary in the Description section

- Image output paths match the real output

- Input data, final data and their metadata submitted through CEDA

- `data/intermediate_data/intermediate_data.yml` completed, or deleted if not relevant

- Code authors of this figure listed in `code/code.yml` and included in the `CITATION.cff` at the repository root

- Sections marked "To be completed by the TSU" left unchanged

- License section is correct (repository license, or a `LICENSE` file in this folder if different)
