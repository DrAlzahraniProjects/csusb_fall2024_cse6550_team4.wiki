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
<img width="391" alt="image" src="https://github.com/user-attachments/assets/78c2212a-3e39-4e25-af5a-f635d71ce828">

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

1.Environment activation
```bash
ENV PATH /root/miniconda3/envs/team3_env/bin:$PATH
```
Set the environment path for your Conda environment:

The environment path is set to include team3_env

The activation command is appended to .bashrc to activate the environment
```bash
RUN echo "source activate team3_env" >> ~/.bashrc
```

<img width="629" alt="image" src="https://github.com/user-attachments/assets/f85cc744-82a0-4c03-87d0-5fdccbc97b0f">

2.Jupyter configuration
Create a configuration directory and set configurations:

Create a configuration directory and set configurations:
```bash
RUN mkdir -p /root/.jupyter && \
    echo "c.NotebookApp.allow_root = True" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.ip = '0.0.0.0'" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.port = 6003" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.open_browser = False" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.token = ''" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.password = ''" >> /root/.jupyter/jupyter_notebook_config.py && \
    echo "c.NotebookApp.log_level = 'DEBUG'" >> /root/.jupyter/jupyter_notebook_config.py
```
Note: The above commands configure Jupyter Notebook to run without authentication and to listen on all network interfaces.

Creates a directory at `/root/.jupyter`. The -p option ensures that no error is thrown if the directory already exists, and it will also create any necessary parent directories

This appends a configuration line to the `jupyter_notebook_config.py` file that allows the Jupyter notebook to be run as the root user

<img width="642" alt="image" src="https://github.com/user-attachments/assets/96507a9f-f6c3-4293-b97e-da1bb08cc07b">

### Implementation
#### Launch Jupyter Notebook
To open Jupyter Notebook, navigate to the directory where your notebooks are stored and enter:
```bash
jupyter notebook
```
![image](https://github.com/user-attachments/assets/e4813bff-38c6-4ead-bd66-ae6ab7c7cda6)
![image](https://github.com/user-attachments/assets/a20ab90c-0c37-4dd6-963a-309a3464002b)
This command opens the Jupyter dashboard in your default browser.

#### Running Notebooks
Open any `.ipynb` file from the dashboard. Run cells in sequence by pressing `Shift + Enter` or using the Run button. Review outputs and make code modifications as necessary. 
![Screenshot 2024-10-16 005750](https://github.com/user-attachments/assets/159c8acb-b0c8-4389-a8fd-bd722278ff44)


**Pro Tip**: Save your work frequently by pressing `Ctrl + S` or clicking the Save icon.

### Usage
#### Keyboard Shortcuts
---

### Keyboard Shortcuts
#### Shortcut Actions
- `Shift + Enter`: Run Cell and Move to Next
- `A`: Insert Cell Above
- `B`: Insert Cell Below
- `D, D` (press twice): Delete Cell
- `M`: Convert to Markdown

**Tip**: Press `H` in Jupyter Notebook to see a full list of shortcuts.

### Using Markdown Cells
Jupyter Notebook supports Markdown, allowing you to document your code effectively.

#### Common Markdown Syntax
- **Headers**: `# Header`
- **Bold Text**: `**Bold Text**`
- **Code Blocks**:
  ```python
  print("Hello, Jupyter!")
  ```
---

## Troubleshooting
This section includes solutions to common issues in Jupyter Notebook.

### 1. Issue: `jupyter: command not found`
![Screenshot 2024-10-16 004656](https://github.com/user-attachments/assets/22a76a72-2228-44ef-bf18-3408b68987a2)

- **Solution**: Ensure Jupyter is installed. Run:
  ```bash
  pip install jupyter
  ```
- If you have multiple Python versions, try:
  ```bash
  pip3 install jupyter
  ```

### 2. Issue: Jupyter Notebook does not open in the browser
- **Solution**: Manually open it by copying the URL provided in the terminal (e.g., `http://localhost:8888`).
![image](https://github.com/user-attachments/assets/f7c5933e-424a-4e88-bd91-2e316e18af07)

### 3. Issue: Kernel Error when running code
- **Solution**: Kernel errors are often caused by version conflicts. To fix:
  - **Step 1**: Check if Python and your packages are compatible.
  - **Step 2**: Update Jupyter Notebook:
    ```bash
    pip install --upgrade notebook
    ```
![image](https://github.com/user-attachments/assets/e6f0af6a-8b4a-4b33-8ca4-d0f7ec37654f)
![image](https://github.com/user-attachments/assets/ca91ec28-7819-4549-8371-d62a5ded5a88)
  - **Step 3**: Restart Jupyter Notebook after updating.

---
### Best Practices
Follow these best practices to optimize your Jupyter Notebook experience:

- **Organize Code Cells**: Break down code into small, well-labeled cells to improve readability.
- **Use Version Control**: Track changes to `.ipynb` files with Git to manage versions.
- **Use Virtual Environments**: Avoid package conflicts by creating a dedicated environment for each project.
  ```bash
  python -m venv myenv
  source myenv/bin/activate
  ```
- **Clear Outputs Before Sharing**: Remove outputs (`Kernel > Restart & Clear Output`) before sharing to reduce file size.
- **Backup Regularly**: Use GitHub or cloud storage to back up important notebooks.

