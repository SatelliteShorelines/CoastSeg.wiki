📦 CoastSeg

![CoastSeg](https://user-images.githubusercontent.com/3596509/189417290-d5c24681-39b7-4b97-afa8-1392cf759b08.gif)

- A mapping extension for [CoastSat](https://github.com/kvos/CoastSat) using [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models.
- GUI interface to download satellite imagery using CoastSat from Google Earth Engine


CoastSeg is a web browser tool for framing satellite image data extraction problems

* It is an interactive mapping extension for [CoastSat](https://github.com/kvos/CoastSat) using [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models
* CoastSeg facilitates satellite-derived shoreline mapping using [CoastSat](https://github.com/kvos/CoastSat) functionality, in a web-browser for greater interactivity and data visualization options, providing a web mapping interface to prepare data downloads, view data, analyze segmentation outputs, and subsequent analyses
* CoastSeg also facilitates the application of [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models for customized mapping of coastal landscapes, using deep learning based image segmentation on coastal satellite imagery

## 🌟 Highlights

1. CoastSeg will interface with, and extend the functionality of, [CoastSat](https://github.com/kvos/CoastSat) and [CoastSat.Slope](https://github.com/kvos/CoastSat.slope) by
   - facilitating deep learning based image segmentation on coastal satellite imagery, and
   - providing a web mapping interface to prepare data downloads, view data, analyze segmentation outputs, and subsequent analyses

The hope is to provide a standardized workflow that does not involve external processes such as a GIS or file browser, so analysis can be carried out on a cloud computer, among other potential advantages.

2. CoastSeg will facilitate the application of [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models for deep-learning-based image segmentation on geospatial imagery with a web mapping interface. Our hope is that the use of deep learning models would facilitate custom mapping of coastal features beyond the current scope of [CoastSat](https://github.com/kvos/CoastSat).

3. CoastSeg will eventually facilitate custom image segmentation and mapping, by helping implement models that you have trained using [Segmentation Gym](https://github.com/Doodleverse/segmentation_gym) and [Doodler](https://github.com/Doodleverse/dash_doodler) models
    

## How to Start Coastseg
- Make sure you've created the coastseg environment and installed all the necessary packages before starting coastseg
- View the installation instructions https://github.com/SatelliteShorelines/CoastSeg/wiki/Install-Instructions
1. Change to the CoastSeg Directory

- In your command prompt or terminal run the `cd` (change directory) command to the CoastSeg directory
  ```bash
  cd C:\Users\User1\CoastSeg
  ```

2. After you' ve installed coastseg's environment activate the `coastseg` environment activate with:
   ```bash
   conda activate coastseg
   ```

<img src="https://user-images.githubusercontent.com/61564689/184215725-3688aedb-e804-481d-bbb6-8c33b30c4607.png" 
     alt="coastseg activated in anaconda prompt" width="350" height="150">

3. Start the Jupyter Notebook
   ```bash
   jupyter lab custom_map.ipynb
   ```

## How to Sign up to use Google Earth Engine Python API

First, you need to request access to Google Earth Engine at https://signup.earthengine.google.com/. It takes about 1 day for Google to approve requests.

Once your request has been approved, with the `coastseg` environment activated, run the following command on the Anaconda Prompt to link your environment to the GEE server:

earthengine authenticate
A web browser will open, login with a gmail account and accept the terms and conditions. Then copy the authorization code into the Anaconda terminal. In the latest version of the earthengine-api, the authentication is done with gcloud. If an error is raised about gcloud missing, go to https://cloud.google.com/sdk/docs/install and install gcloud. After you have installed it, close the Anaconda Prompt and restart it, then activate the environment before running earthengine authenticate again.

Now you are ready to start using CoastSeg!

Note: remember to always activate the environment with conda activate coastsat each time you are preparing to use the toolbox.

Thanks @kvos for this awesome guide!

## How to Download Imagery

1. Authenticate with Google Earth Engine (GEE)
2. Select your Download Settings
3. Load Your Download Settings to CoastSeg
4. Create the CoastSeg Dashbaord and Map
5. Draw a bounding box
6. Click Generate ROIs button
7. Click ROI's on the map
8. Click Download ROI's button
9. Open `data` folder in CoastSeg Directory to View Downloads

- Downloads are organized by ROI id and labeled with the date and time they were downloaded

## How to use the Map
See https://github.com/SatelliteShorelines/CoastSeg/wiki/How-to-Use-the-Map

## How to Use the Settings
See https://github.com/SatelliteShorelines/CoastSeg/wiki/Settings

## What is an ROI (Region of Interest)?
See https://github.com/SatelliteShorelines/CoastSeg/wiki/What-is-an-ROI%3F

## How to Extract Shorelines
See https://github.com/SatelliteShorelines/CoastSeg/wiki/How-to-Extract-Shorelines

## How to Save and Load the Map State from Config Files
See https://github.com/SatelliteShorelines/CoastSeg/wiki/How-to-Use-Config-Files

## How to Extract Transects Cross Distances for Extracted Shorelines
See https://github.com/SatelliteShorelines/CoastSeg/wiki/How-to-Calculate-Transect-Cross-Distance-for-Extracted-Shorelines

### CoastSeg Directory Structure

- coastseg has a source layout

```
├── CoastSeg
│   ├── src
│   |  |_ coastseg
│   |  |  |_ __init__.py
│   |  |  |_bbox.py
│   |  |  |_roi.py
│   |  |  |_shoreline.py
│   |  |  |_transects.py
│   |  |  |_coastseg_map.py
│   |  |  |_exception_handler.py
│   |  |  |_extracted_shoreline.py
│   |  |  |_common.py
│   |  |  |_exceptions.py
│   |  |  |_map_UI.py
│   |  |  |_tkinter_window_creator.py
│   |  |  |_UI_models.py
│   |  |  |_zoo_model.py
│   |  |  |_coastseg_logs.py
|
├── docs
|   |_config.md
|   |_install.md
|
├── tests
|   |_ test_data
|   | |_<data used to test coastseg>
|   |_ __init__.py
|   |   |_ conftest.py
|   |   |_ test_sniffer.py
|
|___data
|    |_ <data downloaded here>
|
├── README.md
├── .github
└── .gitignore
└── pyproject.toml

```

## Install The Development Environment

1. Go to the location where CoastSeg was installed on your computer.
   <br> `cd <directory where you have coastseg source code installed>`
   <br>**Example:** `cd c:\users\CoastSeg`
2. Create an Anaconda environment specifically for development

- We will make a unique development environment named `coastseg_dev` with python 3.9
- we wan this environment to be separate from the original coastseg environment because extra dependencies no in the original coastseg environment will be installed.
  <br>`conda create coastseg_dev python = 3.9`

3. Activate coastseg development environment
   <br> `conda activate coastseg`
4. Install Geopandas and Jupyter in this environment

- Make sure to install jupyter and geopandas from the channel `conda-forge` otherwise there might be compatibility issues
  <br>`conda install -c conda-forge jupyter geopandas -y`

5. Pip install coastseg's dependencies from the local version of coastseg on your computer
   > `pip install -e . -v`

- Make sure to run this command in the `CoastSeg` directory that contains the `pyproject.toml` file otherwise this command will fail because pip won't find the `pyproject.toml` file
- `-e` means create an editable install of the package. This will add the files to the python path on your computer making it possible to find the sub directories of the package.See the [official documentation](https://pip-python3.readthedocs.io/en/latest/reference/pip_install.html#editable-installs).
- `-v` means **verbose**. This will cause pip to print more messages to the console
- `.` means use the current working directory to install
- make sure you run this command in the directory containing the `pyproect.toml` file. Otherwise pip won't know which dependencies to install

6. Install development dependencies within `requirements_dev.txt`
   > `pip install -r requirements_dev.txt`

- **-r :** this flag tells pip to install the dependencies from a requirements text file. See the [official documentation](https://pip-python3.readthedocs.io/en/latest/user_guide.html#requirements-files).

# How to Submit An Issue

1. Submit a `.txt` file containing your coastseg or coatseg_dev's dependencies
   > conda list -e > coastseg_deps.txt
   > or for your development environment
   > conda list -e > coastseg_dev_deps.txt
2. Write a detailed list of all the steps you took to cause your issue
3. Write your OS and web browser
4. If you made any changes to the source code make separate notebook to replicate the error your encountered
5. Include any data files used to replicate the issue
6. Create a branch
7. Add Commits
8. Submit a PR on Github


