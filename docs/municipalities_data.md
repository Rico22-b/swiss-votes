Municipality Data – Swiss Votes

1. Data source

The municipality data were obtained from the Swiss Federal Statistical Office (FSO).

Source: https://www.agvchapp.bfs.admin.ch/fr/typologies/query

The dataset contains 2,110 Swiss municipalities, based on the municipality structure as of 1 January 2026.

2. Variables

Seven variables were retained:

bfs_number: Official FSO municipality identifier.

municipality: Municipality name.

canton: Canton abbreviation.

language_region: German, French, Italian or Romansh.

urban_rural: Urban, intermediate or rural classification.

municipality_type_9: Detailed nine-category municipality typology.

mountain_region: Classification indicating whether the municipality belongs to a mountain region.

3. Data preparation

The following steps were performed:

Selected the seven relevant variables from the original FSO Excel dataset.

Replaced numerical classification codes with descriptive labels using the source workbook's classification legends.

Translated the descriptive labels into English with ChatGPT assistance.

Imported the prepared Excel file into Python using pandas.

Checked for missing values and duplicate municipality identifiers.

Exported the dataset to CSV and compared the result with the imported Excel data.

Files:

data/raw/Swiss_Votes_municipalities_English_2026.xlsx

notebooks/03_collect_municipalities.ipynb

data/processed/municipalities_2026.csv

4. Quality checks

The following checks were completed successfully:

2,110 municipalities retained.

No missing values in the selected variables.

No duplicate FSO municipality identifiers.

No unexpected differences between the prepared Excel data and the exported CSV.

5. Limitations

The dataset represents the municipality structure of 2026, but some underlying classifications are older.

In particular, the language-region classification is labelled 2011, while the urban/rural and nine-category municipality typologies are labelled 2012 in the FSO reference tables.

Municipality mergers between 2019 and 2026 may create inconsistencies when joining these data with historical election and voting results. These differences still need to be examined and addressed during data integration.

The English labels were translated with AI assistance and should not automatically be considered official FSO English terminology.

The Excel file currently stored in data/raw/ is already processed and translated, not the untouched original FSO export. The original source workbook should also be preserved to make the transformation fully reproducible.

6. Use in the project

These variables will be used to investigate whether differences between predicted and actual voting results vary systematically across language regions and municipality types.