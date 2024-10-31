# FAISS Documentation

_Last edited by csusb_fall2024_cse6550_team4_

---

## Table of Contents  
1. [Installation](#installation)  
2. [Configuration](#configuration)  
   - [Index Types](#index-types)  
   - [Directory Setup for FAISS Indexes](#directory-setup-for-faiss-indexes)  
3. [Implementation](#implementation)  
   - [Loading the FAISS Index](#loading-the-faiss-index)  
4. [Usage](#usage)  
   - [Similarity Search](#similarity-search)  
5. [Troubleshooting](#troubleshooting)  

---

## 1. Installation  
To add FAISS to your Python project, install it using **pip**. Execute the following command in your terminal to install FAISS for CPU environments:

```bash
pip install faiss-cpu
```

![faiss installation](https://private-user-images.githubusercontent.com/145808883/382132702-5f8d3f4a-8642-482e-a481-b5ab42def44e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTQzMjYsIm5iZiI6MTczMDQxNDAyNiwicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTMyNzAyLTVmOGQzZjRhLTg2NDItNDgyZS1hNDgxLWI1YWI0MmRlZjQ0ZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMjMzNDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02ZDhkNDQ0OGM4ODIyY2QxMTE0YjFhMjNjNzhmOTI5Nzc4MzE1NDY4MTRiMGU1M2JlM2NjYmY1MGNjZGQ0NTAxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.a6gYu38bgjpbvViXkXVH11qw_FljyHQseh0mmJS7r34)

## 2. Configuration  
FAISS offers flexibility in configurations, allowing for various index types based on your data requirements. You can configure indexes and directories to store data efficiently.

### Index Types  
FAISS provides multiple index types that support different data sizes and retrieval needs:

- **IndexFlatL2**: Employs exact nearest neighbor search with Euclidean distance, ideal for smaller datasets.
- **IndexIVFFlat**: Suitable for large datasets that require approximate nearest neighbor searches, providing a good balance between speed and accuracy.
- **IndexHNSWFlat**: Uses hierarchical graph-based search for efficient and accurate searches.

### Directory Setup for FAISS Indexes  
To manage FAISS indexes, create a designated directory for storing them:

```python
import os

# Define the directory path for storing FAISS index
directory_path = "faiss_indexes"

# Create the directory if it does not exist
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Specify the full path for the index file
index_path = os.path.join(directory_path, "faiss_index.index")
print("Directory setup complete.")
```
![2](https://private-user-images.githubusercontent.com/145808883/382132708-859fbb5f-3e98-4946-841a-e186540730a2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTQzMjYsIm5iZiI6MTczMDQxNDAyNiwicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTMyNzA4LTg1OWZiYjVmLTNlOTgtNDk0Ni04NDFhLWUxODY1NDA3MzBhMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMjMzNDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ZWJkZDg0ZWE4YzU0MzEyN2VkMWFlY2I0N2ExNTk3OWU2NzM4YTc4M2E3ZTYxZjBjNGUwOWY4Y2Y3MmEzZTg0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.fKRkFd7cdI2I_Zkq4u2Se92PKFjUayk0w5GiBH_trh8)

![10](https://private-user-images.githubusercontent.com/145808883/382137037-a03de3b3-185d-48f9-a981-d50ded45ce77.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTYwNjMsIm5iZiI6MTczMDQxNTc2MywicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTM3MDM3LWEwM2RlM2IzLTE4NWQtNDhmOS1hOTgxLWQ1MGRlZDQ1Y2U3Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMzAyNDNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jZGI1ZjFjMmQxZTE4ZDY4NmFlMTBkMTg2ODZmYjgzZDQ5YmY3NDg4MDc3YWI2OWNhNzYwMDgwYWNjOWNjZDhlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Y0RaM0xbkqlmuPzIRvDzkyySSp6E5EsuEEJFthej0LA)

## 3. Implementation  
Before utilizing FAISS, you must create an index and populate it with data. Below is an example of setting up a FAISS index with random data using cosine similarity.

```python
import numpy as np
import faiss

# Define the dimensionality of the vectors
dimension = 128  # Example vector dimension

# Create a FAISS index with cosine similarity
index = faiss.IndexFlatIP(dimension)

# Generate random vectors, normalize them, and add to index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
faiss.normalize_L2(vectors)

# Add vectors to the FAISS index
index.add(vectors)
print("FAISS index created and data added.")
```
![3](https://private-user-images.githubusercontent.com/145808883/382132710-217ab09f-4274-4d75-91a5-51a72a3d19b3.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTQzMjYsIm5iZiI6MTczMDQxNDAyNiwicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTMyNzEwLTIxN2FiMDlmLTQyNzQtNGQ3NS05MWE1LTUxYTcyYTNkMTliMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMjMzNDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01YjIwNTljMTdkYWQ4MDRjMzYxMjEwYjFkMjliYjMwNzM3ZDZmYTY0YTA0MDg1ZTEzYzVjMGMxYzNhNjI4YmE5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.wv3iyAa6xrEpC8hqB97A8PZZ1KhAjwtmcbf7BsFxmQA)

Loading the FAISS Index
After creating an index, you can save it to a file and load it as needed. The example below demonstrates saving and loading the FAISS index.

```python
import numpy as np
import faiss
import os

# Define dimensions and create cosine similarity index
dimension = 128
index = faiss.IndexFlatIP(dimension)

# Generate and normalize data, then add to index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
faiss.normalize_L2(vectors)
index.add(vectors)
print("FAISS index created and populated.")

# Set up directory path for saving
directory_path = "faiss_indexes_cosine"
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Save the FAISS index
index_path = os.path.join(directory_path, "my_faiss_cosine_index.index")
faiss.write_index(index, index_path)
print(f"FAISS index saved at {index_path}.")

# Load the FAISS index from file
loaded_index = faiss.read_index(index_path)
print(f"FAISS index loaded from {index_path}.")
```
![4](https://private-user-images.githubusercontent.com/145808883/382132712-22661700-8eb3-4b0f-9a4b-3b493ff78375.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTQzMjYsIm5iZiI6MTczMDQxNDAyNiwicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTMyNzEyLTIyNjYxNzAwLThlYjMtNGIwZi05YTRiLTNiNDkzZmY3ODM3NS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMjMzNDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05M2EwOWIzYWFiNTM5NzVlYjJlMjg1MzhlNzBmMzA1YzI4ODA4ZjhiMmZjMmM2NTY3ZDVlYWJlMWNiYzliYTlkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.CIoyiokQ_A9m8MAPryTSD9c80TEbsVrUhduhGXY7n-o)

## 4. Usage  

### Similarity Search  
FAISS enables similarity search by creating an index to retrieve vectors based on cosine similarity. The example below normalizes query and data vectors to ensure accurate search results.

```python
import numpy as np
import faiss

# Define vector dimensionality
dimension = 128

# Create an index for cosine similarity
index = faiss.IndexFlatIP(dimension)

# Generate random data, normalize it for cosine similarity, and add to index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
faiss.normalize_L2(vectors)
index.add(vectors)
print("FAISS index created and data added for similarity search.")

# Define and normalize query vector
query_vector = np.random.random((1, dimension)).astype('float32')
faiss.normalize_L2(query_vector)

# Search for the 5 most similar vectors
k = 5
distances, indices = index.search(query_vector, k)

# Display search results
print("Top 5 results (indices):", indices)
print("Top 5 distances (similarities):", distances)
```
![5](https://private-user-images.githubusercontent.com/145808883/382132692-b2dad5f5-7eda-4304-8e7e-49111acc47a1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzA0MTQzMjYsIm5iZiI6MTczMDQxNDAyNiwicGF0aCI6Ii8xNDU4MDg4ODMvMzgyMTMyNjkyLWIyZGFkNWY1LTdlZGEtNDMwNC04ZTdlLTQ5MTExYWNjNDdhMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAzMVQyMjMzNDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wMjhhMGEzNzI4YTFjNWY4MjU5ODg3ZjIwOTE5ZDNmOGFhN2NkYzIwMWYxM2Y3Y2I2MWYxYjE5ZDQ1ZWUzMTBmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.atY9DtKOrp-cC1S6I4FiL_cpPFrGQXeER3LahqoxIhs)

## 5. Troubleshooting  

### Directory Not Found  
If you encounter an error such as “No such file or directory,” ensure that the directory for the index path exists before attempting to save the FAISS index:

```python
if not os.path.exists(directory_path):
    os.makedirs(directory_path)
```

Dimension Mismatch
Make sure that the vector dimensionality matches the index configuration. For example, if you have created an index with dimension = 128, ensure all vectors being added to the index have 128 dimensions.

Import Errors
If you face import errors, check that all required libraries are installed. You can install FAISS and numpy using the following command:
```python
pip install faiss-cpu numpy
```

### Debugging Tips

- **Check Vector Count**: Use `index.ntotal` to verify the total number of vectors in the index. This ensures that data has been added correctly:

  ```python
  print("Total vectors in index:", index.ntotal)
  ```

- **Print Paths and Configurations**: Add print statements to verify paths, configurations, and other important variables. This helps confirm that directories, file paths, and configurations are set up correctly:
```python
print("Directory path:", directory_path)
print("Index path:", index_path)
print("FAISS index configuration:", index)
```

- **Confirm Dimensions**: To avoid dimension mismatch errors, check that the dimensions of vectors align with the index's configuration. For example, if the index is set up for 128 dimensions, ensure all vectors have 128 dimensions.

- **Reinstall Libraries**: If import errors occur, it can be helpful to reinstall libraries to ensure compatibility. Run:

```python
pip install --upgrade faiss-cpu numpy
```