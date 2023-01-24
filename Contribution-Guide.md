Thank you for your interest in contributing to CoastSeg. This guide will walk you through the installation process, testing procedures, and best practices for contributing to CoastSeg

## Installation Guide
---

### 1. Make a Fork of CoastSeg 

Click the `fork`  button located at the top right of the coastseg repository. This will create a fork copy of the coastseg repository that you can edit on your account. [Learn How to Fork from GitHub Docs](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

![image](https://user-images.githubusercontent.com/61564689/212405847-047511d1-961f-43f3-a5e4-7145795ea17f.png)


### 2. git clone your fork of coastseg onto your local computer

   ```bash
   git clone https://github.com/your-username/CoastSeg.git
   ```
### 3. Create an Anaconda Environment for CoastSeg Development
- We will install the CoastSeg package and its development dependencies in this environment.
- python `3.10` will also work
- python `3.11` will NOT work because tensorflow is not yet compatible with python 3.11 as of 1/13/2023. See the following [Tensorflow Issue](https://github.com/tensorflow/tensorflow/issues/58032) for progress.

  ```bash
  conda create --name coastseg_dev python=3.9 -y
  ```
### 4. Activate the Conda Environment
   ```bash
   conda activate coastseg_dev
   ```

### 5. Change Directory to the CoastSeg
- Go to the location where CoastSeg was installed on your computer.
<br> `cd <directory where you have coastseg source code installed>`
<br>**Example:** `cd c:\users\CoastSeg`
   ```bash
   cd CoastSeg
   ```

### 6. Install CoastSeg locally as a pip editable installation
   ```bash
   pip install -e .
   ```
- This command reads the required dependencies from CoastSeg's `pyproject.toml` file and installs them within your anaconda environment.
- Make sure to run this command in the `CoastSeg` directory that contains the `pyproject.toml` file otherwise this command will fail because pip won't find the `pyproject.toml` file
- `-e` means create an editable install of the package. This will add the files to the python path on your computer making it possible to find the sub directories of the package.See the [official documentation](https://pip-python3.readthedocs.io/en/latest/reference/pip_install.html#editable-installs).
- `.` means use the current working directory to install

### 8. Add the official CoastSeg Repository as an Upstream Branch:
Add the CoastSeg repository as an **upstream** branch which will allow you to push your changes to the CoastSeg when you're ready.
   ```bash
   git remote add upstream https://github.com/SatelliteShorelines/CoastSeg.git
   ```
- **upstream**: refers to the official CoastSeg repository hosted on GitHub
- **origin** : refers to your personal fork on your computer

### 9. Install Geopandas and JupyterLab Locally
   ```bash
   conda install -c conda-forge jupyterlab geopandas -y
   ```

### 10. Install the Development Dependencies
   ```bash
   pip install twine build pytest black
   ```
- `black` is a python formater that you can run on the code
- `pytest` is used to automatically run tests on the code
- `twine` is used to check and upload pypi packages to pypi
- `build` is used to build pypi packages

## Testing Guide
---
In the activated anaconda environment `coastseg_dev` change directories to be in the main coastseg directory. Within the main coastseg directory is a directory named `tests` within anaconda prompt use the command `cd tests` to change to this directory. Run the command `pytest` to run all the tests in the `tests` directory

Run the following commands within the coastsg directory.
``` bash
conda activate coastseg_dev
cd tests
pytest
```

## Format your code
To make your code adhere to python style standards use the `black` code formatter to automatically format the code. You'll need to change directories to the `src` directory, then to the sub directory `coastseg` and run the `black` here. If you were to run `black` in the main coastseg directory it would not format the code because the code for coastseg is located in directory `coastseg>src>coastseg`. 

Run the following commands within the coastsg directory.
``` bash
conda activate coastseg_dev
cd src
cd coastseg
black .
```

### Ready to Contribute?
1. Make a branch for your new code with a branch name that describes the contribution, such as `new_feature/size_button`
2. Switch to this branch an make at least 1 commit in this branch with your contribution.
3. Run `black` to format the code.
4. Run `pytest` to test your code.
5. Go to the official CoastSeg directory and open a pull request with your branch.

### CoastSeg Directory Structure
Coastseg has a source layout which is the recommend layout for pypi packages. This means all the source code for coastseg is located under the `src`(short for source) directory. Within the `src` directory is another directory `coastseg`, which contains the source code for coastseg. The source code is what provides all the functions that coastseg uses in notebooks located within the main `CoastSeg` directory (aka not within the `src/coastseg` directory). If you want to make any changes to the functionality of coastseg you will be changing the code within the source directory.

The UI used in the two notebooks is stored within `map_UI.py` and `models_UI.py`. In these files you will find one class that creates all the buttons, widgets and even a map that coastseg uses. By separating the UI from the source code it makes it easier to make UI changes without having to change the source code. 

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
│   |  |  |_models_UI.py
│   |  |  |_zoo_model.py
│   |  |  |_coastseg_logs.py
│   |  |  |
│   |  |  |bounding_boxes # contains geojson files for the bounding boxes for the shorelines coastseg automatically loads on the map
│   |  |  |downloaded_models # directory created by coastseg after a model is downloaded
│   |  |  |shorelines # contains geojson files the shorelines coastseg automatically loads on the map
│   |  |  |transects # contains geojson files the transects coastseg automatically loads on the map
|
├── docs
|   |_config.md
|   |_install.md # not showing them all here
|
├── tests # this directory contains automated tests and test data used to run tests
|   |_ test_data # this directory contains data used by the automated tests
|   | |_<data used to test coastseg>
|   |_ __init__.py
|   |   |_ conftest.py # creates objects and variables used by the rest of the tests
|   |   |_ test_roi.py # this test file tests roi.py
|
|___data
|    |_ <data downloaded here> # directory automatically created by coastseg when imagery is downloaded
| 
├── README.md
├── .github
└── .gitignore
└── pyproject.toml

```
