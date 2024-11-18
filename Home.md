#### Welcome to the csusb_fall2024_cse6550_team4 wiki! 
### Table of contents

[Overview](#overview)<br/>
[Navigation](#navigation)<br/>
[Important links](#important-links)<br/>


## Overview
This Wiki serves as a guide for using and interacting with the SE (Software Engineering) Research Paper Chatbot.<br/>
You will find instructions, tips, and resources on how to effectively use the chatbot, as well as details on the functionality, research insights, and more.

## Navigation
Step 1: Clone the Repository
Clone the GitHub repository to your local machine using the following command:
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4.git
```
Step 2: Navigate to the Repository
Change directory to the cloned repository:
```bash
cd csusb_fall2024_cse6550_team4
```
Step 3: Get the latest version of our app by pulling the changes
```bash
git pull origin main
```

Step 4: Build the Docker Image
Build the Docker image using the following command:
```bash
docker build -t team4-app .
```
Step 5: Run the Docker Container
Run the Docker container with the following command:
```bash
docker run -p 84:84 -p 5004:5004 -p 6004:6004 team4-app
```
### Application access
Once the container is running, you can access the application at:

* http://localhost:84/team4

* http://127.0.0.1:5004/

* http://localhost:5004/

Access the jupyter notebook at:

``` bash 
http://localhost:6004/
```

Then navigate to Jupyter_Notebook.ipynb file and run the code
## Important links
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/10-GitHub-Features
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Architecture-diagram
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/BSCE
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Docker
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Docker-Scout
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/DoS-implementation
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Jupyter-Notebook
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Low-Fidelity
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/Mamba
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/SRS-Documentation
```
```  bash 
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/ZAP
```

