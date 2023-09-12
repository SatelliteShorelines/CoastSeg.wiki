# PyTMD Wiki

To apply tidal correction to your shorelines, you will need to download the fes 2014 model using this script from pyTMD. We will be using [pyTMD](https://github.com/tsutterley/pyTMD) to download the fes 2014 model as well as clip the model so various regions of the world so the model run faster. You will need to sign up at the website first and have a coastseg environment created in order for these steps to work.

# Step 1: Sign up for the FES2014 Model

1. Register for an AVISO+ account (its free)
    1. Sign up at [https://www.aviso.altimetry.fr/en/data/data-access/registration-form.html](https://www.aviso.altimetry.fr/en/data/data-access/registration-form.html)
    2. Make sure to select the **FES2014 / FES2012 (Oceanic Tides Heights)** model (see screenshot) when you register

![image](https://github.com/Doodleverse/CoastSeg/assets/61564689/5f188ced-0f7e-4732-b065-8eb8f2d54986)
<br>
2 . Once you’ve received your confirmation email and verified your AVIOS+ account login in your [AVISO account](https://www.aviso.altimetry.fr/en/my-aviso-plus.html)
<br>
3. After you've logged into your account select `My products` in the left side menu.
<br>
<img src="https://github.com/Doodleverse/CoastSeg/assets/61564689/bf5382f0-6bc0-4867-893d-c8f84a3d3760" alt="drawing" width="900" height="500"/>
<br>
    4. You should see `FES2014 / FES2012 (Oceanic Tides Heights)` should appear under Your current subscriptions. If you do move onto step 2.

![image](https://github.com/Doodleverse/CoastSeg/assets/61564689/d5758b7c-7a4a-4f48-8b0b-244a0f8d7d7a)



# Step 2: Activate your environment and choose a directory to store your model in

Activate the coastseg environment and go to the directory where you installed coastseg. Create a new directory called 'tide_model'. This new directory will be used to store the downloaded tide models
```
cd <location of your coastseg directory>
mkdir tides_model
cd scripts
```
![image](https://github.com/Doodleverse/CoastSeg/assets/61564689/abe482c6-e1d8-4d0b-adba-45ce6a0fd952)

# Step 3: Run the script

## ⚠️ Before you begin
Due to the large size of the fes2014 model you will need at least 14GB of space. Additionally the process of downloading and the preparing the model for coastseg takes roughly 3 - 4 hours. Fortunately, you will only need to do this once.


This script [[aviso_fes_tides.py is from pyTMD](https://pytmd.readthedocs.io/en/latest/api_reference/aviso_fes_tides.html)](https://pytmd.readthedocs.io/en/latest/api_reference/aviso_fes_tides.html) you must have an AVISO account for the script to download the model, if you don’t have an account yet see step 1.

### You will need:
1. Your AVISO username
2. Your AVISO password
3. The path to the location you want to download the model to
4. At least 14.6  GB of space on your computer
<br/>

### Steps to run the download script

0. TEMPORARY Until using the tide model is an official coastseg feature you will need to pip install these extra dependencies
```
conda install -c conda-forge pyTMD xarray
```
1. Change directories to the location of the script `cd C:\Users\Sample\coastseg\scripts`
- replace `C:\Users\Sample\coastseg` with the location of your coastseg directory
2. Replace the following template command with your email and the location of your coastseg directory
`python aviso_fes_tides.py --user <AVISO EMAIL> -D C:\Users\Sample\coastseg\tide_model --load --log --tide FES2014 -G`
3. Run the command and wait for the download to finish. See a sample command below
```
python aviso_fes_tides.py --user sample@gmail.com -D C:\Users\Sample\coastseg\tide_model --load --log --tide FES2014 -G
````
- When you run this command you will be prompted to enter your AVISO password
![image](https://github.com/Doodleverse/CoastSeg/assets/61564689/70c9306a-853c-45d5-8957-fd214c1c7ffd)

## Running into Problems?
1. Your account may not be verified yet, which means you can't download the model
2. Occasionally the AVISO server goes down. Wait a few hours and try again and see if its working.


# Step 4: Clip the FES2014 Model to Each Region
To make the tide predictions compute faster we need to clip the model it to various regions across the planet. After we've clipped the model to each region, when we want to predict the tide at a particular latitude and longitude we first figure out which region the point lies within, then we load the tide model we clipped to that region. 

- `-T or --tide_model` the full path to the directory containing the tide model downloaded in step 3
- `-R or --regions_file` the full path to the regions geojson file. You should find this file `tide_regions_map.geojson` in the `scripts` directory.

```
python clip_and_write_new_nc_files_cmd_line.py -T <location you downloaded tide model to in step 3> -R <your CoastSeg location \scripts\tide_regions_map.geojson>
````
- Example:
```
python clip_and_write_new_nc_files_cmd_line.py -T C:\development\doodleverse\coastseg\CoastSeg\tide_model -R C:\development\doodleverse\coastseg\CoastSeg\scripts\tide_regions_map.geojson
````

# Step 5: Validate Everything Finished
Each region will have the same format as region0 the full list of files is omitted for brevity.
```
├── CoastSeg
|
|___scripts
|    |_ aviso_fes_tides.py
|    |_ clip_and_write_new_nc_files_cmd_line.py
|    |_ tide_regions_map.geojson
|
|___tide_model
|    |_ fes2014
|    |     |_load_tide
|    |     |       |__2n2.nc.gz
|    |     |       |__eps2.nc.gz
|    |     |       |__ ....
|    |     |_ocean_tide
|    |     |       |__2n2.nc.gz
|    |     |       |__eps2.nc.gz
|    |     |       |__ ....
|    |
|    |_ region0
|    |     |_fes2014
|    |     |       |__load_tide
|    |     |       |       |__2n2.nc
|    |     |       |       |__eps2.nc
|    |     |       |       |__....
|    |     |       |__ocean_tide
|    |     |       |       |__2n2.nc
|    |     |       |       |__eps2.nc
|    |     |       |       |__....
|    |_ region1
|    |_ region2
|    |_ region3
|    |_ region4
|    |_ region5
|    |_ region6
|    |_ region7
|    |_ region8
|    |_ region9
|    |_ region10



```
# Tide Correction Script
⚠️ You must have run the script to download the FES2014 tide model before attempting to correct tides
This script provides utilities for modeling tides and correcting time series data based on tide predictions.

## Prerequisites
Ensure you have Python 3.x installed. The script depends on several Python libraries, including geopandas, pandas, pyTMD, and others. Make sure to install these dependencies before running the script.
## Usage

To use the script, provide the necessary command-line arguments as described below:

### Parameters:

1. **-C (or -c) [CONFIG_FILE_PATH]**
    - Description: Path to the configuration file.
    - Example: `-C "path_to_config_file"`
    - `CONFIG_FILE_PATH`: Path to the configuration file. This is the `config_gdf.geojson` in the session directory generated when shorelines were extracted


2. **-T (or -t) [RAW_TIMESERIES_FILE_PATH]**
    - Description: Path to the raw timeseries file.
    - Example: `-T "path_to_timeseries_file"`
    - `RAW_TIMESERIES_FILE_PATH`: Path to a csv file containing the time series created by extracting shorelines with coastseg. This timeseries 
     represents the intersection of each transect with the shoreline extracted for a particular date and time. It is not tidally corrected.


3. **-E (or -e) [REFERENCE_ELEVATION]**
    - Description: Set the reference elevation value. This is a float number.
    - Example: `-E 3`

4. **-S (or -s) [BEACH_SLOPE]**
    - Description: Set the beach slope value. This is a float number.
    - Example: `-S 2`

### Optional Configuration Options
If you didn't install the tide model in the default location you will need to modify the following variables

5. **-P (or -p) [TIDE_PREDICTIONS_FILE_NAME]**
    - Description: File name for saving a csv file containing the tide predictions for each date time in the timeseries provided.
    - By Default this file is named "tidal_predictions.csv"
    - Example: `-P "tidal_predictions.csv"`

6. **-O (or -o) [TIDALLY_CORRECTED_FILE_NAME]**
    - Description: File name for saving the tidally corrected time series csv file.
    - By Default this file is named "tidally_corrected_time_series.csv"
    - Example: `-O "tidally_corrected_time_series.csv"`

7. **-R (or -r) [MODEL_REGIONS_GEOJSON_PATH]**
    - Description: Path to the model regions GeoJSON file.
    - By default the program looks for `tide_regions_map.geojson` in the `scripts` directory
    - Example: `-R "c:\coastseg\scripts\tide_regions_map.geojson"`
    - `MODEL_REGIONS_GEOJSON_PATH`: Path to the location of the geojson file containing the regions used to create the clipped tide model in the previous steps. This file is typically located in the scripts directory within coastseg.  "c:\coastseg\scripts\tide_regions_map.geojson"`

8. **-M (or -m) [FES_2014_MODEL_PATH]**
    - Description: Path to the FES 2014 tide model directory.
    - Example: `-M "c:\coastseg\tide_model"`
    - `FES_2014_MODEL_PATH`: Path to the FES 2014 tide model, by default attempts to load from `coastseg\tide_model` if you installed the tide_model from 
       step 3 in a different location modify this variable to have the full location to the directory containing the clipped 2014 fes tide model.

### Running the script:

Use the parameters as described while executing the script. Here's an example usage:
**Example 1: Only Required Parameter**
```bash
cd scripts
python apply_tidal_correction.py -C "path_to_config" -T "path_to_timeseries" -E 3 -S 2
```
```
python apply_tidal_correction.py -E 3 -S 2 -C "C:\development\doodleverse\coastseg\CoastSeg\sessions\fire_island\ID_ham1_datetime08-03-23__10_58_34\config_gdf.geojson" -T "C:\development\doodleverse\coastseg\CoastSeg\sessions\fire_island\ID_ham1_datetime08-03-23__10_58_34\transect_time_series.csv"
```
**Example 2: All Available Parameters**
```bash
cd scripts
python apply_tidal_correction.py -C "path_to_config" -T "path_to_timeseries" -E 3 -S 2 -P "predictions.csv" -O "corrected.csv" -R "regions.geojson" -M "model_directory"
```
```bash
cd scripts
python apply_tidal_correction.py -E 3 -S 2 -C "C:\development\doodleverse\coastseg\CoastSeg\sessions\fire_island\ID_ham1_datetime08-03-23__10_58_34\config_gdf.geojson" -T "C:\development\doodleverse\coastseg\CoastSeg\sessions\fire_island\ID_ham1_datetime08-03-23__10_58_34\transect_time_series.csv" -P "tidal_predictions.csv" -O "tidally_corrected_time_series.csv" -R "C:\development\doodleverse\coastseg\CoastSeg\scripts\tide_regions_map.geojson" -M "C:\development\doodleverse\coastseg\CoastSeg\tide_model"
```


## Results
- `tidal_predictions.csv`: Contains the tide predictions for each datetime in the timeseries csv file given by `RAW_TIMESERIES_FILE_PATH`.
- `"tidally_corrected_time_series.csv"`: Contains the tidally corrected time series data based on the timeseries csv file given by `RAW_TIMESERIES_FILE_PATH`.

## Credits
Thank you [DEA-Coastlines](https://github.com/GeoscienceAustrali/dea-coastlines/wiki/Setting-up-tidal-models-for-DEA-Coastlines) for making a guide on how to use pyTMD and [pyTMD](https://pytmd.readthedocs.io/en/latest/api_reference/aviso_fes_tides.html) for making a easy to use script to download the AVISO FES 2014 Model.
The `model_tides` in this code has been modified and the original function was originally written by Robbi Bishop-Taylor for the `dea-tools` package https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/Tools/dea_tools/coastal.py#L466-L473