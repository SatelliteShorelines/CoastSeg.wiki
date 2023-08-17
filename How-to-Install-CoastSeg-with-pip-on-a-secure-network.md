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
1. Determine where to create a `pip.ini` file 
- Run the following command in anaconda prompt to check the paths that pip will attempt to read a pip.ini file from.
- By default pip will attempt to load from the user configuration.
```
(base) PS C:\Users\dbuscombe> pip config -v list
For variant 'global', will try loading 'C:\ProgramData\pip\pip.ini'
For variant 'user', will try loading 'C:\Users\username\pip\pip.ini'
For variant 'user', will try loading 'C:\Users\username\AppData\Roaming\pip\pip.ini'
For variant 'site', will try loading 'C:\Users\username\AppData\Local\miniconda3\pip.ini'
```
2. Create the `pip.ini` file

Steps to create a pip.ini file
1. Open anaconda prompt
2. `cd %APPDATA%`
3. `cd pip`
- If the pip directory doesn't exist then run
```
mkdir pip
cd pip
```
4. Create the `pip.ini` file in the `%APPDATA%/pip` directory
- Run the command `notepad pip.ini`
- this will open notepad and click yes to create a new file


5. Fill the `pip.ini` file with the your information for the following fields.

```
[user]
	name = User Lastname
	email = ulastname@gmail.com
[core]
	autocrlf = true
[credential "helperselector"]
	selected = <no helper>
[http]
	sslCAInfo = C:\Users\username\Documents\DOIRootCA2.cer
[global] 
    cert = C:\Users\username\Documents\DOIRootCA2.cer

```
<img width="457" alt="example_pip_ini_cmd_prompt" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/21a49a8d-b83e-49ad-9be2-8158f87cc4eb">


6. Save the pip.ini
- Once you have entered the data click `save as` then for the field `Save as type` select `All Files`

<img width="451" alt="save_as_screeenshot" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/2230f1ba-a31e-4e50-aeba-d0a5317472d3">

<img width="464" alt="save_pip_ini_as" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/d88e1d34-1d35-4fa9-93ef-85b951722aaf">

7. Verify the pip.ini file was created successfully by running `DIR`. You should see it listed in directory.
<img width="458" alt="DIR_example" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/98df19b5-340d-4c87-9454-53e858612c4a">

8. Test if pip is configured correctly

Run the commands `pip -v list` or `python -m pip install --upgrade pip` to see if any ssl warnings appear. If they do then double check the pip.ini file is not a .txt file
- If this doesn't work try using the `--cert` flag along with the path to the cert file. This should tell you whether the cert file will let you download files on your network. If this doesn't work it might mean you don't have the correct cert file.
```
pip --cert  C:\\Users\\ulastname\\Documents\\DOIRootCA2.cer -v list

```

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

