# Substring-Configurations-Bifacial-PV-Panels
Resources for “Statistical Performance Evaluation of Alternative Substring Configurations for Bifacial Photovoltaic Panels,” by Kai En Loo and Katherine A. Kim, published in Progress in Photovoltaics: Research and Applications.

Wiley Link: https://onlinelibrary.wiley.com/doi/10.1002/pip.70155


# Matlab Figure Files
These are the Matlab Figure files for the generated graphs used in the paper. Please refer to the paper for the descriptions. Seven Matlab .fig files are included in the .zip files below. Note that Fig. 7-9 are larger files because they each plot large datasets.

Zip File: Matlab_Figure_4-7_Files_20261216

Contains:
> Figure4.fig

> Figure6a.fig

> Figure6b.fig

> Figure6c.fig

> Figure7.fig

Zip File: Matlab_Figure_8_Files_20261216

Contains:

> Figure8.fig

Zip File: Matlab_Figure_9_Files_20261216

Contains:

> Figure9.fig

# Matlab Code and Data Files
These are the Matlab files and data files (Excel format) for the analysis conducted for this paper. Note that due to the individual file size limit, the code and data files are divided into separate files; please read the instructions carefully to reconstruct the exact file setup! There are 13 .zip files, which are detailed below.

## Code Files

Zip File: Matlab_Code_With_JUN_Data_20261231.zip

Contains:
> code/calculations/fit_hydra.m

PV model fitting: *Run to print out the calculated Rs and Rp for Channel 11. Channel can be changed by following the instructions in the file.*

> code/calculations/grouping_analysis.m

Analyze different PV channel groupings: *Run to print out the grouping analysis (detailed in the paper) for one datapoint (one minute) in June; associated PV curves are plotted. Set `monthTag` and `excelRow` in the file to select a different minute.*

> datasets\extracted_raw_data\JUN_raw\hydra1_JUN_raw_data_4_10-15-2024 21-30.xlsx

Data set files: Change 1 in the file name to the other channel numbers. Twelve separate data files, each for one of the 12 PV channels recorded during the month of June. The other months need to be added to this file separately (See Data Files section below).

> code/calculations/annual_automation.m

Analyze different PV channel over a year: *Note that the data for each month must be added into the `datasets\extracted_raw_data' folder before running this code. Warning: This code take a long time to run!*

## Data Files
After extracting `Matlab_Code_With_JUN_Data_20261231.zip', all these data files (except June, which is pre-loaded) should be added to the datasets\extracted_raw_data folder; then, Matlab file annual_automation.m can be run.

All Data Zip Files for each month: 

> JAN_raw.zip

> FEB_raw.zip

> MAR_raw.zip 

> APR_raw.zip

> MAY_raw.zip

> JUN_raw.zip 

> JUL_raw.zip

> AUG_raw.zip

> SEP_raw.zip 

> OCT_raw.zip

> NOV_raw.zip

> DEC_raw.zip

# Citation Information
If you use the above files or utilize knowledge from the article, please cite our work!

Citation (IEEE format):

Kai En Loo and Katherine A. Kim, “Statistical Performance Evaluation of Alternative Substring Configurations for Bifacial Photovoltaic Panels,” Progress in Photovoltaics: Research and Applications, 30 Nov. 2026, doi: 10.1002/pip.70155.
