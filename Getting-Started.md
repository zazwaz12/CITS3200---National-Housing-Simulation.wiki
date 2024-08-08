Please ensure you have the following 

# Contents
1. [Poetry/Devbox](#Topic1)
2. [Data Sync](#Topic2)

# Poetry/Devbox

You can install project dependencies using either `poetry` or `devbox`.

### Poetry

[Poetry](https://python-poetry.org/) is a Python dependency manager that also manages dependency configurations. Install it following the [official guide](https://python-poetry.org/docs/#installing-with-the-official-installer).

```bash
poetry shell     # Activate the virtual environment
poetry install   # Install the dependencies from pyproject.toml
```

### Devbox

[Devbox](https://github.com/jetify-com/devbox) is used to create development shells where the dependencies are declared in `devbox.json` file. It can manage non-Python dependencies which will only be accessible in the shell (i.e. not installed globally). It is internally powered by Nix where the list of Nix packages can be found at [Nixhub.io](https://www.nixhub.io/).

First, install [Devbox](https://www.jetify.com/devbox/docs/installing_devbox/). Then, from the top-most directory of the project, run


```bash
devbox shell  # activate the dev shell
```

# Data Sync

For this project, the data will be hosted in a centralised platform (shared file between members hosted in SharePoint) to prevent risk of data loss and to maintain the integrity of the data so that each member is able to reference as one source of truth, while encouraging testing and the associated errors.

You can either use `syncdata.py` or `devbox`.

### Using a Sync Script

If you have a shortcut to OneDrive on your filesystem (e.g. you are using Windows or MacOS), you can use the `syncdata.py` script.

The syncing process is done as shown below: 

For Windows

```bash
PS C:\Users\61420\Desktop\CITS3200---National-Housing-Simulation> python syncdata.py # Path to where your Git Repo is located on your device

Please enter your Windows username: 61420

Please enter your OneDrive name (e.g., OneDrive - UWA): Onedrive - UWA
```

For MacOS

```bash
cd /Users/61420/Desktop/CITS3200---National-Housing-Simulation # Path to where your Git Repo is located on your device

python syncdata.py 

Please enter your Windows username: 61420

Please enter your OneDrive name (e.g., OneDrive - UWA): Onedrive - UWA
```


Ensure the syncscript works for your workflow, it will NOT be tracked for updates and contained in the “.gitignore”

The Sharepoint files will then be loaded to the local copy, which took 40 minutes for 3.4GB of input data.

### Using `devbox`

This approach installs `rclone` to mount the remote file system to `./DataFiles`. You will need to set up the remote file system using `rclone config`. See the [rclone tutorial for onedrive](https://rclone.org/onedrive/). When prompted for a name, you can enter anything you like.
