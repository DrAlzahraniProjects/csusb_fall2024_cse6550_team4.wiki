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
To use Milvus, install the required libraries, including `pymilvus`, which allows Python applications to communicate with a Milvus server. Run the following command to install it:

```bash
pip install pymilvus
```

![1](https://drive.google.com/uc?export=download&id=1GtqayOmYee0gck2im_FwG7s1xeBUbH-i)

## 2. Configuration  
Milvus requires setting up a server to handle vector storage and search. The recommended setup involves using Docker to ensure compatibility and ease of deployment.

### Setting Up Milvus Environment  
The preferred method for setting up Milvus is through Docker. Use the commands below to pull the Milvus Docker image and run it as a container:

```bash
# Pull the Milvus Docker image
docker pull milvusdb/milvus
```

```bash
# Start the Milvus container
docker run -d --name milvus-server -p 19530:19530 milvusdb/milvus
```

This will download the Milvus image and start it on port 19530, enabling connections to the Milvus server.

## 3. Implementation  
After setting up Milvus, you can create and manage collections, which are used to store vector data for fast and efficient retrieval.

### 1. Connecting to Milvus  
Milvus is connected using the `pymilvus` library. This allows the application to perform vector-based operations on stored data. The connection setup involves specifying the Milvus host and port.

```python
from pymilvus import connections

# Connect to Milvus server
connections.connect("default", host="localhost", port="19530")
print("Connected to Milvus.")
```

This setup initializes the connection, allowing the chatbot to interact with Milvus for data management.

### 2. Creating and Managing Collections  
Milvus organizes vector data into collections. The application sets up a collection schema to store data, including embeddings (vector data) and unique IDs, which facilitates quick similarity searches.

```python
from pymilvus import Collection, FieldSchema, CollectionSchema, DataType

# Define schema and create collection
field1 = FieldSchema(name="id", dtype=DataType.INT64, is_primary=True)
field2 = FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=128)
schema = CollectionSchema(fields=[field1, field2], description="Chatbot vector collection")

collection = Collection(name="chatbot_vectors", schema=schema)
print("Collection created successfully.")
```

This schema allows the chatbot to store and query embeddings effectively, supporting efficient vector-based searches for chatbot interactions.

### 3. Dockerizing the Application  
The `Dockerfile` packages the chatbot application along with Milvus dependencies, ensuring consistent deployment across different environments. Key steps in the Docker configuration include:

- Installing necessary Python libraries such as `pymilvus` for Milvus integration.
- Copying the application files into the Docker container.
- Exposing the required ports for communication between the Milvus server and the Flask API.

This setup allows the chatbot, with Milvus integration, to run efficiently and reliably within a Docker-compatible environment.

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