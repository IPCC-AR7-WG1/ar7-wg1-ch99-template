Chapter 99: chapter title
====================================
[![DOI](https://zenodo.org/badge/DOI/YOUR_ZENODO_DOI.svg)](https://doi.org/YOUR_ZENODO_DOI)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)
[![Metadata license: CC BY 4.0](https://img.shields.io/badge/Metadata%20license-CC%20BY%204.0-lightgrey.svg)](./LICENSE-METADATA)
![GitHub release](https://img.shields.io/github/v/release/YOUR_ORG/YOUR_REPO?logo=github)

## Contents

- [Contents](#contents)
- [Getting started](#getting-started)
- [Figures](#figures)
- [License](#license)
- [Disclaimer](#disclaimer)

## Getting started

Describe the scope of the repository, how figures are organised, how to set up the environment, and how to reproduce outputs. It should also link to the figure folders (figXX_YY/) and any shared resources (e.g., src/, data/, env/).

## Figures

Describe the figures in this chapter. Mention what each figure represents.

Example:

| Figure Folder | Figure Title | Published figure |
|---------------|--------------|------------------|
| [fig99_01](./fig99_01/) | Title of fig99_01 | Link to the published figure (once published) |
| [fig99_02](./fig99_02/) | Title of fig99_02 | Link to the published figure (once published) |
|  |  |  |
|  |  |  |
|  |  |  |

## License

This repository uses two licenses:

| Content | License | File |
|---|---|---|
| Code (`code/`, `src/`, `env/`, `Dockerfile`) | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | [`LICENSE`](./LICENSE) |
| Metadata and documentation (`.yml` metadata files, `README.md` files, `data/` folders) | [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/) | [`LICENSE-METADATA`](./LICENSE-METADATA) |

These licenses apply to all figure folders. If the code of a specific figure is under a different license (e.g. it includes third-party code), that figure folder must contain its own `LICENSE` file and state it in its README.

Datasets described in the metadata keep the license set by their provider, which is recorded in the `license` field of each dataset metadata file. The licenses above do not apply to them.

When changing the code license, update the `LICENSE` file, the `license` field in [`CITATION.cff`](./CITATION.cff) and the license badge at the top of this README so that all three match.

Figure images are not part of this repository: published IPCC figures are subject to IPCC copyright (see the README of each figure folder).

## Disclaimer
Please note that figures generated with the code in this repository may differ from the published versions due to the editorial process. The repository contains the latest available versions prior to publication.
