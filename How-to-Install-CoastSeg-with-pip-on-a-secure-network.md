### ⚠️ You must complete steps 1 & 2  to use coastseg over a secure network ⚠️
###  [Step 1: Install CoastSeg](#step-1-install-coastseg)
### [Step 2: Configure CoastSeg for a Secure Network](#step-2-configure-coastseg-for-a-secure-network)


## Step 1: Install Coastseg
When following the examples on this page make sure to replace user first and last name with your first and last name. Also be sure to fill in your user name and email for the github, anaconda and pip.

1. See where `pip.ini` file is located|
<img width="680" alt="pip_config_screenshot" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/58bccb30-b86c-4185-8467-fec58c70ca06">

If none of these files exist make a file C:\Users\username\pip\pip.ini 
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
4. `notepad pip.ini`
- this will open notepad and click yes to create a new file
- make sure you save it as an ini file instead of a text file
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
6. Save the pip.ini
7. Verify the pip.ini file was created successfully by running `DIR`. You should see it listed in directory.



3. Make a `.condarc` file

Example location : `c:\Users\me\.condarc`
```
channels:
  - conda-forge
  - defaults
ssl_verify: C:\Users\ulastname\Documents\DOIRootCA2.cer
solver: libmamba
```

4. Make a `.gitconfig` file
Example location: `c:\Users\me\.gitconfig`
```
[user]
name = <your github username>
email = <your github email>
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
4. Test if pip is configured correctly

Run pip command without ssl warnings, e.g. `pip -v list` or `python -m pip install --upgrade pip`
- If this doesn't work try using the `--cert` flag along with the path to the cert file. This should tell you whether the cert file will let you download files on your network. If this doesn't work it might mean you don't have the correct cert file.
```
pip --cert  C:\\Users\\ulastname\\Documents\\DOIRootCA2.cer -v list

```

5. Install CoastSeg with pip normally.

Now that pip is working on your computer you should be able to follow the rest of the installation instructions in the readme located on coastseg's front page.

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

