# Streamlit Documentation

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

To install Streamlit, you need Python installed on your machine. Streamlit supports Python 3.7 through 3.10. You can install Streamlit using pip:

```bash
pip install streamlit
```

Ensure you have the latest version of pip:

```bash
pip install --upgrade pip
```

### Verify Installation
To verify that Streamlit installed correctly, you can run the following command in your terminal:

```bash
streamlit --version
```

You should see the version of Streamlit installed.
### Set Up a Virtual Environment
Using a virtual environment is recommended to keep dependencies isolated, especially for larger projects.

### Create a Virtual Environment:
```bash
python -m venv streamlit_env
```
### Activate the Environment:
```bash
On macOS/Linux:
```
source streamlit_env/bin/activate
On Windows:
```bash
streamlit_env\Scripts\activate
```
Note: You’ll see the environment name (e.g., (streamlit_env)) in your terminal prompt, indicating that you’re working within the virtual environment.

### Install Additional Packages (Optional)
Streamlit apps often require packages like numpy, pandas, or matplotlib. If you plan to use any of these, install them in the environment:

```bash
pip install numpy pandas matplotlib
```
### Tip: Keeping additional dependencies organized within a requirements.txt file will make it easier for others to replicate your environment.

### Test the Installation with a Sample App
To make sure Streamlit is functioning, you can run a sample app provided by Streamlit:

```bash
streamlit hello
```
This command should open a new browser tab with the Streamlit welcome app, confirming your setup is complete. You’ll see a dashboard with interactive elements, demonstrating Streamlit’s core features.

### Create Your First Streamlit App
Now that everything is set up, try creating a simple Streamlit script.

### Create a new Python file (app.py) and add the following code:
```python
import streamlit as st

st.title("Hello, Streamlit!")
st.write("This is your first Streamlit app. Congratulations!")
```
### Run the app:
```bash
streamlit run app.py
```
View in Browser: After running the command, Streamlit will provide a local URL (e.g., http://localhost:8501). Open this URL in your browser to view the app.
### Troubleshooting Tips
If you encounter issues, here are a few common troubleshooting steps:

### Installation Errors: If pip install streamlit fails, try upgrading pip:
```bash 
python -m pip install --upgrade pip
```
### Port Issues: If http://localhost:8501 doesn’t open, the default port might be in use. Try a different port:
```bash
streamlit run app.py --server.port 8502
```
### Activation Issues on Windows: If activating the virtual environment fails, ensure Python’s Scripts folder is in your system’s PATH.


### Configuration
Streamlit can be configured using a config.toml file, allowing you to customize various settings. This file typically resides in the .streamlit directory in your project folder.

### Example config.toml
```bash
[server]
headless = true
port = 8501
enableCORS = false
```

### Common Configuration Options
- headless: Run Streamlit in headless mode (useful for deployment).
- port: The port on which the Streamlit app will run.
- enableCORS: Enables Cross-Origin Resource Sharing.

### Implementation
### Basic Example
To implement a basic Streamlit application, create a new Python file, e.g., app.py. Below is a simple example of a Streamlit application:

```bash
import streamlit as st

### Title of the app
st.title("My First Streamlit App")

### User input
name = st.text_input("Enter your name")

### Display output
if name:
    st.write(f"Hello, {name}!")
```
![Screenshot 2024-10-28 015859](https://github.com/user-attachments/assets/9314257b-1da2-4e1f-9a19-3f390187b660)

### Running Your Streamlit App
To run your Streamlit app, use the following command in your terminal:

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
![Screenshot 2024-10-28 015755](https://github.com/user-attachments/assets/c238d25f-93e8-402d-b3cd-378468c5b3c3)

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

