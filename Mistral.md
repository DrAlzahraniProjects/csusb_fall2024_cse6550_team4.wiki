# Mistral Documentation

_Last edited by csusb_fall2024_cse6550_team4_

---

## Table of Contents  
1. [Installation](#installation)  
2. [Configuration](#configuration)  
3. [Implementation](#implementation)  
4. [Usage](#usage)  
5. [Troubleshooting](#troubleshooting)  

---

## 1. Installation
This section outlines the steps to set up Mistral and integrate it into the project environment using Docker.
And we have to check the python version first

![Screenshot (50)](https://github.com/user-attachments/assets/8af15176-b831-4d4e-800e-d29b5d871fe1)

### Step 1: **Build and Deploy the Mistral Environment**
Navigate to the Project Repository:
Clone the repository or navigate to the project folder:

```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4.git  
cd csusb_fall2024_cse6550_team4  
```

**Build the Docker Image:**
Mistral is included as part of the Docker image build process in the project's Dockerfile. Use the provided Dockerfile to build the project environment:

```bash
docker build -t team4_chatbot .  
```

The Dockerfile is configured to install Mistral and other dependencies necessary for the project.

**Run the Docker Container**:
Start the container with the following command:

```bash
docker run -d -p 19530:19530 -p 5004:5004 -p 6004:6004 --name chatbot team4_chatbot  
```

**Verify Mistral Deployment**:
Inside the running Docker container, ensure that Mistral is installed and working correctly. You can check this by executing a Python command to import Mistral:

```bash
docker exec -it chatbot bash  
python -c "from open_mistral import ChatMistralAI; print('Mistral is installed!')"  
```

**Required python packages**

you can use this prompt in the command line if your system has python installed

pip install langchain langchain-mistralai python-dotenv pymilvus

![Screenshot (51)](https://github.com/user-attachments/assets/cbc48b50-364d-426a-bb9d-547405f4c92f)


This should print "Mistral is installed!" confirming that Mistral is properly installed within the Docker container.

![1](https://bit.ly/3ZizlDo)

**Figure shows the mistral package that the docker file will run to install.**

![2](https://bit.ly/4fXK7EH)

**Figure shows how the statement imports the ChatMistralAI class from the langchain_mistralai package.**

**Step 1: Create a new Mamba Environment**
```
RUN mamba create -n team2_env python=3.10 -y
SHELL ["mamba", "run", "-n", "team2_env", "/bin/bash", "-c"]
```

Step 2: Add Command for Mistral AI Installation
In your Dockerfile, add:
```
RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
```
Step 3: Update requirements.txt for Hugging Face Transformers
Ensure your requirements.txt file includes:
```
transformers>=4.0
```
Note: If using GPUs, ensure Docker has GPU support configured for performance optimization.

## 2. Configuration

Configuring Mistral involves setting up environment variables and preparing the connection to your vector store. Here’s how you can do that:

Environment Variables: Create a .env file in your project directory to store sensitive information such as your Mistral API key.

![Screenshot (53)](https://github.com/user-attachments/assets/a460fe3b-6d2d-49b1-90a4-2b7de0a0d679)

### API Key for Mistral
Mistral requires an API key for interaction. Ensure you have your key and configure it as follows:

**Create or Update .env File**:
Add the following configuration details to your .env file in the project root directory:

```bash
MISTRAL_API_KEY=your_api_key_here  
```
Note: Replace your_api_key_here with your actual Mistral API key.

![3](https://bit.ly/3CRcKVG)

**Figure shows the API key configuration in the .env file.**

![4](https://bit.ly/4eMRfCG)

**Figure shows loading of the API key.**
![Screenshot (54)](https://github.com/user-attachments/assets/4f305281-9992-4618-a0a7-746151835df6)

### Connecting to Mistral
```python
from open_mistral import ChatMistralAI

def initialize_mistral(api_key: str = MISTRAL_API_KEY):
    """
    Initialize the Mistral model for generating responses.

    Args:
        api_key (str): The API key for Mistral.
![Screenshot (55)](https://github.com/user-attachments/assets/de3fa084-0ed1-4b64-8e76-32c3f72efa62)

    Returns:
        model: The Mistral model initialized for use.
    """
    # Initialize Mistral model with the provided API key
    model = ChatMistralAI(model='open-mistral-7b', api_key=api_key, temperature=0.2)
    print("Mistral model initialized.")
    return model
```

**Key Steps**:
**API Key**:
The API key is loaded from the environment variable MISTRAL_API_KEY set in the .env file.

**Model Initialization**:
The ChatMistralAI class is used to initialize the Mistral model with the provided API key. The model used is 'open-mistral-7b', and a temperature setting of 0.2 is used to control the randomness of the generated responses.

**Connection Confirmation**:
A log message Mistral model initialized. is printed to confirm that the model has been successfully initialized and is ready to generate responses.

## 3. Implementation  
### 1. Mistral Model Integration
In this project, Mistral is used to generate answers for user queries. The connection to the Mistral API is made through the initialize_mistral function, which loads the model for use in generating responses.

Here is the relevant code snippet for initializing the Mistral model:

```python
from open_mistral import ChatMistralAI

def initialize_mistral(api_key: str = MISTRAL_API_KEY):
    """
    Initialize the Mistral model for generating responses.

    Args:
        api_key (str): The API key for Mistral.

    Returns:
        model: The Mistral model initialized for use.
    """
    model = ChatMistralAI(model='open-mistral-7b', api_key=api_key, temperature=0.2)
    print("Mistral model initialized.")
    return model
```

**Functionality**:
**API Key Configuration**: The function takes the API key as an argument, which is required to interact with the Mistral model. This key is stored in the .env file.
**Model Initialization**: The ChatMistralAI class is used to initialize the Mistral model, which will then be used to generate responses for incoming queries.

### 2. Querying with Mistral
Once the Mistral model is initialized, it is used to generate responses based on user input. Here is an example of how the model is used to process a query:

```python
def generate_response(query, model):
    """
    Generate a response using the Mistral model based on the input query.

    Args:
        query (str): The input query from the user.
        model: The initialized Mistral model.

    Returns:
        str: The generated response from the model.
    """
    response = model.chat(query)
    return response['message']
```

### 3. Integrating with Retrieval-Augmented Generation (RAG)
In the context of this project, Mistral is part of a Retrieval-Augmented Generation (RAG) pipeline. This means that, before generating a response, relevant documents are retrieved from Milvus (vector store). The documents are then passed to Mistral for generating context-aware responses. Below is the integration code:

```python
def query_rag(query):
    """
    Entry point for the RAG model to generate an answer to a given query.

    Args:
        query (str): The query string for which an answer is to be generated.

    Returns:
        str: The formatted answer with a unique source link (if available).
    """
    # Initialize the Mistral model
    model = initialize_mistral(api_key=MISTRAL_API_KEY)
    
    # Perform retrieval and answer generation
    response = generate_response(query, model)
    
    # Process the response and append source links if necessary
    return response
```
**Key Steps**:
**Retrieve Relevant Documents**: The function first uses Milvus to retrieve relevant documents based on the user’s query.
**Generate Response**: After retrieving the documents, the generate_response() function passes the query and documents to the Mistral model for response generation.
**Source Links**: If relevant documents are used, the response is appended with source links to the documents for user reference.

![5](https://bit.ly/4eKxT0Y)

![6](https://bit.ly/4fZfZZr)

**Figures show how query_rag() function uses mistral to take in queries and generate responses.**

Fallback Context Implementation

![Screenshot (56)](https://github.com/user-attachments/assets/afac4d19-c843-49b3-a22e-562abf65a491)

## 4. Usage
### Running the Application with Mistral Integration
To run the application locally with Mistral integrated, follow these steps:

**Clone the Repository**:

```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4.git  
cd csusb_fall2024_cse6550_team4  
```
**Build the Docker Image**: Build the Docker image as you normally would for the project:

```bash
docker build -t team4_chatbot .  
```
**Run the Docker Container**: Start the container:

```bash
docker run -d -p 19530:19530 -p 5004:5004 -p 6004:6004 --name chatbot team4_chatbot  
```
**Access the Streamlit Interface**: Open your browser and navigate to http://localhost:5004 to interact with the chatbot interface.

### Interacting with the Chatbot
Once the application is running, type your query into the input box. Mistral will be used to generate responses based on the query and retrieved documents from Milvus.

**Example Query**:

"What is software engineering?"

**Bot Response**:

"Software engineering is the application of engineering principles to software development..."

**Example of Query and Response Generation**
Here's an example of how the chatbot processes a query and generates a response:

**User Query**:
"What is modular training?"

**Bot Response**:
"Modular training is a form of learning that breaks content into smaller, manageable units or modules."

**Source Links**:
If relevant documents were used to generate the answer, source links (e.g., links to PDFs) would be appended.

### Integrating Mistral into RAG Workflow
Mistral is used in the Retrieval-Augmented Generation (RAG) workflow, where relevant documents are retrieved based on the user query, and Mistral is used to generate responses using those documents.

**Document Retrieval:** The first step is retrieving the most relevant documents from a vector store (such as Milvus) based on the query.

**Generate Response:** Once relevant context is retrieved, the generate_response() function generates a response using Mistral. The response can be enhanced by providing context from these documents.

## 5. Troubleshooting  

### 1. API Key Issues
If you encounter errors related to the API key, ensure that:

You have a valid API key.
The key is correctly set in the .env file under MISTRAL_API_KEY.
Check the environment variable with the following command:

```bash
echo $MISTRAL_API_KEY
```

### 2. Model Initialization Errors
If the Mistral model fails to load or you encounter an error during initialization:

Ensure the open-mistral package is installed.
Verify your API key is valid and properly set in the .env file.


### 3. Mistral Model Not Loading
Sometimes, the model may fail to load properly due to issues with the API connection or the model configuration.

**Symptoms**:

Error: Failed to load the Mistral model

Error: Connection error with Mistral API

Log Output: Mistral model initialization failed

**Solution**:

**Check Network Connection**: Ensure that your system has an active internet connection, as Mistral relies on external API calls.

**Verify API URL**: Check if the correct API endpoint URL is being used for Mistral, especially if you're using a custom endpoint or proxy.

**Check for Downtime**: Mistral's API might be down temporarily. Check their service status or wait for a few minutes and retry.

**Test API Key**: Ensure the API key is not restricted to certain IPs or regions. Test the key in a simple script to ensure it works.

### 4. No Response from Mistral
If Mistral generates no output or an empty response, it might be due to improper query formatting, timeout issues, or a misconfigured model.

**Symptoms**:

Error: Empty response ({})

Log Output: Response generation failed

Error: Timeout exceeded

**Solution**:

**Check Query Length**: Ensure that the input query is properly formatted and not too long. Mistral might fail to process excessively long inputs.

**Check Model Parameters**: Verify that the temperature and other model parameters are properly set. Extremely high or low temperatures can result in less meaningful responses.

**API Timeout**: If the query is too complex or the model is overloaded, the request might time out. You can try:

Lowering the complexity of the query.

Increasing the timeout setting, if configurable in your API integration.

### 5. API Rate Limiting
Mistral has rate limits on how many requests can be made within a specific time frame. If you exceed these limits, Mistral may return errors.

**Symptoms**:

Error: Rate limit exceeded

Response: “Too many requests in a given time.”

**Solution**:

**Rate Limiting**: Check Mistral’s documentation for rate limits. If your application exceeds the limit, implement rate-limiting logic or use exponential backoff to retry requests after a short delay.

**Reduce Requests**: Try to optimize how often the application sends requests to Mistral, especially if it’s making multiple queries in a short period.

### 6. Debugging Tips
**Model Response Not Generating**: If the response isn't generated, check for network connectivity issues or API key validity.

**Error Logs**: Always check the logs for specific error messages related to Mistral, which will help identify configuration or network issues.