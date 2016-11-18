# Overview
You can contribute your open access dataset to the MetaSearch App by submitting a pull request with a csv file that follows a conventions that enables us to process your file and add it to the repository where it will show up in search results and visualizations.

We have a few required pieces of project and demographic information that allows us to merge with other datasets, but additional information is more than welcome. Generally each csv file has a corresponding T1 weighted MRI scan in NIfTI for each session/visit - this is optional but will allow you to link out to BrainBox to view and annotate the imaging data.

The general layout is that the `crawler` directory includes a list of organization/profile/owner directory that each have dataset directories with csv and mapping files.

```
- metasearch
| - crawler
  | - fcp-indi
    | - adhd200
      | - Brown_TestRelease_phenotypic.csv
      | - KKI_phenotypic.csv
      | - ...
      | - mapping.json
    | - dataset ... n
  | - organization ... n
```

# Steps to Contribute

## Setup
1. Fork the MetaSearch Repo
  - Sign into github and visit https://github.com/OpenNeuroLab/metasearch to create a fork under your own profile
2. Create a project directory 
  - Copy the example project to the `./metasearch/crawler/<project_dir>` directory using lowercase letters with words separated with an underline (e.g., `./metasearch/crawler/extract/abide_initiative`)

## Adding Raw Phenotypic Data
1. Add your raw csv files
  - You can add multiple files (e.g., from different study sites), but each file should have the same columns.
  - If your csv files are separated by demographics, neuropsych tests, etc., first concatenate them into a single file with all the columns.

## Adding a Mapping File to Common Data Elements 
1. Create a project directory
  https://github.com/OpenNeuroLab/metasearch/wiki/Mapping-Format