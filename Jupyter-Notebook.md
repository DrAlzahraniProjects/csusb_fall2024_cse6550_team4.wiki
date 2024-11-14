Table of Contents
[Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#installation)
[Prerequisites](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#prerequisites)
[Install Jupyter Notebook](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#install-jupyter-notebook)
[Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#configuration)
[Generate Configuration File](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#generate-configuration-file)
[Set a Password for Security](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#set-a-password-for-security)
[Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#implementation)
[Launch Jupyter Notebook](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#launch-jupyter-notebook)
[Running Notebooks](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#running-notebooks)
[Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#usage)
[Keyboard Shortcuts](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#keyboard-shortcuts)
[Using Markdown Cells](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#using-markdown-cells)
[Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#troubleshooting)
[Common Issues and Solutions](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#common-issues-and-solutions)
[Best Practices](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#best-practices)
[Additional Resources](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook/_edit#additional-resources)
Installation
Prerequisites
To use Jupyter Notebook, ensure the following requirements are met:

Python 3.6 or later
pip (Python's package manager), usually included with Python installations.
Install Jupyter Notebook
Open your terminal (or Command Prompt for Windows users).
Run the following command to install Jupyter Notebook:
bash
Copy code
pip install jupyter
Verify the installation by checking the installed version:
bash
Copy code
jupyter --version
Configuration
Generate Configuration File
To customize settings:

Run:
bash
Copy code
jupyter notebook --generate-config
This command creates a configuration file (jupyter_notebook_config.py) in your home directory (~/.jupyter/).
Edit the file to adjust settings like the notebook directory, IP address, ports, and more.
Set a Password for Security
To secure your Jupyter Notebook:

Run:
bash
Copy code
jupyter notebook password
Follow the prompts to set and confirm a password for secure access.
Implementation
Launch Jupyter Notebook
Navigate to the directory where your notebooks are stored.
Run the following command to launch Jupyter:
bash
Copy code
jupyter notebook
This opens the Jupyter dashboard in your default browser.
Running Notebooks
Open any .ipynb file from the dashboard.
Run code cells using:
Shift + Enter to run a cell and move to the next.
The Run button to execute selected cells.
Save frequently: press Ctrl + S or click the Save icon to avoid data loss.
Usage
Keyboard Shortcuts
Utilize the following keyboard shortcuts to improve productivity:

Shift + Enter: Run cell and move to the next cell.
A: Insert cell above.
B: Insert cell below.
D, D (press twice): Delete cell.
M: Convert cell to Markdown.
Tip: Press H in Jupyter Notebook for a full list of shortcuts.

Using Markdown Cells
Jupyter Notebook supports Markdown to format text cells effectively.

Headers: # Header
Bold Text: **Bold Text**
Code Blocks:
python
Copy code
print("Hello, Jupyter!")
Troubleshooting
Common Issues and Solutions
Error: jupyter: command not found

Solution: Ensure Jupyter is installed. Try:
bash
Copy code
pip install jupyter
If using multiple Python versions, run:
bash
Copy code
pip3 install jupyter
Issue: Jupyter Notebook does not open in the browser.

Solution: Copy and paste the URL (e.g., http://localhost:8888) provided in the terminal into your browser manually.
Kernel Error when running code.

Solution:
Verify Python and packages are compatible.
Update Jupyter Notebook:
bash
Copy code
pip install --upgrade notebook
Restart Jupyter Notebook.
Best Practices
To optimize your Jupyter Notebook experience, follow these guidelines:

Organize Code Cells: Divide code into small, well-labeled cells for clarity.
Use Version Control: Track changes to .ipynb files with Git.
Use Virtual Environments: Avoid package conflicts by creating a dedicated environment per project:
bash
Copy code
python -m venv myenv
source myenv/bin/activate  # Activate the environment
Clear Outputs Before Sharing: Go to Kernel > Restart & Clear Output to minimize file size.
Backup Regularly: Use GitHub or cloud storage to safeguard important notebooks.
Additional Resources
For further learning and resources:

Official Jupyter Documentation: Comprehensive guides and API references.
[Jupyter Notebook Extensions](https://jupyter-contrib-nbextensions.readthedocs.io/): Enhance notebook functionality.
[Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html): Manage dependencies for each project.
[Markdown Guide](https://www.markdownguide.org/): Explore Markdown syntax for better documentation.
### Table of Contents
- Installation
- Configuration
- Implementation
- Usage
- Troubleshooting
- Best practices
- Additional Resources


### Installation
#### Prerequisites
To use Jupyter Notebook, you need:
- Python 3.6 or later.
- `pip` (Python's package manager), which is usually included with Python.

#### Install Jupyter Notebook
1. Open your terminal.
2. Run the following command to install Jupyter Notebook:
   ```bash
   pip install jupyter
   ```
![image](https://github.com/user-attachments/assets/603b44fb-b757-4999-8634-6f55b905dfaa)

3. Verify the installation by running:
   ```bash
   jupyter --version
   ```
![image](https://github.com/user-attachments/assets/df5be720-57e0-4a64-b160-91a46f10778a)

### Configuration
#### Generate Configuration File
To customize settings, generate a configuration file with:
```bash
jupyter notebook --generate-config
```
![image](https://github.com/user-attachments/assets/948e4b41-fdd6-4612-b0c4-21bab95931c7)
This creates a file named `jupyter_notebook_config.py` in your home directory (`~/.jupyter/`). You can edit this file to adjust settings like the notebook directory, IP addresses, and more.

#### Set a Password for Security
To set a password for Jupyter Notebook:
```bash
jupyter notebook password
```
![image](https://github.com/user-attachments/assets/661aaa5d-deae-4884-a24a-61aeff957277)

Follow the prompts to enter and confirm a password, adding a security layer for remote access.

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

### Additional Resources
For further learning and resources:

- **Official Jupyter Documentation**: In-depth guides and API references.
- **Jupyter Notebook Extensions**: Enhance notebook functionality.
- **Python Virtual Environments**: Learn to manage dependencies per project.
- **Markdown Guide**: Explore Markdown syntax for better documentation.

---

