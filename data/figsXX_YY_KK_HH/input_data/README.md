# Input Data

## What is Input Data

Input data denotes the source data that underpins information in the assessment reports.

It is typically authored by credible, authoritative, trusted sources, who decide under which license it is published. 

In some instances, key datasets published under restrictive conditions can be made available to IPCC authors through special exemptions and waivers.

## Where to Find the Input Data Metadata

Authors must submit input data metadata for each figure through the [IPCC Data Delivery Service on CEDA](https://arrivals.ceda.ac.uk/ipcc/intro/). Once the TSU and CEDA have completed the quality checks, the TSU will add the validated metadata file (JSON) to the `data/input_data/` folder of each figure. Input data metadata can also be kept here, which is especially useful when several figures share the same datasets.

## Working Documentation of the Input Data (Recommended)

To support the development of the code, we recommend documenting the datasets shared by these figures, in any format, either here or in the [`data/`](../../) folder. This may include a list of the datasets (e.g. `input_data_draft.csv`) with their name, version, DOI or link and license, as well as access instructions and provenance information.

This documentation is a working aid: it does not replace the submission through CEDA and it will not be checked. It can stay in the repository, but the validated metadata files (JSON) are the reference if there are any differences.
