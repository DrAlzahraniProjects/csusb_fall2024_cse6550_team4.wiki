# Milvus Documentation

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

This section outlines the steps to set up Milvus and the project environment using Docker.  

---

### Step 1: Build and Deploy the Milvus Environment  

1. **Navigate to the Project Repository**:  
   Clone the repository or navigate to the project folder:  
   ```bash  
   git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4.git  
   cd csusb_fall2024_cse6550_team4  
   ```
2. **Build the Docker Image**:
   Use the provided Dockerfile to build the project environment:

   ```bash
   docker build -t team4_chatbot . 
   ``` 
3. **Run the Docker Container**:
   Start the container with the following command:

   ```bash
   docker run -d -p 19530:19530 -p 5004:5004 -p 6004:6004 --name chatbot team4_chatbot
   ```
4. **Verify Milvus Deployment**:
   Ensure Milvus is active by executing the following command inside the container:

   ```bash
   docker exec -it chatbot bash  
   python -c "from pymilvus import connections; connections.connect(); print('Milvus connected')"  
   ```

## 2. Configuration

### Environment Variables
To ensure proper operation, configure environment variables for the project. Create a `.env` file in the project root directory or update it if already existing with the following content:

```bash
MILVUS_HOST=localhost
MILVUS_PORT=19530
```

![3](https://drive.google.com/uc?export=download&id=1lvAPhtfJQ8GjgaKFe5iIeA8uZpJzjOI4)
**Figure shows updating the env file with the required connection details.**

### Connecting to Milvus
To establish communication with Milvus, we use the pymilvus library in our project. The connection logic is defined in the bot.py file within the initialize_milvus function.

Here’s the relevant code snippet for connecting to Milvus:

```python
from pymilvus import connections

def initialize_milvus(uri: str = MILVUS_URI):
    """
    Initialize the vector store for the RAG model

    Args:
        uri (str, optional): Path to the local Milvus db. Defaults to MILVUS_URI.

    Returns:
        vector_store: The vector store created
    """
    embeddings = get_embedding_function()
    vector_store = None

    # Connect to Milvus
    connections.connect("default", uri=uri)

    # Your collection setup and data handling logic goes here...
    print("Vector store initialization complete.")
    return vector_store
```

### Key Steps:
**Establishing the Connection:**
The connections.connect method connects to the Milvus server using the URI defined in the environment (MILVUS_URI).

**Embedding Initialization:**
The function calls get_embedding_function() to configure embeddings for vector storage.

**Vector Store Handling:**
The function sets up or retrieves the vector store used for managing document embeddings.

**Confirmation:**
A log message confirms successful initialization of the Milvus vector store.

## 3. Implementation  
After setting up Milvus, you can create and manage collections, which are used to store vector data for fast and efficient retrieval.

### Step 1: Create a Collection
Milvus organizes vector data into collections. The application sets up a collection schema to store data, including embeddings (vector data) and unique IDs, which facilitates quick similarity searches.

Define a collection schema and create it in Milvus:

```python
from pymilvus import Collection, FieldSchema, DataType

fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields, description="Demo collection")
collection = Collection(name="demo", schema=schema) 
```

![5](https://drive.google.com/uc?export=download&id=1FFe3w8PE9HDd1mHEf_13FMzZxDSBngM2)

**Figure shows the schema that creates the collection.**

## 4. Usage  

### Inserting and Querying Data  
Milvus allows you to insert vector data into a collection and perform efficient similarity searches. Below is an example of how to insert data and run a query.

```python
import numpy as np

# Generate random data for insertion
data = [
    [i for i in range(1000)],  # IDs
    np.random.random([1000, 128]).tolist()  # Vectors
]

# Insert data into the collection
collection.insert(data)
print("Data inserted successfully.")

# Load the collection into memory for querying
collection.load()

# Define a query vector and search parameters
query_vector = [np.random.random(128).tolist()]
search_params = {"metric_type": "L2", "params": {"nprobe": 10}}

# Perform the search
results = collection.search(query_vector, "embedding", param=search_params, limit=5, output_fields=["id"])
for result in results[0]:
    print(f"ID: {result.id}, Distance: {result.distance}")
```

This code demonstrates generating random vectors, inserting them into a Milvus collection, and performing a similarity search to retrieve the most similar vectors.

## 5. Troubleshooting  

### Connection Issues  
If you encounter connection errors, confirm that the Milvus server is running and accessible at the specified host and port. You can verify this with the following command:

```bash
docker ps
```

This command checks if the Milvus container is active. Ensure that the container’s status and port mappings are correct.

### Import Errors
If you experience import errors with pymilvus, make sure it is correctly installed:

```bash
pip install pymilvus
```

This command reinstalls the necessary library to resolve import issues.

### Debugging Tips  

- **Check Collection Information**: Use print statements to review the collection schema and configuration, ensuring the setup is accurate.

```python
print("Collection info:", collection.schema)
```

- **Verify Insertions**: After adding data to the collection, confirm the entity count to ensure that all data was inserted correctly.

```python
print("Total entities:", collection.num_entities)
```

- **Reinstall Libraries**: If issues persist, reinstalling `pymilvus` and updating dependencies can help resolve compatibility problems and ensure stable operation.

```python
pip install --upgrade pymilvus
```