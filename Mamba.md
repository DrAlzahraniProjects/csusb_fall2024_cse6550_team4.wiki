## Mamba Documentation
## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

 
## Installation

To set up the project environment using Docker and Mamba, follow these detailed steps

### Step-by-Step Installation
- *Clone the Repository*:
   - Use Git to clone the project repository from your version control system. Replace <repository_url> with the actual URL of your repository.
 ```bash
   git clone <repository_url>
   cd <repository_directory>
 ```

- *Build the Docker Image*:
   - Navigate into the cloned repository directory and use the provided Dockerfile to build the Docker image. This process compiles all necessary dependencies and sets up the environment as defined in the Dockerfile.
 ```bash
   docker build -t my_mamba_project .
 ```  

- *Run the Docker Container*:
   - After successfully building the image, run the container. The command below maps the container's ports to your local machine, allowing you to access the applications running inside the container.
  ``` bash
   docker run -p 5004:5004 -p 6004:6004 my_mamba_project
  ``` 
### Where Mamba is Used

 - Mamba is utilized in the Dockerfile to create a new environment and install dependencies efficiently. The specific commands are
  
 ```bash
  RUN mamba create -n team4_env python=3.11 -y
 ``` 
  This command creates a new conda environment named team4_env with Python version 3.11.
```bash
  RUN mamba install --name team4_env --yes --file requirements.txt && mamba clean --all -f -y
```  
  This command installs the required packages listed in the requirements.txt file into the team4_env environment. The mamba clean command is used to remove unnecessary files after installation to save space.

## Configuration

### Environment Setup

- *Set Environment Variables*:
The Dockerfile includes a section to configure environment variables critical for ensuring the proper functioning of the team4_env Conda environment. These settings ensure that all binaries and tools within the environment are available globally.

  - *PATH:* This variable is explicitly modified to include the path to the team4_env environment, allowing seamless access to the environment’s binaries
```bash
ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```
This ensures that any executable installed in the team4_env Conda environment will be prioritized and can be accessed directly without requiring a fully qualified path.

### Where Mamba is Used

- *Package Installation*:
The mamba package manager, a fast and efficient alternative to conda, is utilized for package management in the Dockerfile. Its primary purpose is to ensure a quick and reliable setup of the environment

```bash
RUN mamba install -c conda-forge mamba -y
```
This command installs Mamba itself using the Conda-Forge channel, which is known for its extensive collection of precompiled, high-quality packages. Once installed, Mamba can be further used to efficiently install other dependencies required for the team4_env environment.

By leveraging Mamba, the Dockerfile benefits from faster dependency resolution and installation, improving the overall build time and reliability of the setup process.

### Listing Installed Packages

- To view the packages installed in your current environment, you can use the command

```bash
mamba list
```
This command will display a list of all installed packages along with their versions and build information.
 
## Implementation

### Step-by-Step Implementation

- *Environment Creation*:

Mamba is used to create a new Conda environment named team4_env, specifying Python version 3.11. This ensures a clean and isolated environment tailored for the project dependencies

```bash
RUN mamba create -n team4_env python=3.11 -y
```
The -y flag is used to automatically confirm the installation, streamlining the Docker build process.

- *Install Packages*

Necessary packages are installed into the team4_env environment from the requirements.txt file using Mamba. This file contains a list of all required dependencies for the project, ensuring consistency and reproducibility

```bash
RUN mamba install --name team4_env --yes --file requirements.txt
```
Mamba ensures efficient dependency resolution and package installation, making it a preferred choice over Conda for this step.

- *Additional Libraries*
Extra libraries are installed directly into the team4_env environment using Mamba. This step allows for the inclusion of libraries that may not be listed in requirements.txt but are essential for the project, such as development tools or runtime utilities

```bash
RUN source activate team4_env && mamba install --yes streamlit jupyter langchain ...
```
Here, source activate team4_env activates the environment to ensure the libraries are installed in the correct context. This command allows adding tools like Streamlit for building interactive web apps, Jupyter for interactive development, and LangChain for advanced workflows. Additional libraries can be added to this command as needed.

### Where Mamba is Used

Mamba is integral to the implementation process and is utilized for managing dependencies efficiently. Its usage is highlighted in several key steps

### Environment Creation

```bash
RUN mamba create -n team4_env python=3.11 -y
```
This creates a lightweight, isolated environment with the specified Python version.

### Dependency Installation
```bash
RUN mamba install --name team4_env --yes --file requirements.txt
```
Here, Mamba reads the dependencies from requirements.txt and installs them with optimized speed and reliability.

### Adding Additional Libraries

```bash
RUN source activate team4_env && mamba install --yes streamlit jupyter langchain ...
```
Mamba’s speed and robustness reduce installation time, ensuring the additional tools are installed seamlessly.

By leveraging Mamba, the implementation process benefits from significant time savings during the Docker build, while maintaining a reproducible and consistent environment.

## Usage

### Running the Application

- *Using Mamba to Manage Dependencies*:

Mamba plays a crucial role in managing dependencies efficiently during development and runtime. If new packages are required after the environment is set up, you can quickly install them using Mamba. For example, to install a package

```bash
mamba install <package_name>
```
This command ensures faster dependency resolution and installation compared to traditional Conda methods. Additionally, Mamba handles complex dependency trees, reducing the chances of conflicts.
Developers can use this command to customize the environment or add tools dynamically during development without altering the core setup.

- *Activating the Environment*:
Before running the application, activate the team4_env environment where all the required dependencies are installed

```bash
source activate team4_env
```
This ensures that the application uses the correct environment and dependencies, avoiding potential compatibility issues.

- *Launching the Application*:

Once the environment is activated, navigate to the application directory and launch it using the appropriate command. For example, to start a Streamlit application

```bash
streamlit run app.py
```
This launches the app in your default browser, allowing you to interact with it seamlessly.

- *Updating Dependencies*:

To update existing packages to their latest versions, use the Mamba update command

```bash
mamba update <package_name>
```
This keeps your environment up to date while maintaining compatibility and resolving dependencies efficiently.

- *Exporting the Environment*:

If you need to share the environment with others, you can export it using the following command

```bash
mamba env export > environment.yml
```
This creates a YAML file that can be used to recreate the environment on another machine, ensuring consistency across development setups.

### Where Mamba is Used

Mamba is employed extensively in managing and maintaining the application’s environment and dependencies. It provides a streamlined experience in multiple scenarios

- *Installing New Packages*:

```bash
mamba install <package_name>
```

Quickly add new libraries or tools required during development or testing.

- *Updating Packages*:

```bash
mamba update <package_name>
```

Ensures the environment remains up to date with minimal overhead.

- *Dependency Resolution*:

Mamba handles the resolution and installation of dependencies far more efficiently than Conda, saving time and avoiding common conflicts.

By leveraging Mamba’s speed and reliability, the development workflow becomes smoother, ensuring developers can focus on building and deploying the application without unnecessary delays.

## Usage

### Running the Application

- *Activate the Environment*:

Before running the application, ensure the team4_env environment is activated. Use the following command inside the Docker container

```bash
source activate team4_env
```
This ensures all necessary dependencies are correctly loaded.

- *Navigate to the Application Directory*:

Change to the directory containing the project files or the application entry point. For example

```bash
cd /path/to/your/application
```

-  *Launch the Application*:

Use a command tailored to the project’s main application. For example:

- *To run a Streamlit application*:

```bash
streamlit run app.py
```

This will launch the app in your default browser, accessible at the URL displayed in the terminal (e.g., http://localhost:8501).

- *To start a Jupyter Notebook*:
```bash
jupyter notebook
```
This starts the Jupyter server, displaying a link to access notebooks in your browser.

- *Add or Update Packages Dynamically*:

If you need to install additional dependencies during development or testing, use

```bash
mamba install <package_name>
```
For example, to add Matplotlib:

``bash
mamba install matplotlib
```
Mamba ensures that dependency resolution is quick and avoids conflicts.

- *Test the Environment*:

To confirm that everything is set up correctly, you can test the installation by running

```bash
python -c "import <package_name>"
```
For instance:

```bash
python -c "import streamlit; print('Streamlit is installed and working!')"
```
Exporting the Environment

To share the environment with teammates or set it up on another machine:

```bash
mamba env export > environment.yml
```

This creates a YAML file that can be used to replicate the environment

```bash
mamba env create -f environment.yml
```
Automating Usage with a Script

For ease of use, you can automate these steps by adding a script (run.sh) to your project:
```bash
#!/bin/bash
source activate team4_env
cd /path/to/your/application
streamlit run app.py
```

Make it executable:

```bash
chmod +x run.sh
```
Now, you can simply run the script:
```bash
./run.sh
```

## Troubleshooting

- *Common Issues*:

Package Installation Errors

 - *If package installation fails, the first step is to verify that the requirements.txt file is properly formatted. Each package should be listed on a new line, and specific versions (if required) should be indicated in the format

```bash
package_name==version
```

- Validate the package names against the Conda-Forge repository to ensure they are available and spelled correctly. If a package is unavailable, consider adding another reliable channel or checking the official documentation for installation instructions.

- In case of version conflicts, try running

```bash
mamba install <conflicting_package> --update-deps
```
This command updates dependencies to resolve conflicts while ensuring compatibility with the existing setup.

- *Environment Activation Issues*:

 - If activating the team4_env environment fails, confirm that the environment was created successfully during the Docker build process. Check the Docker logs for any errors during the mamba create step.

 - To prevent activation issues, ensure that the environment is correctly sourced by including the following line in the Dockerfile

```bash
RUN echo "source activate team4_env" >> ~/.bashrc
```
This appends the activation command to the .bashrc file, ensuring the environment is activated by default in new terminal sessions.

 - For immediate troubleshooting, you can manually activate the environment within a running container using

```bash
source activate team4_env
```

- *Performance Issues with Package Installation*:
If Mamba installation appears slow or hangs, consider clearing the Conda cache or forcing a fresh update of the package manager

```bash
mamba clean --all
mamba update mamba
```
Cleaning the cache ensures that outdated or corrupt package metadata does not interfere with installations.

- *Missing Binary Errors*:

If binaries installed via Mamba are not recognized (e.g., streamlit not found), confirm that the PATH environment variable is correctly updated to include the environment binaries. This should already be handled by the following line in the Dockerfile

```bash
ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```

If the issue persists, check the actual PATH value during runtime

```bash
echo $PATH
```
### Where Mamba is Used

Mamba plays a pivotal role in minimizing errors and enhancing efficiency during dependency management. It is specifically utilized for

 - *Efficient Package Installation*:

Compared to Conda, Mamba’s faster dependency resolution reduces the likelihood of installation errors. For example

```bash
mamba install <package_name>
```
This command handles complex dependency trees efficiently, avoiding conflicts and installation failures.

 - *Managing Dependencies During Troubleshooting*:

Mamba commands like mamba clean, mamba update, and mamba install are essential tools for resolving issues related to package compatibility, corrupted cache, or outdated dependencies.

By using Mamba, the overall troubleshooting process becomes smoother, as the package manager is designed to handle complex scenarios more effectively than traditional tools like Conda. This ensures the development environment remains robust and reliable.

### Best Practices
- *Separate Environments by Project:* Avoid conflicts by creating a unique environment for each project.
- *Export Dependencies:* Use mamba list --explicit > requirements.txt for reproducibility.
- *Update Regularly:* Run mamba update --all periodically to keep packages secure.
- *Minimize Base Modifications:* Work within environments to avoid cluttering the base setup