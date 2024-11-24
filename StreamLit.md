# Streamlit Documentation

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
### *installation*

To install Streamlit, you need Python installed on your machine. Streamlit supports Python 3.7 through 3.10. You can install Streamlit using pip:

```bash
RUN apt-get update && apt-get install
```
![Screenshot (82)](https://github.com/user-attachments/assets/259c1515-cf5b-4992-9425-647fc3a6daca)


Ensure you have the latest version of pip:

```bash
RUN apt-get update && apt-get install -y \
```
![Screenshot (84)](https://github.com/user-attachments/assets/4b2ba9b8-000c-4014-857d-fa39e4e268e0)
### Install Mamba
Install mamba (a faster package manager) via Conda
```bash
RUN conda install -c conda-forge mamba -y
```
![Screenshot (89)](https://github.com/user-attachments/assets/0c6228f7-2a39-4bf5-86b0-5a389405fd44)
###   Install Python Packages
Copy the requirements.txt file and install listed packages using mamba:
```dockerfile
COPY requirements.txt /app/requirements.txt
RUN mamba install --name team4_env --yes --file requirements.txt && mamba clean --all -f -y
```
![Screenshot (100)](https://github.com/user-attachments/assets/e4cc2eee-6c9d-4f93-a047-02dd77abc5f4)
### For packages not available via Conda, use pip:
```docker file
RUN /opt/conda/envs/team4_env/bin/pip install huggingface-hub matplotlib scikit-learn
```
![Screenshot (100)](https://github.com/user-attachments/assets/4e822d39-898a-47b8-9446-6685055974c6)
### Starting the Streamlit Server
The CMD command starts the Streamlit server with the following options:

``` dockerfile
The CMD command starts the Streamlit server with the following options:
```
![Screenshot (101)](https://github.com/user-attachments/assets/95fb4c94-fb43-403f-8910-6a44b5f86c08)
### Start the Streamlit Server
The CMD section of the Dockerfile starts the Streamlit server. This command ensures that the app is ready to serve on the specified port and path.
``` docker file
CMD ["sh", "-c", "streamlit run app.py --server.port=5004 --server.address=0.0.0.0 --server.baseUrlPath=/team4 --logger.level=error > /dev/null 2>&1 & jupyter server --ip=0.0.0.0 --port=6004 --no-browser --allow-root --ServerApp.token='' --ServerApp.password='' --ServerApp.root_dir='/app/jupyter' --ServerApp.base_url='/team4/jupyter' > /dev/null 2>&1"]
```
![Screenshot (101)](https://github.com/user-attachments/assets/cb3a0287-0358-4732-8059-0f0b114a0518)








### *Configuration*
Streamlit can be configured using a config.toml file, allowing you to customize various settings. This file typically resides in the .streamlit directory in your project folder.


Set environment variables for Streamlit to specify the port and base URL path
```bash
ENV STREAMLIT_SERVER_BASEURLPATH=/team4
ENV STREAMLIT_SERVER_PORT=5004
```
![Screenshot (86)](https://github.com/user-attachments/assets/7554eb4d-5894-4e16-8a73-3758e1493934)

### Disable Streamlit usage statistics
```bash
RUN mkdir -p ~/.streamlit && \
    echo "[browser]" > ~/.streamlit/config.toml && \
    echo "gatherUsageStats = false" >> ~/.streamlit/config.toml
```
![Screenshot (99)](https://github.com/user-attachments/assets/2d990de2-6503-4710-a51b-817d51c86906)

### Expose Required Ports
Open ports for Streamlit and Jupyter
```bash
EXPOSE 5004
EXPOSE 6004
```
![Screenshot (87)](https://github.com/user-attachments/assets/d91fe068-d667-434a-b7a0-e4e1af80578b)

### Run the Application
Set the default command to launch Streamlit and Jupyter
```bash
CMD ["sh", "-c", "streamlit run app.py --server.port=5004 --server.address=0.0.0.0 --server.baseUrlPath=/team4 --logger.level=error > /dev/null 2>&1 & jupyter server --ip=0.0.0.0 --port=6004 --no-browser --allow-root --ServerApp.token='' --ServerApp.password='' --ServerApp.root_dir='/app/jupyter' --ServerApp.base_url='/team4/jupyter' > /dev/null 2>&1"]
```
![Screenshot (99)](https://github.com/user-attachments/assets/0562ede2-0c35-4f83-bac6-ee9813113ae6)


### Common Configuration Options
- headless: Run Streamlit in headless mode (useful for deployment).
- port: The port on which the Streamlit app will run.
- enableCORS: Enables Cross-Origin Resource Sharing.

### Implementation
### Performance Metrics Management
Resetting Metrics
``` python
def reset_metrics():
    if st.sidebar.button("Reset"):
        try:
            db_client.reset_performance_metrics()
            st.success("Metrics reset successfully.")
            st.rerun()
        except Exception:
            st.sidebar.error("Error resetting performance metrics.")
```
![Screenshot (118)](https://github.com/user-attachments/assets/cffaa840-9951-4817-b10f-156d7d2299e1)
### Displaying Metrics
#### Sidebar UI
``` python 
def create_sidebar(result):
    st.sidebar.markdown(f"""
        <div class='custom-container'>
            <div class='keybox'>Sensitivity: {result['sensitivity']}</div>
            ...
    """, unsafe_allow_html=True)
```
![Screenshot (119)](https://github.com/user-attachments/assets/ab9c604b-38a9-45b2-a4fd-13902f956a7b)
#### Metric Table
``` python
def create_table(result):
    st.sidebar.markdown(f"""
        <div class='custom-container'>
            <table class='table-style'>...</table>
        </div> """, unsafe_allow_html=True)
```
![Screenshot (120)](https://github.com/user-attachments/assets/a43a3dc1-0e3b-4fd7-b9c5-ae4376aa9507)
### Bot Responses
``` python
def generate_bot_response(user_input, unique_id):
    rag_output = query_rag(user_input)
    bot_response = rag_output[0] if isinstance(rag_output, tuple) else str(rag_output)
    cleaned_response = clean_repeated_text(bot_response)
```
![Screenshot (121)](https://github.com/user-attachments/assets/a72c4387-fc8b-4220-b321-c5ea212354d4)





### Basic Example
To implement a basic Streamlit application, create a new Python file, e.g., app.py. Below is a simple example of a Streamlit application:

```bash
import streamlit as st

### Title of the app
st.set_page_config(page_title="Team4 Chatbot", layout="wide")


### User input
name = st.set_page_config(page_title="Team4 Chatbot", layout="wide")
```
![Screenshot (77)](https://github.com/user-attachments/assets/9e71efca-ec0c-4515-8f1a-12e02686cbdc)

### Running Your Streamlit App
```bash
streamlit run app.py
```

This will start a local server, and you can access your app in your web browser at http://localhost:8501.

### Advanced Features
Streamlit offers various advanced features to enhance your application:

#### 1. *Session State*
Managing user input and state across different interactions is essential for interactive applications. Streamlit provides a session state that you can use to store variables.

```bash
import streamlit as st

if "counter" not in st.session_state:
    st.session_state.counter = 0

def increment_counter():
    st.session_state.counter += 1

st.button("Increment", on_click=increment_counter)
st.write("Counter value:", st.session_state.counter)
```
![Screenshot (78)](https://github.com/user-attachments/assets/be7e73a0-92a2-41a4-9aff-4861f3f7c4d5)

#### 2. *File Uploads*
You can allow users to upload files using the st.file_uploader widget.

```bash
uploaded_file = st.file_uploader("Choose a file")

if uploaded_file is not None:
    import pandas as pd
    df = pd.read_csv(uploaded_file)
    st.write(df)
```
![Screenshot 2024-10-28 015652](https://github.com/user-attachments/assets/79d83366-7c50-467c-a6c0-c3be325a2233)

#### 3. *Charts and Visualization*
Streamlit supports various types of visualizations. Here’s how to create a simple line chart.

```bash
import numpy as np
import streamlit as st

### Create data
x = np.linspace(0, 10, 100)
y = np.sin(x)

### Display line chart
st.line_chart(y)
```
![Screenshot 2024-10-28 015527](https://github.com/user-attachments/assets/f6856eef-a179-4da9-a2a0-1f15eaddcc26)

### Layout and Sidebar
You can organize your app layout using columns and sidebars.

```bash
import streamlit as st

### Sidebar

st.sidebar.title("Sidebar Title")
option = st.sidebar.selectbox("Select an option", ["Option 1", "Option 2"])

### Main area
st.title("Main Area")
if option == "Option 1":
    st.write("You selected Option 1")
else:
    st.write("You selected Option 2")
```
![Screenshot 2024-10-28 015340](https://github.com/user-attachments/assets/7fe0eccf-9ade-4e62-ba91-088b3871ab08)

## Usage
Streamlit provides a wide range of functionalities for building interactive web applications. Here are some key components you can use:

### Common Components
- *Text Elements:* st.title(), st.header(), st.subheader(), st.text()
- *Input Widgets:* st.button(), st.slider(), st.selectbox(), st.text_input()
- *Display Elements:* st.write(), st.dataframe(), st.image(), st.line_chart()
- *Layouts:* Use st.sidebar for sidebar elements.

### Custom Components
Streamlit allows you to create custom components that can integrate with JavaScript libraries. You can use libraries like streamlit.components.v1 to build interactive components.

#### Example: Custom Component
Here’s a basic example of using a custom component:

```bash
import streamlit as st
import streamlit.components.v1 as components

### Custom component that returns a simple HTML
html_string = "<h1>Hello from Custom Component!</h1>"
components.html(html_string)
```

### Deployment
Once you've built your application, you may want to deploy it. Here are some popular options:

1. *Streamlit Sharing*: A free tool provided by Streamlit to share your apps. Simply push your code to GitHub and deploy from there.
2. *Heroku*: You can also deploy your Streamlit app on Heroku. You will need to create a requirements.txt file and a Procfile.
3. *Docker*: If you prefer containerization, you can create a Docker image for your Streamlit app.

#### Example of Docker Deployment
Here's a simple Dockerfile to deploy your Streamlit app:

```bash
### Use the official Python image from Docker Hub
FROM python:3.8-slim

### Set the working directory
WORKDIR /app

### Copy requirements file
COPY requirements.txt .

### Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

### Copy the app code
COPY . .

### command to run the app
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```
### Usage of Streamlit in the Code

1. *Setting the Page Configuration*:

   ```bash
   st.set_page_config(page_title="Team4ChatBot", layout="wide")
   ```

  - This line configures the title of the web app and sets the layout to wide, allowing for more space on the page.

  
![Screenshot 2024-10-28 010102](https://github.com/user-attachments/assets/c6c48222-5f66-4789-bef1-932ca7eaee49)
 
  
2. *Loading Custom CSS*:


   ```bash
   with open(css_file_path) as f:
       st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
   ```
   - Streamlit allows for the inclusion of custom HTML and CSS, which is used here to style the chat application.

![Screenshot 2024-10-28 010908](https://github.com/user-attachments/assets/5505c6f6-9a02-4187-86cb-2fd4cda866a5)


3. *Creating the Title*:
   ```bash
   st.title("Team4 Chatbot")
   ```
   - This displays the main title of the web application.

![Screenshot 2024-10-28 011133](https://github.com/user-attachments/assets/82312ecb-f1af-4264-b31b-3a6d250b0b7e)


4. *Sidebar Header and Metrics*:
   ```bash
   st.sidebar.header("10 Statistics Report")
   ```
   - This creates a header in the sidebar for displaying various statistics about the chatbot.

![Screenshot 2024-10-28 011208](https://github.com/user-attachments/assets/7286a0d3-9d6a-48d0-a441-ab46034fb52b)


5. *Displaying Statistics*:
   ```bash
   for question in questions:
       st.sidebar.markdown(f'<div class="question-box">{question}</div>', unsafe_allow_html=True)
   ```
   - Streamlit's markdown function is used to display a list of statistics in the sidebar, styled with custom CSS.

![Screenshot 2024-10-28 011229](https://github.com/user-attachments/assets/17465464-f776-4d47-b38d-35a3563f533f)


6. *Session State Management*:
   ```bash
   if 'chat_history' not in st.session_state:
       st.session_state.chat_history = []
   ```
   - This checks if a session state variable for chat history exists, and if not, initializes it. Streamlit's session state allows the app to maintain state across user interactions.

![Screenshot 2024-10-28 011253](https://github.com/user-attachments/assets/53ed4f16-53c3-4f7c-a184-1620431b2744)


7. *Chat Input Box*:
   ```bash
   user_input = st.chat_input("Message writing assistant")
   ```
   - This creates a chat input field for users to type their messages.

![Screenshot 2024-10-28 011315](https://github.com/user-attachments/assets/bec1f5d9-8740-4593-b2de-b7c49c5fa648)


8. *Displaying Loading Spinner*:
   ```bash
   with st.spinner("Response Generating, please wait..."):
   ```
   - A spinner is displayed to indicate that a response is being generated, improving user experience by providing feedback during processing.

![Screenshot 2024-10-28 011939](https://github.com/user-attachments/assets/81497bb4-819c-4e81-b1f6-2e7e89c0cb6a)


9. *Markdown for User and Bot Messages*:
   ```bash
   st.markdown(f"<div class='user-message'>{user_input}</div>", unsafe_allow_html=True)
   ```
   - Streamlit's markdown function is used to display user messages and bot responses, allowing for custom HTML styles.

![Screenshot 2024-10-28 012006](https://github.com/user-attachments/assets/759b3481-2cea-4b67-963c-2585316dd606)


10. *Feedback Mechanism*:
    ```bash
    selected = st.feedback("thumbs")
    ```
    - This line creates a feedback option for users to provide thumbs-up or thumbs-down feedback on the bot's response.

![Screenshot 2024-10-28 012054](https://github.com/user-attachments/assets/2ccf7c9e-b74d-4df7-a3c8-254cf336db7c)

11. *Dynamic Content Rendering*:
    ```bash
    for message in st.session_state.chat_history:
        if message['role'] == 'user':
            continue
        else:
            st.markdown(f"{message['content']}") 
    ```
   - The loop dynamically displays user and bot messages in Streamlit.

![Screenshot 2024-10-28 014157](https://github.com/user-attachments/assets/63f33739-7555-4eae-9dbd-1c66284673f2)


12. *Chat History Management*:
    ```bash
    st.session_state.chat_history.append({"role": "user", "content": feedback_message})
    ```
   - Session state manages chat history, preserving context for conversations.

![Screenshot 2024-11-01 185455](https://github.com/user-attachments/assets/a9c8453d-e898-4117-a2b8-46544e1011e1)


## Troubleshooting
If you encounter issues while using Streamlit, consider the following solutions:
### App Doesn't Load
### Error: Browser shows "500 Internal Server Error" or "Unable to connect."
#### Solution
### Check if the app is running
``` bash
docker logs STREAMLIT_SERVER_BASEURLPATH=/team4
```
![Screenshot (102)](https://github.com/user-attachments/assets/3dbeffa8-1b60-4358-99a3-dc3ea6eeee9d)
### Verify the Streamlit server settings in the configuration
``` docker file
ENV STREAMLIT_SERVER_PORT=5004
ENV STREAMLIT_SERVER_BASEURLPATH=/team4
```
![Screenshot (102)](https://github.com/user-attachments/assets/720901bd-ce14-4c10-a38c-c3ae3a238aef)
### Cannot Access App
### Error: App doesn't open at http://localhost:5004
## Solution
### Ensure the container port is exposed
``` docker file
EXPOSE 5004
```
![Screenshot (104)](https://github.com/user-attachments/assets/4fa1cc85-2ffe-4ca8-b882-9804f6fee76f)
### Run the container with port mapping
``` bash 
docker run -p 5004:5004
```
![Screenshot (105)](https://github.com/user-attachments/assets/d57dd7cb-69b6-45b8-961f-5aac1bda71ce)
###  Reverse Proxy Misconfiguration 
### Error: App doesn't load behind Nginx or other reverse proxies.
#### Solution
Verify the proxy settings. Ensure the proxy is forwarding requests to the correct port
```bash
ENV STREAMLIT_SERVER_BASEURLPATH=/team4
```
![Screenshot (106)](https://github.com/user-attachments/assets/9edb79e8-1ea0-4ea1-8aa4-b407182d499d)








### Common Issues and Solutions
1. *Streamlit Not Found Error:*
   - Ensure that Streamlit is installedCertainly! Here’s the continuation of the troubleshooting section as well as the remaining parts of the documentation.

---

### Common Issues and Solutions (Continued)
1. *Streamlit Not Found Error:*
   - Ensure that Streamlit is installed in the correct Python environment. You can create a virtual environment using tools like venv or conda.

2. *Application Crashes or Freezes:*
   - Check for infinite loops or blocking calls in your code. Use st.spinner to help visualize ongoing processing.

3. *Performance Issues:*
   - If your app is slow, consider optimizing data loading and caching results using the @st.cache decorator.

   ```bash
   @st.cache
   def load_data():
       # Simulate a long loading process
       return pd.read_csv("large_file.csv")
 ```  

4. *Streamlit App Not Responding:*
   - Ensure you are not running too many heavy computations in the main thread. Offload heavy tasks to background processes if needed.

5. *CORS Issues:*
   - If you encounter Cross-Origin Resource Sharing (CORS) issues while trying to access APIs, ensure that your server settings in config.toml allow CORS requests.

6. *Browser Not Opening:*
   - Check if your firewall or antivirus is blocking the port (default is 8501). Manually open a web browser and enter http://localhost:8501.

7. *App Not Updating:*
   - Streamlit automatically updates when you save your script. If it does not, try refreshing the browser or restarting the Streamlit server.

