## LangChain Documentation

 
## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

## Installation
### 1.Clone the Repository

  ```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4.git
```
###  2.Navigate to the Repository
Change directory to the cloned repository:
```bash
cd csusb_fall2024_cse6550_team4
```

In the repository open docker file to install LangChain

### 3.Install mamba
we are using mamba to install all the necessary packages 
```bash
RUN conda install -c conda-forge mamba -y
```
<img width="613" alt="Screenshot 2024-11-24 at 1 35 57 PM" src="https://github.com/user-attachments/assets/8693ac19-f1c9-4189-a595-1973a6c68fa0">


### 4.Create mamba enviornment
create the mamba enviornment called team4_env using python 3.11
```bash
RUN mamba create -n team4_env python=3.11 -y
```
<img width="623" alt="Screenshot 2024-11-24 at 1 36 14 PM" src="https://github.com/user-attachments/assets/f1e9033f-e291-4553-8d32-bb32c15bc65a">


### 5.Create requirements.txt
Add langchain and its packages into requirements file to install
```bash
langchain
langchain-community
langchain-huggingface
langchain-text-splitters
langchain-mistralai
sentence-transformers
transformers
```
<img width="507" alt="Screenshot 2024-11-24 at 1 37 06 PM" src="https://github.com/user-attachments/assets/67824dda-73a8-42f4-b00f-5923ef8f4aa6">



### 6.Copy requirements
The requirements.txt file is copied into the container, and all dependencies are installed using Mamba. 
```
COPY requirements.txt /app/requirements.txt
```
<img width="564" alt="Screenshot 2024-11-24 at 1 36 37 PM" src="https://github.com/user-attachments/assets/e5111ad1-2ddd-4aed-abc7-0cab14bc2c1b">


### 7.Install
mamba is used to install all the langchain and its dependencies
```bash
RUN mamba install --name team4_env --yes --file requirements.txt && mamba clean --all -f -y
```
<img width="830" alt="Screenshot 2024-11-24 at 1 36 49 PM" src="https://github.com/user-attachments/assets/5508fb91-c787-4a2c-a49a-451881a52939">


##  Configuration

### 1.Import necessary library's
```bash
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.schema import Document
from langchain_core.prompts import PromptTemplate
from langchain_mistralai.chat_models import ChatMistralAI
from langchain_milvus import Milvus
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain.chains import create_retrieval_chain
from langchain_huggingface import HuggingFaceEmbeddings
```
<img width="714" alt="Screenshot 2024-11-24 at 1 55 23 PM" src="https://github.com/user-attachments/assets/aebd7775-d5a4-4dad-8336-a1dcd765414f">


### 2.Set and Load enviornment variables
```bash
load_dotenv()
MISTRAL_API_KEY = os.getenv("MISTRAL_API_KEY")
```
<img width="641" alt="Screenshot 2024-11-24 at 1 55 30 PM" src="https://github.com/user-attachments/assets/231b448f-edb9-4958-8273-9543df71d870">

### 3.Setting Up the Embedding Function
```bash
def get_embedding_function():
    embedding_function = HuggingFaceEmbeddings(model_name=MODEL_NAME)
    return embedding_function
```
<img width="741" alt="Screenshot 2024-11-24 at 2 05 10 PM" src="https://github.com/user-attachments/assets/969d1133-c48e-41bb-8433-25d6fe0549f3">


### 4.Setting Up Milvus for Vector Storage
```bash
def create_vector_store(docs, embeddings, uri):
    # Create the directory if it does not exist
    head = os.path.split(uri)
    os.makedirs(head[0], exist_ok=True)

    # Connect to the Milvus database
    connections.connect("default",uri=uri)

....
```
<img width="777" alt="Screenshot 2024-11-24 at 2 04 49 PM" src="https://github.com/user-attachments/assets/f48526a8-41a2-4342-8e1a-c42814d7b2c3">


### 5.Set up the Retriever and Chain
```bash
retriever = ScoreThresholdRetriever(
    vector_store=vector_store,
    score_threshold=0.2,  # Minimum score threshold
    k=3  # Retrieve top 3 documents
)
```
<img width="959" alt="Screenshot 2024-11-24 at 2 04 17 PM" src="https://github.com/user-attachments/assets/7baed56f-d952-4c1b-acc2-ef9ce0ea707d">



## Implementation
### Initialize milvus
``` python

def initialize_milvus(uri, documents):
    embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
    vector_store = Milvus.from_documents(
        documents=documents,
        embedding=embeddings,
        collection_name="research_paper_chatbot",
        connection_args={"uri": uri},
    )
    return vector_store
```
<img width="671" alt="Screenshot 2024-11-24 at 2 53 57 PM" src="https://github.com/user-attachments/assets/26eb1999-7f84-4c0f-9cdf-e6f5d3f82edf">


### Create a prompt for the model
```bash
ROMPT_TEMPLATE = """
    Human: You are an AI assistant, and provides answers to questions by using fact based and statistical information when possible.
    Use the following pieces of information to provide a concise answer to the question enclosed in <question> tags.
    Only use the information provided in the <context> tags.
    If you don't know the answer, just say that you don't know, don't try to make up an answer.
    <context>
    {context}
    </context>

    <question>
    {input}
    </question>

    The response should be specific and use statistics or numbers when possible.

    Assistant:"""
```
<img width="1024" alt="Screenshot 2024-11-24 at 2 57 48 PM" src="https://github.com/user-attachments/assets/e3a8829d-0b15-4184-a3b5-6a3116e8cbc8">

### Text Splitter
Split documents into smaller, manageable chunks for efficient indexing.
Example:

``` python
text_splitter = RecursiveCharacterTextSplitter(
        # Constants for embedding and chunking
        chunk_size=2000,  # Split the text into chunks of 1000 characters
        chunk_overlap=200,  # Overlap the chunks by 300 characters
        is_separator_regex=False,  # Don't split on regex
    )
```
![Screenshot (81)](https://github.com/user-attachments/assets/bfce4dc9-9795-452e-9e8b-54e4be592fe7)

### Create the RAG chain
```python
document_chain = create_stuff_documents_chain(model, prompt)
print("Document Chain Created")

retrieval_chain = create_retrieval_chain(retriever, document_chain)
print("Retrieval Chain Created")

# Get relevant documents
relevant_docs = retriever.get_relevant_documents(query)
print(f"Relevant Documents: {relevant_docs}")

# Generate response
response = retrieval_chain.invoke({"input": query})
response_text = response.get("answer", "No answer found.")
```
<img width="865" alt="Screenshot 2024-11-24 at 2 57 30 PM" src="https://github.com/user-attachments/assets/cdcf6d54-e972-4d40-9328-5235f9e48ebd">


### Initialize mistral model
``` python
model = ChatMistralAI(model='open-mistral-7b', api_key=MISTRAL_API_KEY, temperature=0.2)
print("Model Loaded")
prompt = create_prompt()
```
<img width="914" alt="Screenshot 2024-11-24 at 2 57 06 PM" src="https://github.com/user-attachments/assets/28f5c8fb-5476-46d3-976d-0ea3983a1c76">


### Usage
   
#### 1. Loading Environment Variables
```python
from dotenv import load_dotenv
load_dotenv()
MISTRAL_API_KEY = os.getenv("MISTRAL_API_KEY")
```
Usage: This section loads environment variables, which may include API keys or configuration settings necessary for the application.

![Screenshot 2024-11-01 230639](https://github.com/user-attachments/assets/4e21f4f9-f11c-4b6b-a441-ba26700430a2)

#### 2. Define Constants for Milvus and Model
```python
MILVUS_URI = "./milvus/milvus_vector.db"
MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"
```

#### 3. Creating Embeddings
```python
from langchain_huggingface import HuggingFaceEmbeddings
MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"

def get_embedding_function():
    """
    returns embedding function for the model
    """
    embedding_function = HuggingFaceEmbeddings(model_name=MODEL_NAME)
    return embedding_function
```
Usage: This code creates an embedding function using a pre-trained model from Hugging Face, transforming text into vector representations for later retrieval.

![Screenshot 2024-11-01 230713](https://github.com/user-attachments/assets/5ee13da4-4281-4551-bf0b-89cb9336448d)

#### 4. Retrieval-Augmented Generation (RAG)
```python
def query_rag(query):
    
    # Define the model
    model = ChatMistralAI(model='open-mistral-7b', api_key=MISTRAL_API_KEY, temperature=0.2)
    print("Model Loaded")
    ....
```
<img width="870" alt="Screenshot 2024-11-24 at 3 27 09 PM" src="https://github.com/user-attachments/assets/fd213f4f-2698-4122-a6b6-5e94ac12ac72">

Usage: This initializes a conversational AI model and creates a document chain that combines the model with the defined prompt for generating answers.


#### 5. Create a Prompt Template
```python
ROMPT_TEMPLATE = """
    Human: You are an AI assistant, and provides answers to questions by using fact based and statistical information when possible.
    Use the following pieces of information to provide a concise answer to the question enclosed in <question> tags.
    Only use the information provided in the <context> tags.
    If you don't know the answer, just say that you don't know, don't try to make up an answer.
    <context>
    {context}
    </context>

    <question>
    {input}
    </question>

    The response should be specific and use statistics or numbers when possible.

    Assistant:"""
```
<img width="1024" alt="Screenshot 2024-11-24 at 2 57 48 PM" src="https://github.com/user-attachments/assets/dbd64c4e-d405-48cf-a625-042e1b83937f">


#### 6. Create Document Chain
```python
document_chain = create_stuff_documents_chain(model, prompt)
print("Document Chain Created")
```


![Screenshot 2024-11-01 233003](https://github.com/user-attachments/assets/596a36c7-3e83-44e5-afdc-a9d7b8acb821)
*Usage*: Combines the AI model and the prompt template to create a document chain for generating responses.

#### 7. Create Retrieval Chain
```python
retrieval_chain = create_retrieval_chain(retriever, document_chain)
print("Retrieval Chain Created")
```
![Screenshot 2024-11-01 233031](https://github.com/user-attachments/assets/1cddd37a-99e5-43a8-8015-c86938ceced6)

*Usage*: Establishes a retrieval chain that connects the retriever with the document chain for effective document retrieval and answer generation.

### *Troubleshooting*
### Document Retrieval Failures
## Solutions
Adjust Score Threshold: Lower or raise the threshold in the retriever
``` python 
retriever = ScoreThresholdRetriever(score_threshold=0.1)
```
![Screenshot (114)](https://github.com/user-attachments/assets/ae363f2d-ef53-4c0c-bfd0-9ccd733fa13a)
### Check Embeddings: Ensure the embeddings function matches your model
``` python
HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
```
![Screenshot (115)](https://github.com/user-attachments/assets/49ff099c-3bb4-48a0-86e6-cf3c464f72f3)
### Check Mistral API: Test API connectivity and key validity
```python
curl -H "Authorization: Bearer <API_KEY>" https://mistral.ai/api/v1
```
![Screenshot (116)](https://github.com/user-attachments/assets/0d1cb3ac-fdac-4bfc-9dc7-5d47255717bd)
ntent for doc in relevant_docs])
### Check API Connectivity: Verify Mistral API key and connectivity
``` bash
curl -H "Authorization: Bearer <MISTRAL_API_KEY>" https://mistral.ai/api/v1
```
![Screenshot (117)](https://github.com/user-attachments/assets/60af32a9-0e83-41b1-bd68-9d64bc28f81c)
### Problem: Similarity Search Fails
Symptom: Errors like Error during similarity search
Cause: Issues with embeddings or document structure
### Solution:
### Confirm the embedding function is initialized correctly
``` python
embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
```
![Screenshot (123)](https://github.com/user-attachments/assets/225c95bd-35d8-4fe6-993d-15139ae2b678)




##### Common Errors and Solutions

- *API Key Issues*: Ensure your API keys are correct and have necessary permissions.
- *Dependency Conflicts*: Manage your libraries within virtual environments to avoid version conflicts.
- *Memory Issues*: If the model fails to remember context, check your memory implementation.

##### Debugging Tips

- *Log Outputs*: Print intermediate outputs to understand where issues are arising.
- *Check API Limits*: Be aware of any rate limits imposed by the APIs you are using.
- *Use Assertions*: Implement assertions in your code to catch unexpected behavior early.
