### ⚠️The following instructions are valid as of 2023-08-16. If this proposed solution fails for you, please create a new [Issue](https://github.com/Doodleverse/CoastSeg/issues) ⚠️)

### ⚠️ Where possible, we advise you install the initial Coastseg conda environment not over a secure network. If and *ONLY* if that is not possible, please follow the instructions posted below carefully
### ⚠️ You must complete steps 1 & 2  to use coastseg over a secure network ⚠️
### ⚠️ The CoastSeg team is aware of issues with installing CoastSeg's conda dependencies ⚠️
- if you get an SSL error while running any of the `conda install` commands try the following command
- ONLY RUN THE PIP INSTALL COMMANDS AFTER CREATING A PIP.INI file [Go to Phase 1: Create a pip.ini File](#phase-1-create-a-pipini-file)

First, you must temporarily (for a few minutes) disable SSL verification. This should be done only once, when setting up the initial conda environment. If you find yourself having to do this for other instructions listed below and elsewhere, something is wrong and you should either start again from scratch, or raise an Issue if there is a legitimate bug. Coastseg developers are not liable for any unintended effects of ignoring the advice posted here, i.e. leaving `ssl_verify` to be `False` outside of the specific and unique case explained here.

```
conda config --set ssl_verify False
```

Now, you can install the rest of the dependencies. You must do this immediately.
```
conda install -c conda-forge geopandas jupyterlab -y
pip install coastseg
pip uninstall h5py -y
conda install -c conda-forge h5py -y
```

Finally, re-enable SSL verification. You *must* do this *immediately* after installing the conda packages above. If any of the above commands fail for whatever reason, you must also run this command to re-enable SSL. Coastseg developers are not liable for any unintended effects of ignoring the advice posted here, i.e. leaving `ssl_verify` to be `False` outside of the specific and unique case explained here.

```
conda config --set ssl_verify True
```



## Table of Contents
###  [Step 1: Install CoastSeg](#step-1-install-coastseg)
### [Step 2: Configure CoastSeg for a Secure Network](#step-2-configure-coastseg-for-a-secure-network)


## Step 1: Install Coastseg
### Phase 1: Create a pip.ini File
1. Create the pip configuration file
   -  Tell pip to use the path to your certification file using the following command

    ```
    pip config set global.cert <path to your cert>
    ```
    Example:
    ```
    pip config set global.cert C:\Users\sfitzpatrick\Documents\DOIRootCA2.cer
    ```
2. Check the contents of the pip configuration file
   - Run the command `pip config list` to list the contents of the pip configuration file
   ```
    (coastseg) C:\Users\uname\Anaconda3>pip config list
    global.cert='C:\\Users\\uname\\Documents\\DOIRootCA2.cer'
   ```
   Example:
   ```
   (coastseg) C:\Users\sfitzpatrick\Anaconda3>pip config list
   global.cert='C:\\Users\\sfitzpatrick\\Documents\\DOIRootCA2.cer'
   ```

3. Test if pip is configured correctly
 
Run the command : 

```
pip -v list
```

If you get no errors then you are done! 🎊 

Did you get errors? If so, run the following command:
  ```
  pip --cert  C:\\Users\\ulastname\\Documents\\DOIRootCA2.cer -v list
  ```
 If this command fails it might double check the correct location of the cert file is listed in your command

### What to do if pip fails
---
   1. Error Message contains the phrase 'Open SSL Module is not available'
    ```
    Can't connect to HTTPS URL because the SSL module is not available
    ```
   - **Solution:** Copy the following files from `CONDA_PATH\Library\bin` to `CONDA_PATH\DLLs`
   ```
   libcrypto-1_1-x64.*
   libssl-1_1-x64.*
   ```
   - Make sure to copy `libcrypto-1_1-x64.*` and `libssl-1_1-x64.*` to `CONDA_PATH\DLLs` 
   - `CONDA_PATH` is just the path to your anaconda installation 
   - Example :  `CONDA_PATH` : `C:\Users\sfitzpatrick\Anaconda3`
   - Example : `CONDA_PATH\Library\bin`: `C:\Users\sfitzpatrick\Anaconda3\Library\bin`
   - Example : `CONDA_PATH\DLLs`: `C:\Users\sfitzpatrick\Anaconda3\DLLs`
   - Original [Credit](https://stackoverflow.com/questions/55185945/any-conda-or-pip-operation-give-ssl-error-in-windows-10) for this solution







### Phase 2: Create a .condarc File

1. Make a `.condarc` file

Example location : `c:\Users\me\.condarc`
```
channels:
  - conda-forge
  - defaults
ssl_verify: C:\Users\ulastname\Documents\DOIRootCA2.cer
solver: libmamba
```

### Optional Step (only if you get ssl errors with git)
 1. Make a `.gitconfig` file
- Example location: `c:\Users\me\.gitconfig`
```
[user]
name = ulastname-usgs
email = ulastname@gmail.com
[credential]
	helper = wincred
[filter "lfs"]
	clean = git-lfs clean -- %f
	smudge = git-lfs smudge -- %f
	process = git-lfs filter-process
	required = true
[http]
	sslCAInfo = C:\\Users\\ulastname\\Documents\\DOIRootCA2.cer
```


### Phase 3: Install CoastSeg Normally

Now that pip is working, follow the rest of the installation instructions located on coastseg's front page. https://github.com/Doodleverse/CoastSeg

# Step 2: Configure CoastSeg for a Secure Network
To use coastseg on a secure network you need to add the location of the certification file for your network in the `certifications.json` file.

## Step by Step Guide
1. Open the `certifications.json` file

      This file is located in the main CoastSeg directory 

```
├── CoastSeg
│   ├── src
│   |  |_ coastseg
│   |  |  |_ __init__.py
│   |  |  |_bbox.py
│   |  |  |_roi.py
|
|___data
|    |_ <data downloaded here> # automatically created by coastseg when imagery is downloaded
|
|
|___certifications.json  *This is the file you need to modify*

```

![configuation_json](https://github.com/Doodleverse/CoastSeg/assets/61564689/fedfa2f7-8c83-4080-b55b-481514d4e40a)

2. Modify `cert_path` to have the full path to your cert file.
- Windows Users: Make sure to replace each `\` with  `\\`

 Here is an example of the full path to a cert file.

<img width="700" alt="image" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/fdd61b34-b3a4-4105-be93-1284c9ec56da">



3. That's it. You're done! 🎊 

