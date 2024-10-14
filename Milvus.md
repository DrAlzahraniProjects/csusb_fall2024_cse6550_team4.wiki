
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
![Screenshot (5)](https://github.com/user-attachments/assets/99e4786b-0ae6-4153-8eaf-f2a3dbb85999)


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

![Screenshot (8)](https://github.com/user-attachments/assets/e4a2aa68-1d95-44e2-89b8-42002da347d6)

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

### Monitoring and Logging

![Screenshot (10)](https://github.com/user-attachments/assets/f2b51ba5-8e44-4cb1-abd6-9d41a162722d)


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
