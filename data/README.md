# Chapter-level Data Folder

This folder is **optional**. It can be used for:

- **Data shared by several figures:** the metadata of shared intermediate data are stored here once to **avoid duplication**. In this case the folder is required. If the intermediate data are used by a single figure, document them in the folder of that figure instead.
- **A working dataset inventory:** a list of the input datasets used in the chapter (see below).

If you need neither, delete this folder.

The folder contains **metadata only**, not datasets, to support reproducibility.

## Data Shared by Several Figures

Please create a subfolder for each multi-figure case using the following naming convention:

**figsXX_YY_KK_HH**

- XX: chapter number
- YY, KK, HH, etc.: figure numbers (add or remove as needed)

Each subfolder must contain the following folders:

| Folder | Contents |
|---|---|
| `input_data/` | README and, optionally, a working list of the shared datasets |
| `intermediate_data/` | README and `intermediate_data.yml`, with the metadata of the shared intermediate data |
| `final_data/` | README only |

The README of each figure that uses these data must link to the subfolder.

## Working Dataset Inventory (Optional)

To support the development of the code, you may keep here a single inventory of the input datasets used in the chapter (e.g. `input_data_draft.csv`), in any format. We suggest including the name, version and DOI or link of each dataset, and the figures that use it.

If you prefer, keep separate lists in the `input_data/` folder of each figure or group of figures, but list each dataset in one place only.

The inventory is a working aid: it does not replace the submission through CEDA and it will not be checked. It can stay in the repository, but the validated metadata files (JSON) are the reference if there are any differences.

## Input and Final Data

Authors must submit input data metadata, final data and their metadata for each figure through the IPCC Data Delivery Service on CEDA, which is the only official submission route. They are not stored in this folder, even if several figures share them.

## Before Publication

Delete the example metadata file (`intermediate_data_example.yml`) from each subfolder.
