## LangChain Documentation

## Table of Contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)

### Detailed Sections

### *Installation*
   *Requirements*
     - Ensure you have Python (3.7+) installed on your system.
     - Check for necessary libraries and dependencies.
   *Installation Steps*
     - Use pip to install LangChain:
       ```bash
       pip install langchain
       ```
![WhatsApp Image 2024-10-16 at 11 45 56 PM](https://github.com/user-attachments/assets/0701429c-e42d-446d-ab18-1c825fc3defc)

![WhatsApp Image 2024-10-14 at 1 27 23 AM](https://github.com/user-attachments/assets/68fcec44-ab2b-4a56-9bbf-bdf81e520d30)

![WhatsApp Image 2024-10-14 at 1 26 40 AM](https://github.com/user-attachments/assets/91e1f7f0-9719-45f5-b667-4ec3571e8bfa)

   - *Verification*
     - After installation, verify by importing LangChain in a Jupyter Notebook:
```bash
      from langchain_community.1lms import Ollama
      11m = Ollama (mode1="]lama2" )
```
![WhatsApp Image 2024-10-14 at 1 24 42 AM](https://github.com/user-attachments/assets/2484579c-2b56-446f-a34c-1a358c78e7b6)
      
### *Configuration*

##### Setting Up Environment Variables

To connect with various language models, create a .env file in your project directory containing necessary environment variables:
 ```bash
plaintext
OPENAI_API_KEY=your_openai_api_key
FAISS_INDEX_PATH=your_faiss_index_path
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


### *Implementation*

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

#### 2. Creating Embeddings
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

#### 3. Retrieval-Augmented Generation (RAG)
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

#### 4. Document Loading and Processing
```bash
python
from langchain_community.document_loaders import WebBaseLoader

def load_documents_from_web():
    documents = []
    for url in CORPUS_SOURCE:
        loader = WebBaseLoader(url)
        ...
```
Usage: This utilizes the WebBaseLoader to load documents from specified URLs, gathering information for the RAG system.

#### 5. Splitting Documents
```bash
python
from langchain_text_splitters import RecursiveCharacterTextSplitter

def split_documents(documents):
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=2000,
        chunk_overlap=200,
        is_separator_regex=False,
    )
    docs = text_splitter.split_documents(documents)
    return docs
```
Usage: This code splits the loaded documents into smaller chunks to make them easier to process and retrieve relevant information.

#### 6. Vector Store Integration
```bash
python
from langchain_milvus import Milvus
from pymilvus import connections, utility

def create_vector_store(docs, embeddings, uri):
    ...
    vector_store = Milvus.from_documents(
        documents=docs,
        embedding=embeddings,
        collection_name="research_paper_chatbot",
        connection_args={"uri": uri},
        drop_old=True,
    )
```
Usage: This connects to a Milvus database to create or load a vector store that holds the document embeddings for efficient retrieval.

#### 7. Prompt Creation
```bash
python
from langchain_core.prompts import PromptTemplate

def create_prompt():
    PROMPT_TEMPLATE = """
    Human: You are an AI assistant...
    """
    prompt = PromptTemplate(
        template=PROMPT_TEMPLATE, input_variables=["context", "question"]
    )
    return prompt
```
Usage: This defines a prompt template that formats user queries and context for the AI model's response.

#### 8. Error Handling
```bash
python
from requests.exceptions import HTTPError
from httpx import HTTPStatusError

try:
    response = retrieval_chain.invoke({"input": f"{query}"})
except HTTPStatusError as e:
    print(f"HTTPStatusError: {e}")
```
Usage: This includes error handling for HTTP errors that may occur when querying the AI model, ensuring the system can gracefully handle issues

#### 9. Creating and Managing Retrieval Chains
```bash
python
from langchain.chains import create_retrieval_chain

retrieval_chain = create_retrieval_chain(retriever, document_chain)
```
Usage: This code creates a retrieval chain that connects the retriever (which fetches relevant documents) and the document chain (which generates responses). This is essential in the RAG architecture to leverage both retrieval and generation capabilities.

#### 10. Loading Existing Vector Store
```bash
python
def load_exisiting_db(uri=MILVUS_URI):
    ...
    vector_store = Milvus(
        collection_name="research_paper_chatbot",
        embedding_function=get_embedding_function(),
        connection_args={"uri": uri},
    )
```
Usage: This function loads an existing vector store from a Milvus database. It demonstrates how to retrieve and use previously stored embeddings and information, which is crucial for maintaining continuity in the application.

#### 11. Document Splitting Logic
```bash
python
def split_documents(documents):
    ...
    docs = text_splitter.split_documents(documents)
```
Usage: The split_documents function shows how LangChain's RecursiveCharacterTextSplitter is utilized to divide large documents into smaller, manageable pieces. This enables better indexing and retrieval of information during query processing.

#### 12. Handling Multiple Sources in Responses
```bash
python
max_relevant_sources = 4  # number of sources at most to be added to the response
for i in range(max_relevant_sources):
    ...
    source = response["context"][i].metadata["source"]
```
Usage: This code snippet demonstrates how to extract and format multiple sources from the retrieved documents. It enhances the response by providing users with references, thereby improving transparency and trust in the generated answers.

#### 13. Custom Prompt Logic
```bash
python
def create_prompt():
    ...
    prompt = PromptTemplate(
        template=PROMPT_TEMPLATE, input_variables=["context", "question"]
    )
```
Usage: The create_prompt function illustrates how to create a custom prompt using PromptTemplate. This flexibility allows the developer to define how input should be formatted for the AI model, tailoring the interaction to specific requirements.

#### 14. Document Loading Error Handling
```bash
python
try:
    loaded_docs = loader.load()
    documents.extend(loaded_docs)  # Add loaded documents to the main list
except Exception as e:
    print(f"Failed to load documents from {url}: {e}")
```
Usage: This code shows how to handle exceptions when loading documents using LangChain’s loaders. This is important for ensuring that the application can gracefully handle issues such as network problems or inaccessible URLs.

#### 15. Initializing and Connecting to Milvus
```bash
python
connections.connect("default", uri=uri)
```
Usage: This line demonstrates how to establish a connection to the Milvus database, which is crucial for managing vector storage and retrieval. It highlights the integration of LangChain with external databases for enhanced functionality.

  

  
### *Troubleshooting*

##### Common Errors and Solutions

- *API Key Issues*: Ensure your API keys are correct and have necessary permissions.
- *Dependency Conflicts*: Manage your libraries within virtual environments to avoid version conflicts.
- *Memory Issues*: If the model fails to remember context, check your memory implementation.

##### Debugging Tips

- *Log Outputs*: Print intermediate outputs to understand where issues are arising.
- *Check API Limits*: Be aware of any rate limits imposed by the APIs you are using.
- *Use Assertions*: Implement assertions in your code to catch unexpected behavior early.
