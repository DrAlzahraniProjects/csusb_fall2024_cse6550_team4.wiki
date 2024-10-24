# Containerizing a Streamlit Chatbot for Software Engineering Research Papers
This guide provides a step-by-step explanation of how to containerize a chatbot, built using Streamlit and Docker. The chatbot is designed to answer questions related to software engineering research papers, providing a consistent, portable, and easily deployable solution.

Table of Contents
# [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/_new?wiki%5Bname%5D=_Footer#installation)
# [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/_new?wiki%5Bname%5D=_Footer#configuration)
#[Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/_new?wiki%5Bname%5D=_Footer#implementation)
#[Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/_new?wiki%5Bname%5D=_Footer#usage)
#[Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki/_new?wiki%5Bname%5D=_Footer#troubleshooting)

# 1. Installation
The first step in containerizing your Streamlit application is setting up the development environment with Python, Docker, and Streamlit.

**Step 1: Verify Python Installation**

Ensure Python 3.7 or later is installed.

```bash
python --version
```
![image](https://github.com/user-attachments/assets/468e104c-0f65-46bd-a1d0-073c4e180ca6)

If Python is not installed or is below version 3.7, download and install it from the [Python website](https://www.python.org/downloads/).

**Step 2: Install Streamlit**

Streamlit is the framework you'll use for the chatbot’s web interface.

```bash
pip install streamlit
```
Verify the installation with:

```bash
streamlit --version
```
🙂 This command should display the installed Streamlit version.

**Step 3: Verify Docker Installation**

Docker is critical for containerizing your application. Verify its installation with:

```bash
docker --version
```
![image](https://github.com/user-attachments/assets/b4890a0c-639d-4b2f-b54f-dc940597bf54)

If Docker is not installed, download and install Docker Desktop from the Docker website.

# 2. Configuration
Now that the basic tools are installed, we’ll configure the necessary files for Dockerization, including requirements.txt and the Dockerfile.

**Step 1: Create requirements.txt**

This file lists the dependencies required for your Python application. Generate it with:

```bash
pip freeze > requirements.txt
```
🙂 This ensures that the required packages are available when building the Docker image.

**Step 2: Dockerfile Configuration**

A Dockerfile specifies how to build your Docker image. Below is a sample Dockerfile for the Streamlit chatbot.

```Dockerfile

# Use Python as the base image
FROM python:3.11-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the requirements file
COPY requirements.txt /app/

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose the port on which the Streamlit app will run
EXPOSE 5004

# Copy the application code into the container
COPY . /app

# Command to run the application
CMD ["streamlit", "run", "app.py", "--server.port=5004"]
```
Step 3: Build the Docker Image
Once your Dockerfile is ready, build the Docker image by running:

```bash
docker build -t chatbot-app .
```
🙂 This packages your application and its dependencies into a Docker image named chatbot-app.

**Step 4: Run the Docker Container**

To run the container after building the image, use the following command:

```bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app chatbot-app
```
**Explanation:**

- --env-file .env: Loads environment variables from the .env file.

- -p 5003:5003: Maps your local machine’s port 5003 to the container's port.

- -v $(pwd):/app: Mounts your current directory inside the container.

Once the container is running, access the Streamlit app in your browser at:

```arduino
http://0.0.0.0:5003
```

# 3. Implementation
With the Docker environment set up, you can now implement the chatbot using Streamlit.

**Step 1: Import Streamlit**

In your app.py file, start by importing the necessary libraries.

```python
import streamlit as st
```
🙂 You can add additional libraries required for chatbot functionality.

**Step 2: Add Streamlit Widgets**

Streamlit offers various widgets that you can use to build interactive applications.

**Sidebar Widgets**

Use st.sidebar to add elements to a sidebar.

```python
st.sidebar.markdown('<h2>Research Paper Chatbot</h2>', unsafe_allow_html=True)
```

🙂 Customize the sidebar with headers and widgets as needed.

**Container Widgets**

Use st.container() to group related components together.

```python
with st.container():
    st.write("This is inside a container")
```

**Step 3: Custom CSS for Styling**

To add custom CSS for styling your application, use the following function:

```python
def load_css(file_name):
    with open(file_name) as f:
        st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)

load_css("styles/style.css")
```

🙂 This function loads a CSS file and applies it to your Streamlit app.

# 4. Usage
Streamlit provides st.session_state to maintain state across user sessions, which is useful for preserving user input or application state.

**Step 1: Starting the Application**

To start the application, run the Docker container:

```bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app chatbot-app
``` 

🙂 The terminal will confirm that the server is running.

Once running, access the app via the browser:

```arduino
http://0.0.0.0:5003
```

**Step 2: Interacting with the Chatbot**

Once the app is live, users can interact with the chatbot by typing in questions related to research papers. The chatbot will respond using the underlying large language model (LLM).

# 5. Troubleshooting
Here are some common issues you may encounter when containerizing or deploying the Streamlit chatbot, along with solutions.

**Issue 1: Application Not Accessible**

If you can't access the app in your browser, ensure the port number in the Dockerfile matches the port in the URL:

'''arduino
http://0.0.0.0:5003
'''

**Issue 2: Dependency Problems**

If you encounter dependency issues, make sure the correct packages are listed in requirements.txt. To update, run:

```bash
pip install <package> --upgrade
```

Rebuild the Docker image afterward.

**Issue 3: Debugging in Docker**

You can check Docker logs for errors using the following command:

```bash
docker logs <container-id>
```

🙂 This will help identify issues within the container, such as missing dependencies or incorrect configurations.

# Conclusion
Following this guide, you should now have a fully containerized Streamlit chatbot capable of answering questions related to software engineering research papers. With Docker, you’ve ensured that the application is consistent, portable, and ready for deployment across various environments.