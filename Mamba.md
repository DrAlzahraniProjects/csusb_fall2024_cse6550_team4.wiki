## Mamba Documentation
## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

 
## Installation

### Standalone Installation

To install Mamba as a standalone tool, follow these steps:
1. Download and Install Mamba:
   - For users on Linux or macOS, you can use the following command to install Mamba:

```bash
FROM curl -L https://github.com/mamba-org/mamba/releases/download/0.25.0/micromamba-linux-$(uname -m).sh | bash
```

For Windows users, you can download the executable from the Mamba releases page:
```bash
FROM https://github.com/conda-forge/miniforge#mambaforge
```

Download the Mambaforge installer for Windows from the [official Miniforge GitHub repository](https://github.com/conda-forge/miniforge#mambaforge).

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-github-readme-download-windows-installer.png)

Run the installer executable.

You might get a popup from Microsoft Defender SmartScreen like the one below, saying it prevented an unrecognized app from starting. If so, click More info.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/microsoft-defender-smartscreen-popup-click-more-info.png)


Then click the “Run anyway” button.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/microsoft-defender-smartscreen-popup-click-run-anyway.png)


Follow the on-screen instructions in the setup window.

Click the Next > button in the setup window.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-page-1.png)


Click the I Agree button to accept the license agreement.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-page-2.png)


Select Just Me for the installation type and click the Next > button.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-page-3.png)


Stick with the default install location and click the Next > button.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-page-4.png)


Check the box to clear the package cache upon completion under installation options and click the Install button to start the installation process.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-page-5.png)


Wait for the installation process to complete, then click the Next > button.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-installation-complete.png)


Finally, click the Finish button to close the setup window.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-windows-installer-window-finish-setup.png)


2. Add to PATH:
   After installation, ensure that the directory containing the Mamba executable is added to your system's PATH environment variable. This allows you to run Mamba commands directly from the terminal.

- ##### Access the Miniforge Prompt
On Windows, we use Mamba through the Miniforge Prompt. It is a dedicated command-line interface for interacting with conda environments.

Type “Miniforge Prompt” into the Windows search bar and click Open.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/windows-search-miniforge-prompt.png)

A new command prompt will open at the location of your Windows user folder.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/miniforge-prompt-new.png)

Alternatively, you can activate the Miniforge Prompt from any regular command prompt with the following command:

```bash
%USERPROFILE%\mambaforge\Scripts\activate
```

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/command-prompt-activate-miniforge-prompt.png)

The text in front of the current directory path indicates the name of the current conda environment.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/miniforge-prompt-new-highlight-env-name.png)

We can get a list of the available conda environments and their locations using the following command:
```bash
mamba env list
```
![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mamba-env-list.png)

The only one listed is “base.” If we go to the associated directory path in File Explorer, we’ll see the contents for the Mambaforge installation. Mambaforge will store any conda environments we create in the “envs” folder.

![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mambaforge-env-location.png)

## Configuration

### Listing Installed Packages

- To view the packages installed in your current environment, you can use the command:
```bash
mamba list
```
This command will display a list of all installed packages along with their versions and build information.

  

## Implementation

### Creating a New Environment

- To create a new environment with Mamba, use the following command:
   -We can create new Python environments using the mamba create command. The following command will create one called pytorch-env with Python 
      3.10:

```bash  
mamba create --name "pytorch-env" python=3.10
```
![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mamba-create-env-command.png)

- Replace myenv with your desired environment name, and adjust the Python version as needed. This command initializes a new environment with the specified Python version.
  

### Activating an Environment

- To activate the newly created environment, run:

 ```bash  
mamba activate myenv
``` 
- When an environment is activated, all Mamba commands will apply to that environment.

### Listing Environments

- To view all the environments you have created, use:

```bash  
mamba env list
```  

This command will list all existing environments along with their paths.

### Removing an Environment

- If you need to delete an environment, you can do so with:
  
 ``` bash 
mamba env remove -n myenv
```

- This command will completely remove the specified environment and all its packages.

## Usage

#### Usage of packages in this environment.

### Installing Packages

- To install a package in your current environment, use:

```bash
mamba install package_name
```
![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mamba-create-env-command-confirm-changes.png)

### Updating Packages

- To update a package to its latest version, you can use:

```bash
mamba update package_name
```

For example, to update NumPy, run:

```bash
mamba update numpy
```

### Removing Packages

- To remove a package from your environment, use:

```bash
mamba remove package_name
```
![image](https://christianjmills.com/posts/mamba-getting-started-tutorial-windows/images/mamba-env-created.png)

This command will uninstall the specified package.

## Troubleshooting

If you encounter issues while using Mamba, consider the following troubleshooting steps:

- Check Network Connectivity: Ensure you have a stable internet connection, as Mamba requires access to package repositories.
- Update Mamba: If you experience slow performance or errors, try updating Mamba to the latest version:
```bash
  mamba update mamba
```

- Clear Cache: If you suspect caching issues, you can clear the cache with:

```bash
  mamba clean --all
```

### Best Practices
- *Separate Environments by Project:* Avoid conflicts by creating a unique environment for each project.
- *Export Dependencies:* Use mamba list --explicit > requirements.txt for reproducibility.
- *Update Regularly:* Run mamba update --all periodically to keep packages secure.
- *Minimize Base Modifications:* Work within environments to avoid cluttering the base setup