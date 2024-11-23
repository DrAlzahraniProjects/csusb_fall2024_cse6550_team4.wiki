## Mamba Documentation
## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

 
## Installation

### seclecting Base Image

The Dockerfile begins by specifying the base image, which acts as the foundation for your containerized environment. In this case, the base image is continuumio/miniconda3, which provides an efficient environment for managing packages and environments.

```bash
FROM continuumio/miniconda3
```
![Screenshot 2024-11-21 212148](https://github.com/user-attachments/assets/30f49d43-191e-4605-a192-8a0a999f65c3)

### System Dependencies
After specifying the base image, the Dockerfile installs necessary system dependencies. These dependencies are essential for the installation and operation of Mamba and other required software.

```bash
RUN apt-get update && apt-get install -y wget && apt-get clean
```
![image](https://github.com/user-attachments/assets/77600142-c6f2-4a82-9c6d-87511c5737a6)

### Update conda and install mamba

Mamba is installed by first updating Conda and then using it to install Mamba from the Conda-Forge channel.

```bash
Update conda to ensure the latest version:
RUN conda update -n base conda -y
```
![image](https://github.com/user-attachments/assets/c5cf6152-484f-4575-816b-70aa57442de7)

```bash
Install Mamba using Conda (Mamba is faster than Conda)
RUN conda install -c conda-forge mamba -y
```
![image](https://github.com/user-attachments/assets/62e24ad9-994a-4f91-96d9-4dc68e85b787)


### Creating the Environment
A new conda environment named team4_env is created with Python 3.11, isolating the project’s dependencies.

```bash
RUN mamba create -n team4_env python=3.11 -y
ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```

### Final Setup
The Dockerfile also sets up the environment by activating the conda environment and installing additional dependencies specified in requirements.txt.
```bash
COPY requirements.txt /app/requirements.txt
RUN mamba install --name team4_env --yes --file requirements.txt && mamba clean --all -f -y
```
![image](https://github.com/user-attachments/assets/2bbd5190-52fd-4596-8e04-c3e70a210d7f)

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
![image](https://github.com/user-attachments/assets/c2377d07-deb1-498d-8c61-bae13b8bebec)
  This command creates a new conda environment named team4_env with Python version 3.11.
```bash
  RUN mamba install --name team4_env --yes --file requirements.txt && mamba clean --all -f -y
```  
![image](https://github.com/user-attachments/assets/a1762884-db81-4fed-ab5a-77decfd70247)
  This command installs the required packages listed in the requirements.txt file into the team4_env environment. The mamba clean command is used to remove unnecessary files after installation to save space.

## Configuration

### Environment Setup

- *Set Environment Variables*:
The Dockerfile includes a section to configure environment variables critical for ensuring the proper functioning of the team4_env Conda environment. These settings ensure that all binaries and tools within the environment are available globally.

  - *PATH:* This variable is explicitly modified to include the path to the team4_env environment, allowing seamless access to the environment’s binaries
```bash
ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```
![image](https://github.com/user-attachments/assets/13cc9c7f-42c3-4578-be7c-46a8e6826ddd)
This ensures that any executable installed in the team4_env Conda environment will be prioritized and can be accessed directly without requiring a fully qualified path.

### Package Installation
The mamba package manager, a fast and efficient alternative to conda, is utilized for package management in the Dockerfile. Its primary purpose is to ensure a quick and reliable setup of the environment

```bash
RUN mamba install -c conda-forge mamba -y
```
![image](https://github.com/user-attachments/assets/92edd924-158a-4d9d-aa06-94bc2c78d348)

This command installs Mamba itself using the Conda-Forge channel, which is known for its extensive collection of precompiled, high-quality packages. Once installed, Mamba can be further used to efficiently install other dependencies required for the team4_env environment.

### Adding Channels

Configure Conda to use the conda-forge and default channels for package installation:
```bash
RUN conda config --add channels defaults 
```
![image](https://github.com/user-attachments/assets/49e5751a-bfd8-43df-ba67-d5daa3d7e3b8)

```bash 
RUN conda config --add channels conda-forge
```
![image](https://github.com/user-attachments/assets/06456b67-8017-4e0c-9312-60abc1505b06)

By leveraging Mamba, the Dockerfile benefits from faster dependency resolution and installation, improving the overall build time and reliability of the setup process.

### Listing Installed Packages

- To view the packages installed in your current environment, you can use the command

```bash
mamba list
```
This command will display a list of all installed packages along with their versions and build information.

### Environment Activation

Ensure the environment is automatically activated in every new shell session:
```bash
RUN echo "source activate team4_env" >> ~/.bashrc
```
![image](https://github.com/user-attachments/assets/53e5dd43-68b2-4425-b355-eb3d5406dcd8)
 
## Implementation

### Step-by-Step Implementation

- *Environment Creation*:

Mamba is used to create a new Conda environment named team4_env, specifying Python version 3.11. This ensures a clean and isolated environment tailored for the project dependencies

```bash
RUN mamba create -n team4_env python=3.11 -y
```

### Install Packages

Necessary packages are installed into the team4_env environment from the requirements.txt file using Mamba. This file contains a list of all required dependencies for the project, ensuring consistency and reproducibility

```bash
RUN mamba install --name team4_env --yes --file requirements.txt
```
![image](https://github.com/user-attachments/assets/69a78bcf-ff04-4a52-8761-c5f223161da7)

Mamba ensures efficient dependency resolution and package installation, making it a preferred choice over Conda for this step.

### Additional Libraries
Extra libraries are installed directly into the team4_env environment using Mamba. This step allows for the inclusion of libraries that may not be listed in requirements.txt but are essential for the project, such as development tools or runtime utilities

```bash
RUN source activate team4_env && mamba install --yes streamlit jupyter langchain ...
```
![image](https://github.com/user-attachments/assets/38c305b2-dbd2-47b7-9fa9-d993813a5270)
Here, source activate team4_env activates the environment to ensure the libraries are installed in the correct context. This command allows adding tools like Streamlit for building interactive web apps, Jupyter for interactive development, and LangChain for advanced workflows. Additional libraries can be added to this command as needed.

### Where Mamba is Used

Mamba is integral to the implementation process and is utilized for managing dependencies efficiently. Its usage is highlighted in several key steps

- *Environment Creation*:

```bash
RUN mamba create -n team4_env python=3.11 -y
```
![image](https://github.com/user-attachments/assets/c2377d07-deb1-498d-8c61-bae13b8bebec)
This creates a lightweight, isolated environment with the specified Python version.

- *Dependency Installation*:
```bash
RUN mamba install --name team4_env --yes --file requirements.txt
```
![image](https://github.com/user-attachments/assets/6f26cde4-e0d0-4189-a8ad-5988e01fa894)
Here, Mamba reads the dependencies from requirements.txt and installs them with optimized speed and reliability.

- *Adding Additional Libraries*

```bash
RUN source activate team4_env && mamba install --yes streamlit jupyter langchain ...
```
![image](https://github.com/user-attachments/assets/38c305b2-dbd2-47b7-9fa9-d993813a5270)
Mamba’s speed and robustness reduce installation time, ensuring the additional tools are installed seamlessly.

- *System Dependencies*:
Install required system libraries, like build-essential for compatibility:
```bash
RUN apt-get update && apt-get install -y build-essential cmake
```
![image](https://github.com/user-attachments/assets/2fdc0784-026e-4616-84c4-8f6be28a7971)

By leveraging Mamba, the implementation process benefits from significant time savings during the Docker build, while maintaining a reproducible and consistent environment.


## Usage

### Running the Application

- *Activate the Environment*:

Before running the application, ensure the team4_env environment is activated. Use the following command inside the Docker container

```bash
source activate team4_env
```
![image](https://github.com/user-attachments/assets/539c138f-f4e6-4750-985f-59b15e0623e3)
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
![image](https://github.com/user-attachments/assets/afeeedb8-23d2-4d94-bce7-7e47912db87c)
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
![image](https://github.com/user-attachments/assets/e147ae2d-c700-47fc-b0c6-0430ca34494f)
For example, to add Matplotlib:

```bash
 mamba install matplotlib
```
![image](https://github.com/user-attachments/assets/12dde2c5-24ed-42d6-bbe5-80d93f4d9e0e)
Mamba ensures that dependency resolution is quick and avoids conflicts.

- *Test the Environment*:

To confirm that everything is set up correctly, you can test the installation by running

```bash
python -c "import <package_name>"
```
![image](https://github.com/user-attachments/assets/f455d881-35f4-4098-ae88-956a24d68292)
For instance:

```bash
python -c "import streamlit; print('Streamlit is installed and working!')"
```
![image](https://github.com/user-attachments/assets/81344a85-f45e-4675-a601-e243a860b291)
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

### Package Installation Errors

 - If package installation fails, the first step is to verify that the requirements.txt file is properly formatted. Each package should be listed on a new line, and specific versions (if required) should be indicated in the format

```bash
package_name==version
```
![image](https://github.com/user-attachments/assets/175fce5a-9933-45a4-883d-09d274b638b3)

### Error during installation

- Validate the package names against the Conda-Forge repository to ensure they are available and spelled correctly. If a package is unavailable, consider adding another reliable channel or checking the official documentation for installation instructions.

- In case of version conflicts, try running

```bash
mamba install <conflicting_package> --update-deps
```
![image](https://github.com/user-attachments/assets/457d885d-9455-433c-8807-5200b2c73674)
This command updates dependencies to resolve conflicts while ensuring compatibility with the existing setup.

### Environment Activation Issues

 - If activating the team4_env environment fails, confirm that the environment was created successfully during the Docker build process. Check the Docker logs for any errors during the mamba create step.

 - To prevent activation issues, ensure that the environment is correctly sourced by including the following line in the Dockerfile

```bash
RUN echo "source activate team4_env" >> ~/.bashrc
```
![image](https://github.com/user-attachments/assets/aa318b2b-a862-490a-b37a-bc0e13dda6b4)
This appends the activation command to the .bashrc file, ensuring the environment is activated by default in new terminal sessions.

 - For immediate troubleshooting, you can manually activate the environment within a running container using

```bash
source activate team4_env
```

 ### Performance Issues with Package Installation
If Mamba installation appears slow or hangs, consider clearing the Conda cache or forcing a fresh update of the package manager

```bash
mamba clean --all
```
![image](https://github.com/user-attachments/assets/345ee99b-1962-4b64-b3d5-27491fe61f65)
```bash
mamba update mamba
```
![image](https://github.com/user-attachments/assets/b6b48417-17ea-4337-a2f8-3098271dbbbf)
Cleaning the cache ensures that outdated or corrupt package metadata does not interfere with installations.

### Missing Binary Errors

If binaries installed via Mamba are not recognized (e.g., streamlit not found), confirm that the PATH environment variable is correctly updated to include the environment binaries. This should already be handled by the following line in the Dockerfile

```bash
ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```
![image](https://github.com/user-attachments/assets/5034c688-3c67-4cc3-aa5e-36ebd3ecedd0)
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

### Best practices
- *Separate Environments by Project:* Avoid conflicts by creating a unique environment for each project.
- *Export Dependencies:* Use mamba list --explicit > requirements.txt for reproducibility.
- *Update Regularly:* Run mamba update --all periodically to keep packages secure.
- *Minimize Base Modifications:* Work within environments to avoid cluttering the base setup