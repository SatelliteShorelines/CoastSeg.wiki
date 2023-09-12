# How to Run a Script Using Anaconda Prompt

Running Python scripts using the Anaconda Prompt can be an efficient way to execute your scripts, especially when using libraries that are available in your Anaconda environment. Here's a step-by-step guide to help you run Python scripts using the Anaconda Prompt:

## Prerequisites

- Make sure you have Anaconda or Miniconda installed on your machine.

## List of Available Scripts:
1. transects_swap_points.py 
    - A script that reads a `config_gdf.geojson` and swaps the origin & end point for each transect.
    - The new transects (default name : `reversed_transects.geojson` ) are saved to the scripts directory
2. shorten_transects.py 
    - A script that reads a geojson file containing transects and can shorten or length each transect depending on the parameters used
    - The new transects (default name : `shortened_transects.geojson` ) are saved to the scripts directory
3. get_transects_points.py 
    - A script that reads a `config_gdf.geojson` and creates two geojson files `origin_points.geojson` containing the origin point & `end_points.geojson` for each transect.
    - Both of these geojson files are saved to the scripts directory


## Steps

### 1. Open Anaconda Prompt
- Navigate to the Start menu or application directory and open the Anaconda Prompt.

### 2. Navigate to the Scripts Directory

```bash
cd path_to_your_directory\coastseg
cd scripts
```

Replace path_to_your_directory with the location where the coastseg directory is located on your machine.

### 3. Running the Script
```
python script_name.py [options]
```
Example:
To run the script named transects_swap_points.py, you can execute:
```
python transects_swap_points.py -i 'C:\path_to_directory\CoastSeg\sessions\ID_rmh16_datetime08-22-23__12_49_23\config_gdf.geojson'
```
### 4. Getting Help
For most scripts, you can get a description of the available options and how to use them by using the -h or --help flag:

```
python script_name.py -h
```
Or:
```
python script_name.py --help
```
### 5. Viewing Script Documentation
Most well-maintained scripts include a header comment or a docstring at the beginning of the file that provides a brief overview of the script's purpose, usage, and available options. You can open the script in any text editor or IDE like Notepad++, VSCode, or similar to view this documentation.

