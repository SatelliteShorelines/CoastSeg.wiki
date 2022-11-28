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