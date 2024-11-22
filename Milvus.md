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

## Step 1: Install Docker and Docker Compose
Milvus requires Docker for its containerized deployment. Install Docker and Docker Compose by following the instructions below:

Download Docker: [Install Docker](https://www.docker.com/products/docker-desktop)

Verify the installation by running:
```bash
docker --version
docker-compose --version
```
Ensure both commands output their respective version numbers.


### Step 2: Download the Milvus Docker Compose File
Download the docker-compose.yml for Milvus:

```bash
curl -O https://raw.githubusercontent.com/milvus-io/milvus/master/deployments/docker-compose/docker-compose.yml
```
This file defines the required services, including Milvus, etcd, and minio.

### Step 3: Start Milvus Services
Run the following command to start all services:

```bash
docker-compose up -d
```
Use docker ps to confirm that the containers are running.

![1](https://drive.google.com/uc?export=download&id=1n4kpyzoe0cdUcw8WLOTjT5TJ9eNXT3ID)

**Figure shows the installation using the compose command of docker from the .yml file.**

![2](https://drive.google.com/uc?export=download&id=185pceHS7gCpv4Q44JI4nfXH3IE3EuWqM)

**Figure shows milvus container along with its dependencies are up and running.**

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
Use the `pymilvus` library to connect to the Milvus server:
```python
from pymilvus import connections

connections.connect(host="localhost", port="19530")
```

This establishes communication between your Python application and the Milvus server.

### Collection Schema
Define the schema for your collection, specifying field names, types, and properties:

```python
from pymilvus import CollectionSchema, FieldSchema, DataType

field_id = FieldSchema(name="id", dtype=DataType.INT64, is_primary=True)
field_vector = FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
schema = CollectionSchema(fields=[field_id, field_vector])
```

This schema ensures that your collection supports vector storage and retrieval.

### Collection Creation
Create a new collection using the defined schema:

```python
from pymilvus import Collection

collection = Collection(name="example_collection", schema=schema)
print("Collection created successfully!")
```

## 3. Implementation  
After setting up Milvus, you can create and manage collections, which are used to store vector data for fast and efficient retrieval.

### Connecting to Milvus  
Milvus is connected using the `pymilvus` library. This allows the application to perform vector-based operations on stored data. The connection setup involves specifying the Milvus host and port.

```python
from pymilvus import connections

# Connect to Milvus server
connections.connect("default", host="localhost", port="19530")
print("Connected to Milvus.")
```

This setup initializes the connection, allowing the chatbot to interact with Milvus for data management.

### Creating and Managing Collections  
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

### Dockerizing the Application  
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