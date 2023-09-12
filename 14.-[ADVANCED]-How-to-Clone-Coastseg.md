In order to use CoastSeg properly you will need to clone a copy of it on your machine.

# Basic Git Clone Steps

Follow these steps to clone the git repository:

1. **Open your terminal**

2. **Navigate to the directory where you want to clone the repository**

    ```bash
    cd /path/to/your/directory
    ```

3. **Run the `git clone` command with the `--depth` flag set to `1`**.<br>
   This command will create a local copy of the repository with only the latest commit in the history. The code will be downloaded into a subdirectory named 'CoastSeg' in the directory you selected in step 2.
    ```bash
    git clone --depth 1 https://github.com/Doodleverse/CoastSeg.git
    ```

> **Note**: Cloning a repository with `--depth 1` fetches only the latest commit for each branch. Therefore, you won't be able to see the entire commit history. However, this can save time and disk space when you are only interested in the current state of a repository.

4. **Change to the 'CoastSeg' directory**

    ```bash
    cd CoastSeg
    ```

 You're done! You now have coastseg on your computer.

# Pulling the Latest Version of `coastseg` Repository

In order to pull the latest version of `coastseg` from the remote repository, you need to have git installed and be connected to the internet.

Follow these steps to pull the latest version:

1. **Open your terminal**

2. **Navigate to your local 'CoastSeg' directory**

    ```bash
    cd /path/to/your/CoastSeg
    ```

3. **Ensure you're on the correct branch (usually `main`)**

    ```bash
    git checkout main
    ```

    > Replace `main` with the branch name you want to update if it's different. Most of the time you will want to use the `main` branch because that is the most stable version of CoastSeg

4. **Pull the latest version from the remote repository**

    ```bash
    git pull origin main
    ```

    > Again, replace `main` with the branch name you're updating if it's different.

This will update your local copy of `coastseg` with the latest changes from the remote repository.

> **Note:** If you have made local changes that you haven't committed yet, `git pull` may result in a merge conflict. To avoid this, commit your changes before running `git pull`, or stash your changes with `git stash` and then apply them again after the pull with `git stash pop`.


# Additional Steps for certain Windows 10 Users

The following steps are additional guidelines specific to certain Windows 10 users.

> **Note:** SSL certificates are stored in `C:\SoftwareSupport`. The files are `cacert_usgs.pem` and `DOIRootCA2.cer`.

## Step 1: 

Update GitBash's configuration to point to the SSL certificate. The `.gitconfig` file is usually found at `C:\Users\user_name/.gitconfig`.

```bash
git config --global http.sslCAInfo C:\SoftwareSupport\DOIRootCA2.cer
```
> By running this command, you are instructing Git to use the specified SSL CA file (DOIRootCA2.cer) for HTTPS connections, which can be helpful if you are working in an environment that requires a specific CA certificate for secure communication with remote Git repositories.
## Step 2: 

Clone the CoastSeg repository. Run the following command:
```bash
git clone --depth 1 https://github.com/Doodleverse/CoastSeg 

```
Should look something like:
```
[user]
name = firstname Lastname
email = flastname@youremail.gov
[core]
autocrlf = true
[credential "helperselector"]
selected = <no helper>
[http]
sslCAInfo = C:\SoftwareSupport\DOIRootCA2.cer
```
## Step 3: 
Install 64-bit MiniConda with Python 3.10 from [here](https://docs.conda.io/en/latest/miniconda.html).
## Step 4: 
Edit the pip.ini file located at C:\ProgramData\pip/pip.ini to include:
```bash
[global] 
cert = C:\SoftwareSupport\DOIRootCA2.cer

```
## Step 5:
Edit the .condarc file located at C:\ProgramData\Anaconda3/.condarc to include:
```bash
ssl_verify: C:\SoftwareSupport\DOIRootCA2.cer
```
## Step 6:
For additional SSL configuration, refer to this [Stack Overflow post](https://stackoverflow.com/questions/50125472/issues-with-installing-python-libraries-on-windows-condahttperror-http-000-co).

Copy these files from `C:\ProgramData\Anaconda3\Library\bin` to `C:\ProgramData\Anaconda3\DLLs`:

1. `libcrypto-1_1-x64.dll`
2. `libssl-1_1-x64.dll`

## Encountering Errors
If you are getting a SSL cert error similar to
```
fatal: unable to access '[https://github.com/Doodleverse/CoastSeg.git/':](https://github.com/Doodleverse/CoastSeg.git/%27:) SSL certificate problem: unable to get local issuer certificate
```
The solution is to copy the cert into `C:/SoftwareSupport `
Check out this [Stackoverflow post](https://stackoverflow.com/questions/33699577/conda-update-fails-with-ssl-error-certificate-verify-failed)
