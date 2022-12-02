# Installation Instructions

**Looking to Contribute?**

- See our contribution guide to see how to install coastseg for contributing: [contribution guide](#contribution-guide)

### **Create an environment with Anaconda**

In order to use Coastseg you need to install Python packages in an environment. We recommend you use [Anaconda](https://www.anaconda.com/products/distribution) to install the python packages in an environment for Coastseg.

After you install Anaconda on your PC, open the Anaconda prompt or Terminal in in Mac and Linux and use the `cd` command (change directory) to go the folder where you have downloaded the Coastseg repository.

Create a new environment named `coastseg` with all the required packages by entering these commands:

### **Install Coastseg From PyPi** (Highly Recommended)

---

1. Create an Anaconda environment

- We will install the CoastSeg package and its dependencies in this environment.
  ```bash
  conda create --name coastseg python=3.9 -y
  ```

2. Activate your conda environment
   ```bash
   conda activate coastseg
   ```

- If you have successfully activated coastseg you should see that your terminal's command line prompt should now start with `(coastseg)`.

<img src="https://user-images.githubusercontent.com/61564689/184215725-3688aedb-e804-481d-bbb6-8c33b30c4607.png" 
     alt="coastseg activated in anaconda prompt" width="350" height="150">

3. Install geopandas with Conda
   - [Geopandas](https://geopandas.org/en/stable/) has [GDAL](https://gdal.org/) as a dependency so its best to install it with conda.
   - Make sure to install geopandas from the `conda-forge` channel to ensure you get the latest version.
   - Make sure to install both jupyterlab and geopandas from the conda forge channel to avoid dependency conflicts
     ```bash
     conda install -c conda-forge jupyterlab geopandas -y
     ```
4. Install the CoastSeg from PyPi
   ```bash
   pip install coastseg
   ```

**All the Installation Commands:**

```bash
conda create --name coastseg python=3.9 -y
conda activate coastseg
conda install -c conda-forge jupyterlab geopandas -y
pip install coastseg
```

### **Install CoastSeg Locally (Without PyPi package)**

---

1. Clone the CoastSeg repo:
   ```bash
   git clone --depth 1 https://github.com/SatelliteShorelines/CoastSeg.git
   ```

- `--depth 1` : means "give me only the present code, not the whole history of git commits" - this saves disk space, and time

1. Create an Anaconda environment

- We will install the CoastSeg package and its dependencies in this environment.
  ```bash
  conda create --name coastseg python=3.9 -y
  ```

2. Activate your conda environment
   ```bash
   conda activate coastseg
   ```

- If you have successfully activated coastseg you should see that your terminal's command line prompt should now start with `(coastseg)`.

<img src="https://user-images.githubusercontent.com/61564689/184215725-3688aedb-e804-481d-bbb6-8c33b30c4607.png" 
     alt="coastseg activated in anaconda prompt" width="350" height="150">

3. Install geopandas with Conda
   - [Geopandas](https://geopandas.org/en/stable/) has [GDAL](https://gdal.org/) as a dependency so it's best to install it with conda.
   - Make sure to install geopandas from the `conda-forge` channel to ensure you get the latest version.
   ```bash
   conda install -c conda-forge jupyterlab geopandas -y
   ```
4. Clone the CoastSeg Repository

```bash
  git clone https://github.com/SatelliteShorelines/CoastSeg.git
```

6. Install the coastseg pip package

- `-e` (editable install flag) install coastseg using the `pyproject.toml` located in coastseg's directory to install the coastseg package. See [pip documentation for -e](https://pip.pypa.io/en/stable/topics/local-project-installs/#:~:text=Editable%20installs%20allow%20you%20to,added%20to%20Python's%20import%20path.) for more information on how editable installations work.
- By making an editable install you won't need to install the coastseg files from pypi and will have all the files you need to develop with coastseg added to your python path. Using an editable install will avoid any import errors caused by not installing the package from pypi.
  ```bash
  pip install -e .
  ```

### **Having Installation Errors?**

Use the command `conda clean --all` to clean old packages from your anaconda base environment. Ensure you are not in your coastseg environment or any other environment by running `conda deactivate`, to deactivate any environment you're in before running `conda clean --all`. It is recommended that you have Anaconda prompt (terminal for Mac and Linux) open as an administrator before you attempt to install `coastseg` again.

#### Conda Clean Steps

```bash
conda deactivate
conda clean --all
```