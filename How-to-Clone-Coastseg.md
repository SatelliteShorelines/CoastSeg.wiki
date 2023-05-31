In order to use CoastSeg properly you will need to clone a copy of it on your machine.

# Basic Git Clone Steps

Follow these steps to clone the git repository:

1. **Open your terminal**

2. **Navigate to the directory where you want to clone the repository**

    ```bash
    cd /path/to/your/directory
    ```

3. **Run the `git clone` command with the `--depth` flag set to `1`**.<br>
   This command will create a local copy of the repository with only the latest commit in the history.
    ```bash
    git clone --depth 1 https://github.com/Doodleverse/CoastSeg.git
    ```

> **Note**: Cloning a repository with `--depth 1` fetches only the latest commit for each branch. Therefore, you won't be able to see the entire commit history. However, this can save time and disk space when you are only interested in the current state of a repository.

# Pulling the Latest Version of `coastseg` Repository

In order to pull the latest version of `coastseg` from the remote repository, you need to have git installed and be connected to the internet.

Follow these steps to pull the latest version:

1. **Open your terminal**

2. **Navigate to your local `coastseg` directory**

    ```bash
    cd /path/to/your/coastseg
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


## Advanced Git Clone Steps (Coming soon)