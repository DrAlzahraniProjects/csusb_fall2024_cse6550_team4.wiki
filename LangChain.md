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

##### *PyPDFDirectoryLoader*
   - *Description*: The PyPDFDirectoryLoader class is used to load PDF documents from a specified directory.

![WhatsApp Image 2024-10-25 at 11 40 28 PM (1)](https://github.com/user-attachments/assets/d2c2a654-206b-4948-a03b-befcac8c95ec)

##### *Document*
   - *Description*: The Document class represents a text document within the LangChain framework.

![WhatsApp Image 2024-10-25 at 11 40 28 PM (2)](https://github.com/user-attachments/assets/ed2af5d4-d62f-4f3b-b630-cf427edf62d6)
 
##### *HuggingFaceEmbeddings*
   - *Description*: The HuggingFaceEmbeddings class provides an interface to generate embeddings for documents and queries using models from the Hugging Face Transformers library.

![WhatsApp Image 2024-10-25 at 11 40 28 PM](https://github.com/user-attachments/assets/6b97f4b4-52eb-417e-a9f3-26f8f645f5f0)
 
##### *FAISS*
   - *Description*: FAISS (Facebook AI Similarity Search) is an efficient library for nearest neighbor search, used here as a vector store to index and retrieve documents based on their embeddings.

![WhatsApp Image 2024-10-25 at 11 40 27 PM (1)](https://github.com/user-attachments/assets/c6078b74-c7fe-4016-841a-d33cd9927f48)

##### *RetrievalQA*
   - *Description*: The RetrievalQA class is used to perform question-answering over a set of documents using a retrieval mechanism.

![WhatsApp Image 2024-10-25 at 11 40 27 PM](https://github.com/user-attachments/assets/351d53f7-3ce5-4a8f-aad8-cb5b62dff14e)

  
### *Troubleshooting*

##### Common Errors and Solutions

- *API Key Issues*: Ensure your API keys are correct and have necessary permissions.
- *Dependency Conflicts*: Manage your libraries within virtual environments to avoid version conflicts.
- *Memory Issues*: If the model fails to remember context, check your memory implementation.

##### Debugging Tips

- *Log Outputs*: Print intermediate outputs to understand where issues are arising.
- *Check API Limits*: Be aware of any rate limits imposed by the APIs you are using.
- *Use Assertions*: Implement assertions in your code to catch unexpected behavior early.
