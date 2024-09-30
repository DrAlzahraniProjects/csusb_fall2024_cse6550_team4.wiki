# Dockerfile Documentation for Miniconda, NGINX, Streamlit, and Jupyter
## Table of Contents

  

1. [Installation](#installation)

2. [Configuration](#configuration)

3. [Implementation](#implementation)

4. [Usage](#usage)

5. [Troubleshooting](#troubleshooting)

  

# Installation

### Base Image

We start by using **Miniconda3** as the base image, avoiding the need to install Conda manually.

```bash
FROM continuumio/miniconda3
```



### Installing System Dependencies

We install **wget** and any required system dependencies for the application.
```bash
RUN apt-get update && apt-get install -y wget && apt-get clean

```

  


### Updating Conda and Installing Mamba

  

To ensure the latest Conda version is used, we update Conda and install Mamba through Conda.

```bash  

RUN conda update -n base conda -y

RUN conda install -c conda-forge mamba -y
```

# Configuration

  

### Create and Activate a New Python Environment

  

Using Mamba, we create a new environment (`team4_env`) with **Python 3.11** and add it to the system PATH.

  
 ``` bash 

RUN mamba create -n team4_env python=3.11 -y

ENV PATH="/opt/conda/envs/team4_env/bin:$PATH"
```

  

To ensure the environment is activated upon running the container:

 ```bash 

SHELL ["/bin/bash", "-c"]

RUN echo "source activate team4_env" >> ~/.bashrc
```

  

### Install Python Packages

  

We copy the `requirements.txt` file to the container and install all dependencies listed in the file using Mamba.

  
```bash

COPY requirements.txt /app/requirements.txt

RUN source activate team4_env && mamba install --yes --file /app/requirements.txt && mamba clean --all -f -y
```

  

### Install Jupyter and Configure Kernel

  

Jupyter Notebook and a corresponding kernel for the new environment are installed and set up.

  
 ```bash

RUN source activate team4_env && mamba install -c conda-forge jupyter ipykernel -y

RUN /opt/conda/envs/team4_env/bin/python -m ipykernel install --name team4_env --display-name "Python (team4_env)"
```

  

----------

  

# Implementation

  

### NGINX Setup

  

We install **NGINX** and configure it by copying the `nginx.conf` file into the container.

  
  ```bash

RUN apt-get update && apt-get install -y nginx && apt-get clean

COPY nginx.conf /etc/nginx/nginx.conf
```

  

### Exposing Ports

  

We expose the necessary ports for **NGINX**, **Streamlit**, and **Jupyter Notebook**.

  
  ```bash

EXPOSE 84

EXPOSE 5004

EXPOSE 6004
```

  

----------

  

# Usage

  

### Running the Application

  

The following commands will run **NGINX**, **Streamlit**, and **Jupyter Notebook** simultaneously:

  
  ```bash

CMD service nginx start && \

streamlit run app.py --server.port=5004 & \

jupyter notebook --ip=0.0.0.0 --port=6004 --no-browser --allow-root
```

  

**NGINX** runs on port 84, **Streamlit** on port 5004, and **Jupyter Notebook** on port 6004. Access each service via the corresponding port.

  

----------

  

# Troubleshooting

  

### NGINX Not Starting

  

Ensure that the NGINX configuration file (`nginx.conf`) is properly set up and correctly copied to the container.

  

Check NGINX logs inside the container:

  ```bash
  

docker exec -it <container_name> tail -f /var/log/nginx/error.log
```

  

### Jupyter or Streamlit Not Loading

  

Verify that the correct ports (5004 for Streamlit, 6004 for Jupyter) are exposed and available.

  

Ensure the Python environment is activated by confirming the environment PATH:

  ```bash
  

docker exec -it <container_name> echo $PATH
```

  

If packages are missing, verify that `requirements.txt` contains all necessary dependencies and was properly installed during the build