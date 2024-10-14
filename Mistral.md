## Installation

### Prerequisites:

-   Python: Confirm that Python 3.11 is installed.
-   Pip: Ensure that pip is available for managing Python packages.
-   FAISS: Install FAISS for vector similarity search functionality.
-   Mistral AI: Access to the Mistral API is necessary for text generation.

### Required Packages:

Install the necessary dependencies:

pip install langchain langchain-mistralai faiss-cpu python-dotenv

### Setting Up Environment Variables:

Create a ⁠ .env ⁠ file in your project’s root directory with the following:


MISTRAL_API_KEY=<your-mistral-api-key>

![Screenshot (17)](https://github.com/user-attachments/assets/62559f8e-d7c6-4d91-b2a6-8066698c1a45)

This API key is used to authenticate requests to the Mistral API.

----------

## Configuration

### Setting Up FAISS for Document Retrieval:

1.  Load documents from the directory

**What it means**: This step involves reading text files from a specific folder on your computer (in this case, the folder is named data/textbook).

**Why it's important**: You need to gather all the text data you want to work with, such as textbooks or articles, so you can analyze or search through it later.

2.  Create a FAISS vector store to embed documents for fast retrieval.

**What it means**: FAISS (Facebook AI Similarity Search) is a library designed to help you quickly search for similar items in large datasets. In this step, you will convert your text documents into numerical representations (vectors) that FAISS can work with.

**Why it's important**: Storing documents as vectors allows for efficient searching and retrieval. When you want to find documents similar to a query, FAISS can quickly compare vectors rather than the original text, which speeds up the process significantly.

Example code to load and configure FAISS:

from document_loading import (
    load_documents_from_directory,
    load_or_create_faiss_vector_store,
    get_hybrid_retriever
)

document_path = "data/textbook"
documents = load_documents_from_directory(document_path)
faiss_store = load_or_create_faiss_vector_store(documents, "pdf_collection", "faiss_indexes")


![image](https://github.com/user-attachments/assets/76c82160-74c5-4eb3-8587-0a433508b2b8)

![image](https://github.com/user-attachments/assets/d2282b03-6228-41fd-ade2-8ac60ff8be8e)

### Mistral API Configuration:

To configure the Mistral AI model, load the API key and set parameters like ⁠ temperature ⁠ and ⁠ max_tokens ⁠:


⁠ from langchain_mistralai import ChatMistralAI

def load_llm_api():
    api_key = os.getenv("MISTRAL_API_KEY")
    return ChatMistralAI(
        model="open-mistral-7b",
        mistral_api_key=api_key,
        temperature=0.2,
        max_tokens=256,
        top_p=0.4
    )
 ⁠   

![image](https://github.com/user-attachments/assets/2dc54a91-b284-4d8e-b8eb-8843156663da)

## Implementation

### Document Retrieval Chain:

The system combines document retrieval (using FAISS) with Mistral AI for generating answers. The retriever fetches relevant documents based on the input query.

Example code to create a hybrid retriever:

retriever = get_hybrid_retriever(
    documents=documents,
    vector_store=faiss_store, 
    k=15  # Number of documents to retrieve
)


![image](https://github.com/user-attachments/assets/50b3fc87-cff4-44e0-8c41-c8798ba92e2b)

### Mistral Model Chain:

The Mistral model generates answers by processing the retrieved documents along with the user’s query:

⁠ from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate

system_prompt = """
    You are an assistant for question-answering tasks.
    Use the following retrieved context to answer the question.
    {context}
"""
prompt = ChatPromptTemplate.from_messages([("system", system_prompt), ("human", "{input}")])

def chat_completion(question):
    question_answer_chain = create_stuff_documents_chain(llm, prompt)
    rag_chain = create_retrieval_chain(retriever, question_answer_chain)
    response = rag_chain.invoke({"input": question})
    return response['answer']
    ⁠

![image](https://github.com/user-attachments/assets/0a8c0dd4-2eeb-4bca-ae61-12a544c16116)

----------

## Usage

### Querying the Model:

Once the RAG system is set up, you can easily query the model using the ⁠ chat_completion ⁠ function. Example usage:

question = "What are the key principles of quantum mechanics?"
response = chat_completion(question)
print(response)


![image](https://github.com/user-attachments/assets/d24c813c-70f5-46c5-89b7-c34c7aec2cd8)

This will retrieve the most relevant documents and generate a concise answer based on the Mistral AI model.

### Adding Additional Configuration:

You can further configure the LLM by adjusting parameters like ⁠ temperature ⁠ and ⁠ top_p ⁠ to control output randomness and diversity.

----------

## Troubleshooting

### Common Issues:

-   Missing API Key: Ensure your ⁠ .env ⁠ file contains a valid ⁠ MISTRAL_API_KEY ⁠. If not found, the system will raise an error:
    

    
⁠     ValueError: "MISTRAL_API_KEY not found in .env"
     ⁠
    
-   Document Retrieval Fails: If the FAISS index is not created properly or documents aren't loaded:
    
    -   Verify the ⁠ document_path ⁠ is correct.
![image](https://github.com/user-attachments/assets/6b542abc-3192-4193-8c97-ec6540a75550)

    -   Check if FAISS and required Python packages are installed correctly.
![image](https://github.com/user-attachments/assets/68934b8b-0deb-4dce-a8fb-78b477f87f47)

-   API Key Authentication Fails: Double-check your Mistral API key validity by logging into the Mistral platform and verifying token usage.
    

### Debugging:

-   Logging Output: Add print statements or logging within the ⁠ chat_completion ⁠ function to see real-time interactions between retrieval and generation.
-   Token Limits: Ensure that ⁠ max_tokens ⁠ is not set too low to avoid cutting off answers. Adjust accordingly based on the query length.
## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Usage](#usage)
4. [Troubleshooting](#troubleshooting)
5. [Resources](#resources)

## Installation
### Prerequisites:

To successfully set up Mistral, ensure the following requirements are met:

- **Python**: Install Python version 3.11 or higher.
- **Pip**: Ensure that pip is installed for managing Python packages.
- **FAISS**: Install FAISS for vector-based similarity search capabilities.
- **Mistral API**: Access to the Mistral API is required for text generation functionalities.

### Required Packages:

Install the necessary dependencies:

pip install langchain langchain-mistralai faiss-cpu python-dotenv

### Setting Up Environment Variables:

Create a ⁠ .env ⁠ file in your project’s root directory with the following:


MISTRAL_API_KEY=<your-mistral-api-key>

![Screenshot (17)](https://github.com/user-attachments/assets/b60f8da4-1d2b-4a9c-b89c-7454db837b5c)

This API key is used to authenticate requests to the Mistral API.

----------

## Configuration

### Setting Up FAISS for Document Retrieval:

1.  Load documents from the directory (⁠ data/textbook ⁠ in this example).
2.  Create a FAISS vector store to embed documents for fast retrieval.

Example code to load and configure FAISS:


from document_loading import (
    load_documents_from_directory,
    load_or_create_faiss_vector_store,
    get_hybrid_retriever
)

document_path = "data/textbook"
documents = load_documents_from_directory(document_path)
faiss_store = load_or_create_faiss_vector_store(documents, "pdf_collection", "faiss_indexes")

![image](https://github.com/user-attachments/assets/76c82160-74c5-4eb3-8587-0a433508b2b8)

![image](https://github.com/user-attachments/assets/d2282b03-6228-41fd-ade2-8ac60ff8be8e)

### Mistral API Configuration:

To configure the Mistral AI model, load the API key and set parameters like ⁠ temperature ⁠ and ⁠ max_tokens ⁠:


⁠ from langchain_mistralai import ChatMistralAI

def load_llm_api():
    api_key = os.getenv("MISTRAL_API_KEY")
    return ChatMistralAI(
        model="open-mistral-7b",
        mistral_api_key=api_key,
        temperature=0.2,
        max_tokens=256,
        top_p=0.4
    )
 ⁠   

![image](https://github.com/user-attachments/assets/2dc54a91-b284-4d8e-b8eb-8843156663da)

## Implementation

### Document Retrieval Chain:

The system combines document retrieval (using FAISS) with Mistral AI for generating answers. The retriever fetches relevant documents based on the input query.

Example code to create a hybrid retriever:

retriever = get_hybrid_retriever(
    documents=documents,
    vector_store=faiss_store, 
    k=15  # Number of documents to retrieve
)


![image](https://github.com/user-attachments/assets/50b3fc87-cff4-44e0-8c41-c8798ba92e2b)

### Mistral Model Chain:

The Mistral model generates answers by processing the retrieved documents along with the user’s query:

⁠ from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate

system_prompt = """
    You are an assistant for question-answering tasks.
    Use the following retrieved context to answer the question.
    {context}
"""
prompt = ChatPromptTemplate.from_messages([("system", system_prompt), ("human", "{input}")])

def chat_completion(question):
    question_answer_chain = create_stuff_documents_chain(llm, prompt)
    rag_chain = create_retrieval_chain(retriever, question_answer_chain)
    response = rag_chain.invoke({"input": question})
    return response['answer']
    ⁠

![image](https://github.com/user-attachments/assets/0a8c0dd4-2eeb-4bca-ae61-12a544c16116)

----------

## Usage

### Querying the Model:

Once the RAG system is set up, you can easily query the model using the ⁠ chat_completion ⁠ function. Example usage:

question = "What are the key principles of quantum mechanics?"
response = chat_completion(question)
print(response)


![image](https://github.com/user-attachments/assets/d24c813c-70f5-46c5-89b7-c34c7aec2cd8)

This will retrieve the most relevant documents and generate a concise answer based on the Mistral AI model.

### Adding Additional Configuration:

You can further configure the LLM by adjusting parameters like ⁠ temperature ⁠ and ⁠ top_p ⁠ to control output randomness and diversity.

----------

## Troubleshooting

### Common Issues:

-   Missing API Key: Ensure your ⁠ .env ⁠ file contains a valid ⁠ MISTRAL_API_KEY ⁠. If not found, the system will raise an error:
    

    
⁠     ValueError: "MISTRAL_API_KEY not found in .env"
     ⁠
    
-   Document Retrieval Fails: If the FAISS index is not created properly or documents aren't loaded:
    
    -   Verify the ⁠ document_path ⁠ is correct.
![image](https://github.com/user-attachments/assets/6b542abc-3192-4193-8c97-ec6540a75550)

    -   Check if FAISS and required Python packages are installed correctly.
![image](https://github.com/user-attachments/assets/68934b8b-0deb-4dce-a8fb-78b477f87f47)

-   API Key Authentication Fails: Double-check your Mistral API key validity by logging into the Mistral platform and verifying token usage.
    

### Debugging:

-   Logging Output: Add print statements or logging within the ⁠ chat_completion ⁠ function to see real-time interactions between retrieval and generation.
-   Token Limits: Ensure that ⁠ max_tokens ⁠ is not set too low to avoid cutting off answers. Adjust accordingly based on the query length.

