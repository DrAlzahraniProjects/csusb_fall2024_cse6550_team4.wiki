
## Table of Contents
1. [Milvus Overview](#milvusoverview)
2. [Installation](#installation)
3. [Implementation](#implementation)
4. [Configuration](#configuration)
5. [Troubleshooting](#troubleshooting)
6. [Usage](#usage)
## 1.Milvus Overview

- Milvus is an open-source vector database specifically built to handle scalable similarity searches and analytics. This document offers a detailed guide on integrating Milvus with a chatbot application powered by Streamlit. The chatbot utilizes state-of-the-art natural language processing (NLP) models from Hugging Face to generate meaningful, contextually aware responses to user queries. By integrating Milvus, the system efficiently stores, retrieves, and manages high-dimensional vector embeddings, significantly improving the chatbot's ability to comprehend and respond accurately. The guide delves into the system architecture, key implementation steps, deployment techniques, and best practices, ensuring the development of a robust, efficient, and scalable chatbot solution. Additionally, it highlights performance optimizations and strategies for maintaining the application's responsiveness as data grows.

## 2.Installation

- The Milvus standalone distribution, consisting of three key services—etcd, MinIO, and standalone—was obtained from Docker images available on the official Milvus website (https://milvus.io/). These images were used to deploy Milvus, with a Docker Compose file (docker-compose.yaml) created to ensure that each service is introduced as part of the application. This approach allows all services to run efficiently through a single Docker configuration, streamlining the deployment process.
![ss9](https://github.com/user-attachments/assets/c7f4d0d5-4fec-474c-a0e6-b540f023867d)





### To build and launch the Docker file, the following command should be used

```bash 
  docker-compose up --build -d
```

- A screenshot of the build process as displayed in the command-line interface (CLI)

![Screenshot (6)](https://github.com/user-attachments/assets/677a91cf-5e16-45b3-a461-e22cdd5ad9c8)

## 3.Implementation

- Installation of pymilvus Client to access the Milvus Server

![Screenshot (7)](https://github.com/user-attachments/assets/94bbe6a9-b23a-42cd-98d5-935a776680a6)

- Milvus Connection and Collection Setup

![ss5](https://github.com/user-attachments/assets/cfd75059-d41f-48ea-862b-6fc26aca7096)


## 4.Configuration

- **docker-compose.yml**: Manages and defines the setup for multiple containers.
- **.env.local and .env.prod**: Store environment-specific variables such as MILVUS_HOST, MILVUS_PORT, and HUGGINGFACE_TOKEN.
- **config.toml**: Configures Streamlit settings, enabling auto-reload and specifying server parameters.

## 5.Troubleshooting

### Security Consideration
- **HTTPS Configuration**: Ensure the SSL certificate is properly installed, paths are correct, and HTTPS port 443 is open

### Performance Optimization
- **Indexing**: Select the most suitable indexing method (e.g., IVF_FLAT, HNSW) based on your data and query requirements to enhance query performance and reduce search times.

![Screenshot (9)](https://github.com/user-attachments/assets/c0aa7e5f-4f6d-4c1e-a914-1b185f665f5b)






## 6.Usage

```bash
def insert_data(collection, texts, model):
    # Encode texts to get embeddings
    embeddings = model.encode(texts).tolist()

    # Prepare data for insertion
    data = [
        texts,
        embeddings
    ]

    # Insert data into Milvus
    collection.insert(data)
    print(f"Inserted {len(texts)} records into '{collection.name}'.")
```
