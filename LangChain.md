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
### ector Store Initialization
``` python
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_milvus import Milvus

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
![Screenshot (112)](https://github.com/user-attachments/assets/8e85f440-6d1c-4d12-806c-1e798fdfddcc)

### Custom Retriever
The ScoreThresholdRetriever filters documents based on a similarity score
```python
from langchain.schema import BaseRetriever
from typing import List, Any

class ScoreThresholdRetriever(BaseRetriever):
    vector_store: Any
    score_threshold: float = 0.1
    k: int = 3

    def get_relevant_documents(self, query: str) -> List[Any]:
        docs_and_scores = self.vector_store.similarity_search_with_score(query, k=self.k)
        relevant_docs = [doc for doc, score in docs_and_scores if self._normalize_score(score) >= self.score_threshold]
        return relevant_docs

    @staticmethod
    def _normalize_score(score):
        max_distance = 1.414  # Adjust based on your metric
        return 1 - (score / max_distance)
```
![Screenshot (113)](https://github.com/user-attachments/assets/369d1ac0-067e-451e-9150-e97b8845f0ef)

### Text Splitter
Split documents into smaller, manageable chunks for efficient indexing.
Example:

``` python
from langchain.text_splitter import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(documents)
```
![Screenshot (81)](https://github.com/user-attachments/assets/bfce4dc9-9795-452e-9e8b-54e4be592fe7)

Embeddings and Vector Storage
Create embeddings using a pre-trained model and store them in a vector database.
Example:
```
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Milvus

embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
vector_store = Milvus.from_documents(docs=chunks, embedding=embeddings, collection_name="langchain_project")
```
![Screenshot (79)](https://github.com/user-attachments/assets/f622077b-fa6d-47ac-aa09-af71502a50f0)

Question Answering
Retrieve relevant chunks and generate responses using an LLM.
Example:
```from langchain.chains import RetrievalQA
from langchain.llms import OpenAI

retriever = vector_store.as_retriever()
qa_chain = RetrievalQA(llm=OpenAI(api_key=os.getenv("OPENAI_API_KEY")), retriever=retriever)
response = qa_chain.run("What is the main topic of the document?")
print(response)
``` 
![Screenshot (80)](https://github.com/user-attachments/assets/b4076ca4-7a40-42e0-9b0b-9be4d4cbc5db)

### Usage
### Step-by-Step Guide
Start Vector Database
If using a vector database like Milvus, ensure it is running:

```bash
docker start milvus
```
Index Documents
Run the following script to process and index your documents:

```bash
python main.py --index
```
Query the System
To interact with the chatbot, use the query functionality:

```bash
python main.py --query "Explain the findings of the first document."
```


python
Copy code

```

##### Configuring Language Model Parameters

You can adjust settings such as model size, temperature, and maximum tokens to optimize model performance according to your specific use case. For example:
 ```bash
python
model_parameters = {
    "temperature": 0.7,
    "max_length": 150,
}
```

![Screenshot 2024-10-16 223934](https://github.com/user-attachments/assets/c133b185-77ff-47f7-8f01-ecb9070f2bbf)


##### Customizing Prompt Templates

Create and modify prompt templates to shape the responses of the language model. This allows for more controlled interactions:
 ```bash
python
from langchain.prompts import PromptTemplate

template = PromptTemplate(input_variables=["input_text"], template="Explain the following concept: {input_text}")
```

![Screenshot 2024-10-16 224538](https://github.com/user-attachments/assets/78d1d637-6f12-4554-ab83-de0702407261)


##### Creating a Basic Application

Follow these steps to build a simple application using LangChain components:

1. *Set Up the Language Model*:
 ```bash
   python
   from langchain import HuggingFacePipeline
   from transformers import pipeline

   generator = pipeline('text-generation', model='gpt2')
   llm = HuggingFacePipeline(pipeline=generator)
```   

![Screenshot 2024-10-16 224734](https://github.com/user-attachments/assets/242def6b-ee48-4aab-8bc5-480047852021)


2. *Define a Prompt Template*:
 ```bash
   python
   prompt = PromptTemplate(input_variables=["question"], template="You are an intelligent assistant. Answer: {question}")
```   

![Screenshot 2024-10-16 224927](https://github.com/user-attachments/assets/07ba7741-6b31-4354-a315-7dd85af39180)


3. *Create an LLM Chain*:
 ```bash
   python
   from langchain.chains import LLMChain

   llm_chain = LLMChain(llm=llm, prompt=prompt)
```   
![image](https://github.com/user-attachments/assets/edf186fe-fc54-4406-a50e-fdae9b7083fa)

4. *Run a Query*:
 ```bash
   python
   question = "What is the difference between artificial intelligence and machine learning?"
   response = llm_chain.run(question)
   print(response)
```   
![WhatsApp Image 2024-10-14 at 12 47 17 PM](https://github.com/user-attachments/assets/293819e5-3603-4e4a-a0a8-58f8219e3258)

##### Utilizing Chains and Agents

Learn to create complex interactions by chaining multiple actions together. For instance, you can implement a sequence of responses based on user inputs.

##### Integrating Data Sources

LangChain allows for connection with various external data sources such as APIs and databases. This can significantly enhance the capabilities of your application by retrieving real-time data or storing conversation histories.


### *Usage*

##### Common Use Cases

LangChain can be used for various applications, including:

- *Chatbots*: Interactive systems that provide user support or information.
- *Content Generation*: Automated writing tools for articles, blogs, and more.
- *Data Analysis*: Extracting insights from large datasets using natural language queries.

##### Sample Code Snippets

Here are some ready-to-use examples demonstrating different functionalities:

- *Basic Chatbot Example*:
  python
  # Code for your basic chatbot setup
  

- *Document Retrieval Example Using FAISS*:
 ```bash
  python
  from langchain.vectorstores import FAISS

  faiss_index = FAISS(embedding_function=embeddings)
  faiss_index.add_documents(["Document 1 content", "Document 2 content"])
 ``` 

![Screenshot 2024-10-16 225111](https://github.com/user-attachments/assets/cce08489-7599-4f5b-b325-9f963b5aa223)


##### Best Practices for Prompt Engineering

- *Be Specific*: Clear and concise prompts yield better responses.
- *Iterate*: Experiment with different prompt structures to find the most effective ones.
- *Context Matters*: Providing sufficient context can help the model generate more relevant outputs.
   
#### 1. Loading Environment Variables
```bash
python
from dotenv import load_dotenv
load_dotenv()
MISTRAL_API_KEY = os.getenv("MISTRAL_API_KEY")
```
Usage: This section loads environment variables, which may include API keys or configuration settings necessary for the application.

![Screenshot 2024-11-01 230639](https://github.com/user-attachments/assets/4e21f4f9-f11c-4b6b-a441-ba26700430a2)

#### 2. Define Constants for Milvus and Model
```bash
python
MILVUS_URI = "./milvus/milvus_vector.db"
MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"
```

#### 3. Creating Embeddings
```bash
python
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
```bash
python
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_mistralai.chat_models import ChatMistralAI

def query_rag(query):
    # Define the model
    model = ChatMistralAI(model='open-mistral-7b')
    ...
    document_chain = create_stuff_documents_chain(model, prompt)
```
Usage: This initializes a conversational AI model and creates a document chain that combines the model with the defined prompt for generating answers.

![Screenshot 2024-11-01 230927](https://github.com/user-attachments/assets/426f681c-a913-4132-89bd-4319cc56ab3b)

#### 5. Create a Prompt Template
```
python
prompt = create_prompt()
```
*Usage*: Calls the create_prompt function to create a structured prompt template for the AI model.

![Screenshot 2024-11-01 232846](https://github.com/user-attachments/assets/852ba1c4-519b-40a6-a9b5-0680570f517a)

#### 6. Load the Vector Store and Create the Retriever
```bash
python
vector_store = load_exisiting_db(uri=MILVUS_URI)
retriever = vector_store.as_retriever()
```
*Usage*: Loads an existing vector store from Milvus and creates a retriever to fetch relevant documents.

![Screenshot 2024-11-01 232917](https://github.com/user-attachments/assets/675d18f4-5ca0-4223-b169-5501d9300e9b)

#### 7. Create Document Chain
```bash
python
document_chain = create_stuff_documents_chain(model, prompt)
print("Document Chain Created")
```
*Usage*: Combines the AI model and the prompt template to create a document chain for generating responses.

![Screenshot 2024-11-01 233003](https://github.com/user-attachments/assets/596a36c7-3e83-44e5-afdc-a9d7b8acb821)

#### 8. Create Retrieval Chain
```bash
python
retrieval_chain = create_retrieval_chain(retriever, document_chain)
print("Retrieval Chain Created")
```
*Usage*: Establishes a retrieval chain that connects the retriever with the document chain for effective document retrieval and answer generation.

![Screenshot 2024-11-01 233031](https://github.com/user-attachments/assets/1cddd37a-99e5-43a8-8015-c86938ceced6)

#### 9. Invoke the Retrieval Chain
```bash
python
response = retrieval_chain.invoke({"input": f"{query}"})
```
*Usage*: Executes the retrieval chain with the user query to generate a response based on retrieved context.

![Screenshot 2024-11-01 233604](https://github.com/user-attachments/assets/c9c21197-2e5c-4fcf-b450-6bc78463da29)

#### 10. Extract and Format Sources
```bash
python
for i in range(max_relevant_sources):
    source = response["context"][i].metadata["source"]
```
*Usage*: Extracts metadata sources from the retrieved documents to enhance the response with references.

![Screenshot 2024-11-01 233707](https://github.com/user-attachments/assets/cbfe7e17-a1a8-4b14-9924-75f62bfa5dd4)

#### 11. Define the Prompt Template
```bash
python
def create_prompt():
    PROMPT_TEMPLATE = """
    Human: You are an AI assistant...
    """
    prompt = PromptTemplate(
        template=PROMPT_TEMPLATE, input_variables=["context", "question"]
    )
```
*Usage*: Defines a prompt template for structuring responses from the AI assistant.

![Screenshot 2024-11-01 233825](https://github.com/user-attachments/assets/8f3ecfe6-9e51-49a9-a639-15d929982d27)

#### 12. Initialize Milvus Database
```bash
python
def initialize_milvus(uri: str=MILVUS_URI):
    embeddings = get_embedding_function()
```
*Usage*: Prepares to load documents and set up the Milvus database for storing embeddings.

![Screenshot 2024-11-01 233915](https://github.com/user-attachments/assets/06b01eef-84bf-4ee9-ae75-b8b549837682)

#### 13. Load Documents from the Web
```bash
python
def load_documents_from_web():
    for url in CORPUS_SOURCE:
        loader = WebBaseLoader(url)
```
*Usage*: Uses WebBaseLoader to fetch documents from specified URLs for processing.

![Screenshot 2024-11-01 234037](https://github.com/user-attachments/assets/a61ac9f1-6a84-468d-ab6b-e385cd41dd1f)

#### 14. Split Documents into Chunks
```bash
python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=2000,
    chunk_overlap=200,
)
```
*Usage*: Initializes a text splitter to divide documents into manageable chunks for better retrieval and processing.

![Screenshot 2024-11-01 234130](https://github.com/user-attachments/assets/40da1186-953d-48a8-8027-d466078b0a5f)

#### 15. Create or Load Vector Store
```bash
python
def create_vector_store(docs, embeddings, uri):
    vector_store = Milvus.from_documents(
        documents=docs,
        embedding=embeddings,
        ...
    )
```
*Usage*: Creates a new vector store from the provided documents or loads an existing one.

#### 16. Load Existing Vector Store
```bash
python
def load_exisiting_db(uri=MILVUS_URI):
    vector_store = Milvus(
        collection_name="research_paper_chatbot",
        embedding_function=get_embedding_function(),
        connection_args={"uri": uri},
    )
```
*Usage*: Loads an existing vector store from the Milvus database to access previously stored embeddings.

![Screenshot 2024-11-01 234321](https://github.com/user-attachments/assets/c2d83e95-beb7-4549-9594-bf17144a42f7)

  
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



##### Common Errors and Solutions

- *API Key Issues*: Ensure your API keys are correct and have necessary permissions.
- *Dependency Conflicts*: Manage your libraries within virtual environments to avoid version conflicts.
- *Memory Issues*: If the model fails to remember context, check your memory implementation.

##### Debugging Tips

- *Log Outputs*: Print intermediate outputs to understand where issues are arising.
- *Check API Limits*: Be aware of any rate limits imposed by the APIs you are using.
- *Use Assertions*: Implement assertions in your code to catch unexpected behavior early.
