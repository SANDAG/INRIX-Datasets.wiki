The Pre-2017 INRIX project contains SQL objects and a Python project.

To run the Python project
* Pull the INRIX-Datasets repository from GitHub into your local environment
* Checkout the remote branch associated with pre-2017 INRIX data-sets
* Update the settings.py file located in the python folder to point at the correct SQL Server instance and database containing the inrix SQL objects created by the inrixObjects.sql file in the sql folder
* Update the settings.py file located in the python folder with the desired full path of the folder containing the pre-2017 INRIX zip archives
* Use the environment.yml file located in the python folder to create the inrixLoadPre2017 Python virtual environment and set as the project interpreter
* Run main.py from the python folder as the working directory

## Python
| File | Description | 
| --- | --- |
| `environment.yml` | conda environment used to run inrix python files |
| `main.py` | orchestrator file used to load inrix datasets to the database environment |
| `settings.py` | settings file used to run inrix python files |


## Data
| File | Description|
| --- | --- |
| `tmcGeoPre2016.csv` | geo-spatial INRIX TMC network (pre-2016, assumed 2015) |
| `tmcHwyCovXRef2015.csv` | manually created cross-reference between INRIX TMC network and SANDAG's highway network (assumed 2015) |


## SQL Tables
| Name | Description | 
| --- | --- |
| `[inrix].[highway_coverage_xref_pre2017]` | manual lookup table of pre 2016 (2015?) TMC links and SANDAGs (2015?) highway coverage links |
| `[inrix].[holiday]` | holiday date table |
| `[inrix].[speed_data_pre2017]` | INRIX speed dataset pre-2017 data |
| `[inrix].[time_min1_xref]` | 1-minute time period cross-reference |
| `[inrix].[tmc_metadata_pre2017]` | INRIX pre-2017 TMC metadata table|
