# Chapter-level Data Folder

This folder is used **only** when multiple figures share the same intermediate data or preprocessing workflow. In such cases, the metadata are stored here once to **avoid duplication**. If the intermediate data are used by a single figure, document them in the folder of that figure instead.

The folder contains **metadata only**, not datasets, to support reproducibility.

Please create a subfolder for each multi-figure case using the following naming convention:

**figsXX_YY_KK_HH**

- XX: chapter number
- YY, KK, HH, etc.: figure numbers (add or remove as needed)

Each subfolder must contain an `intermediate_data/` folder with an `intermediate_data.yml` file. The README of each figure that uses these data must link to the subfolder.

## Input and Final Data

Input data metadata, final data and their metadata are not documented here, even if several figures share them. Authors must submit them for each figure through the IPCC Data Delivery Service on CEDA, which is the only official submission route. See the `data/` folder of each figure.

## Before Publication

Delete the example metadata file (`intermediate_data_example.yml`) from each subfolder.
