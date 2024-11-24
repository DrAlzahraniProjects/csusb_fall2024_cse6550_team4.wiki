### Table of Contents
- [Installation](*installation)
- [Configuration](*configuration)
- [Implementation](*implementation)
- [Usage](*usage)
- [Troubleshooting](*troubleshooting)

### Installation
To install Jupyter in the Dockerfile provided, follow these steps:

1.Make sure to add Jupyter to your `requirements.txt` file so that it gets installed with the other Python packages:
```bash

jupyter
ipykernel
```
<img width="298" alt="image" src="https://github.com/user-attachments/assets/e90b145b-cebc-4d79-84bb-7bee5d8e009f">

Image : Add Jupyter to requirements.txt

2.Check dependencies
Specify the base image for the Docker container in your Dockerfile. Use the lightweight version of Python:

`FROM python:3.11-slim`

Set the working directory:

`WORKDIR /app`

<img width="449" alt="image" src="https://github.com/user-attachments/assets/e89d9a21-abd7-43f0-80f9-006ca255d0ab">

3.Jupyter Installation in Docker
Verify Docker Installation: Before setting up Jupyter in Docker, make sure Docker is installed by running:

`docker --version`

If Docker is not installed, refer to the https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Docker

4.Modify the Dockerfile
To install Jupyter, you need to ensure that it's included in the environment setup

<img width="563" alt="image" src="https://github.com/user-attachments/assets/77b99cad-c937-4161-ae92-68434b228ceb">

<img width="742" alt="image" src="https://github.com/user-attachments/assets/8b82383a-6aeb-4bb1-b928-7b684ebd57fa">


5.Jupyter installation
To install Jupyter, ensure you have Python 3.x installed on machine. You can install Jupyter using pip. Run the following command in your terminal:
```bash
pip install jupyter
```

Prerequisites:

Ensure you have Python 3.6 or later installed: If you don't have pip installed, you can refer to the [official pip installation guide](https://pip.pypa.io/en/stable/installation/).

Install Jupyter to docker by using following commands

```bash
RUN /bin/bash -c "source ~/.bashrc && mamba install -c conda-forge jupyter"
```

<img width="622" alt="image" src="https://github.com/user-attachments/assets/9777a7b2-0641-481b-9206-c564e3637054">


### Configuration
Steps to configure Jupyter in the Dockerfile:

<img width="720" alt="image" src="https://github.com/user-attachments/assets/53aa7467-f9e5-4dc3-a50e-3be5c8d30eb7">


1.Environment activation
```bash
ENV PATH /root/miniconda3/envs/team4_env/bin:$PATH
```
Set the environment path for your Conda environment:

The environment path is set to include team4_env

<img width="695" alt="image" src="https://github.com/user-attachments/assets/7b8f7ba4-5188-40a3-8742-c9dd1388023b">

The activation command is appended to .bashrc to activate the environment
```bash
RUN echo "source activate team4_env" >> ~/.bashrc
```

<img width="629" alt="image" src="https://github.com/user-attachments/assets/f85cc744-82a0-4c03-87d0-5fdccbc97b0f">

2.Jupyter configuration
Create a configuration directory and set configurations:

Create a configuration directory and set configurations:
```bash
RUN mkdir -p /root/.jupyter && \
    echo "c.NotebookApp.allow_root = True" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.ip = '0.0.0.0'" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.port = 6004" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.open_browser = False" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.token = ''" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.password = ''" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.log_level = 'DEBUG'" >> /root/.jupyter/jupyter_notebook_config.py
```
Note: The above commands configure Jupyter Notebook to run without authentication and to listen on all network interfaces.


<img width="636" alt="image" src="https://github.com/user-attachments/assets/ddf8b959-a66b-4fc5-96a9-9152461b2bd4">

Creates a directory at `/root/.jupyter`. The -p option ensures that no error is thrown if the directory already exists, and it will also create any necessary parent directories

This appends a configuration line to the `jupyter_notebook_config.py` file that allows the Jupyter notebook to be run as the root user

<img width="642" alt="image" src="https://github.com/user-attachments/assets/96507a9f-f6c3-4293-b97e-da1bb08cc07b">

### Implementation
#### Jupyter implementation

<img width="692" alt="image" src="https://github.com/user-attachments/assets/be5ff7e5-fe7b-4fdd-aec7-322d2936de73">

1.Installing Jupyter and IPython Kernel

To install Jupyter and `IPython kernel`, add this to Dockerfile:

```bash
RUN /bin/bash -c "source ~/.bashrc && mamba install -c conda-forge jupyter ipykernel"
```

`/bin/bash -c`: Executes the command within a new bash shell.

`source ~/.bashrc`: Loads the user's Bash configuration to ensure that the Conda environment is activated properly

`mamba install -c conda-forge jupyter ipykernel`: Installs both Jupyter Notebook and the IPython kernel (needed to run Python code in Jupyter) from the conda-forge channel. Mamba is used for faster package management

<img width="689" alt="image" src="https://github.com/user-attachments/assets/ab43265b-eac6-42e0-bed2-2b3a2a9811f8">

<img width="598" alt="image" src="https://github.com/user-attachments/assets/432989a4-2fe2-4eaa-8c99-994ebedf7825">


2.Installing the kernel for the environment
```bash
RUN /root/miniconda3/envs/team3_env/bin/python -m ipykernel install --name team4_env --display-name "Python (team4_env)"
/root/miniconda3/envs/team4_env/bin/python: Specifies the Python interpreter from the team3_env Conda environment
```
Expose the necessary ports in Dockerfile:
```bash
EXPOSE 6004
```
Launching Jupyter:
```bash
jupyter notebook
```
Set the default command to run Jupyter:
```bash
CMD ["jupyter", "notebook", "--port=6004", "--no-browser", "--ip=0.0.0.0"]
```
3.Installing Nginx
```bash
RUN apt-get update && apt-get install -y nginx
```
4.
```bash
RUN /bin/bash -c "source ~/.bashrc && mamba install -c conda-forge jupyter" \
   && apt-get update && apt-get install -y nginx
```
This line repeats the installation of Jupyter Notebook using Mamba and updates and installs Nginx again
5.Here’s a snippet to add Jupyter with security and port configuration:
```bash
# Install Jupyter
RUN pip install jupyter

#Set up Jupyter notebook with password and port
COPY jupyter_notebook_config.json /root/.jupyter/jupyter_notebook_config.json
EXPOSE 6004

<img width="713" alt="image" src="https://github.com/user-attachments/assets/a5ce64ef-6b81-46fb-871b-5a5635ac39de">

# Default command to run Jupyter Notebook
CMD ["jupyter", "notebook", "--port=6004", "--no-browser", "--ip=0.0.0.0"]
```

<img width="647" alt="image" src="https://github.com/user-attachments/assets/3e9d6522-a2df-42d1-b592-a5927c52922e">

6.Port mapping: To make Jupyter accessible on a different port outside the container, use Docker’s -p flag
```bash
docker run -d -p 5004:5004 -p 6004:6004 shaik/team4-app
```

<img width="467" alt="image" src="https://github.com/user-attachments/assets/4a39f861-802e-4ea0-8604-780fde0762a2">

7.Using Jupyter in Docker:
Launching the Jupyter Container: Run the Docker container with Jupyter using:
```bash
docker run -d -p 5004:5004 -p 6004:6004 shaik/team3-app
```
### Usage

Usage of Jupyter for the documentation of Swebok chatbot:

Jupyter documentation is a comprehensive guide for the SWEBOK textbook chatbot, providing clear, structured documentation.

The notebook serves as both a development environment and a documentation resource, integrating code, explanatory markdown, and interactive elements to demonstrate the chatbot's workflow.

The documentation is organized into the following sections:

1.Introduction

Purpose: Provides a high-level overview of the chatbot, designed as an educational tool for querying SWEBOK content.

Details: Links to the textbook and highlights the use of Mistral 7B and LangChain libraries for a Retrieval-Augmented Generation (RAG) chatbot.

![IMG-20241124-WA0098 1](https://github.com/user-attachments/assets/0f883ca1-5b1f-499e-89db-3e8410d22d50)


2.Setup

Environment Requirements: Specifies Python version and dependencies.

Library Setup: Details the tools and libraries used, including LangChain modules and embedding models.


![IMG-20241124-WA0094 1](https://github.com/user-attachments/assets/848ba7ea-fd64-48c0-b9c8-3d84e65e6651)


3.Building the Chatbot

Document Loading: Explains how to load SWEBOK documents as the chatbot's corpus using Python scripts.

Embeddings: Outlines the process of generating vector embeddings using Alibaba’s HuggingFace embedding model.

FAISS Vector Store: Details the storage and retrieval system for embedding vectors to enhance query efficiency.

![IMG-20241124-WA0097 1](https://github.com/user-attachments/assets/7bc9b6ff-5488-4ee2-baf0-8fbc56673e0c)



4.Improvement of chatbot with Inference

Helper Functions: Introduces similarity search and response generation methods for efficiently retrieving context-relevant information.

Prompt Engineering: Defines a structured system prompt for the chatbot to guide its behavior and response generation.


![IMG-20241124-WA0091 1](https://github.com/user-attachments/assets/1d3442f1-752f-4a28-bbc5-a8c09e1a208c)


<img width="587" alt="image" src="https://github.com/user-attachments/assets/f694ed99-93f7-4eb3-bb58-e857bfd203d0">

5.Testing the Chatbot

Demonstrates the integration of interactive widgets to test user queries directly within the Jupyter Notebook.

Highlights the ability to refine and debug chatbot interactions interactively. 

![IMG-20241124-WA0080 1](https://github.com/user-attachments/assets/eddb18e3-93ac-4411-b9f4-aa0ffc7435f1)


6.Conclusion

Summarizes the steps taken to develop, test, and enhance the chatbot.

![IMG-20241124-WA0079 1](https://github.com/user-attachments/assets/24253fab-4b3c-480b-8097-d4ae7c3688b6)




## Troubleshooting
#### Common Issues and Troubleshooting Steps

If you encounter issues while using Jupyter, consider the following troubleshooting tips:

1.Jupyter notebook not starting

If Jupyter Notebook fails to start, there are several possible causes. Here are some troubleshooting steps:

Check logs: Review the terminal output when starting the container for any error messages related to Jupyter

Verify CMD: Ensure that the command to start Jupyter Notebook is correctly specified in the Dockerfile

<img width="668" alt="image" src="https://github.com/user-attachments/assets/75bc0da0-43da-44fb-b6d6-06b9b57e0a9d">


2.Unable to access Jupyter in browser

If you cannot access Jupyter Notebook from your browser, try the following steps:

Check port exposure: Ensure that port 6003 is exposed and mapped correctly in your Docker run command

Firewall settings: Ensure that no firewall rules are blocking access to port 6003

IP address: Verify that you are using the correct IP address (or localhost if running locally)

<img width="569" alt="image" src="https://github.com/user-attachments/assets/8451e6a5-0dbb-452a-8cee-b80162c512d2">


<img width="618" alt="image" src="https://github.com/user-attachments/assets/9dea39f7-144a-4e0d-b776-2af160083a5a">


3.Kernel not starting

Check installed kernels: Ensure that the necessary Python kernel is installed in the Conda environment. You can install it using:
```bash
mamba install ipykernel
```

Recreate kernel: If there are issues with the existing kernel, recreate it:

 
<img width="660" alt="image" src="https://github.com/user-attachments/assets/d9ee691c-ef67-472b-bf22-399b8fa090ce">

4.Package installation errors

Requirements file: Ensure the `requirements.txt` file is present and correctly specified. Any missing packages might lead to runtime errors.

Dependency conflicts: Check for any `dependency conflicts` in the installed packages. Consider specifying compatible versions in the `requirements.txt`


<img width="332" alt="image" src="https://github.com/user-attachments/assets/5a45079d-6790-441d-86aa-e58c92854f64">


5.Configuration issues

Jupyter config file: If Jupyter fails to start with the desired configurations, check the generated configuration file at for any misconfiguration.

```bash
/root/.jupyter/jupyter_notebook_config.py
```

<img width="665" alt="image" src="https://github.com/user-attachments/assets/f9a1a9ee-33da-49dc-8920-50298f316fd1">
