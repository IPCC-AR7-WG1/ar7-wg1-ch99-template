# Chapter-level Data Folder

This folder is **recommended**. It can be used for:

- **Data shared by several figures:** the metadata of shared intermediate data are stored here once to **avoid duplication**. In this case the folder is required. If the intermediate data are used by a single figure, document them in the folder of that figure instead.
- **Working documentation of the input data:** information on the input datasets used in the chapter (see below).

If no data are shared and the input data are documented in the figure folders, delete this folder.

The folder contains **metadata only**, not datasets, to support reproducibility.

## Data Shared by Several Figures

Please create a subfolder for each multi-figure case using the following naming convention:

**figsXX_YY_KK_HH**

- XX: chapter number
- YY, KK, HH, etc.: figure numbers (add or remove as needed)

Each subfolder must contain the following folders:

| Folder | Contents |
|---|---|
| `input_data/` | README and, if not kept elsewhere, working documentation of the shared input data |
| `intermediate_data/` | README and `intermediate_data.yml`, with the metadata of the shared intermediate data |
| `final_data/` | README only |

The README of each figure that uses these data must link to the subfolder.

## Working Documentation of the Input Data (Recommended)

To support the development of the code, we recommend documenting here the input datasets used in the chapter, in any format. This may include a list of the datasets (e.g. `input_data_draft.csv`) with their name, version, DOI or link, license and the figures that use them, as well as access instructions, provenance information and any standard preprocessing.

If you prefer, keep this documentation in the `input_data/` folder of each figure or group of figures, but describe each dataset in one place only.

This documentation is a working aid: it does not replace the submission through CEDA and it will not be checked. It can stay in the repository, but the validated metadata files (JSON) are the reference if there are any differences.

## Input and Final Data

Authors must submit input data metadata, final data and their metadata for each figure through the [IPCC Data Delivery Service on CEDA](https://arrivals.ceda.ac.uk/ipcc/intro/), which is the official submission route. Input data metadata can also be kept in this folder, which is especially useful when several figures share the same datasets.

## Before Publication

Delete the example metadata file (`intermediate_data_example.yml`) from each subfolder.
