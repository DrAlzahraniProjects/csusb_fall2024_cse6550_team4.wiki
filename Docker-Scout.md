# Docker Scout Documentation

_Last edited by csusb_fall2024_cse6550_team4_

---

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Usage](#usage)
4. [Troubleshooting](#troubleshooting)
5. [Screenshots](#screenshots)

---

## 1. Installation  

### Prerequisites  
Ensure that Docker and Docker Desktop are installed and functioning properly on your system.  

- Verify Docker installation:
    ```bash
    docker --version
    ```

- Install or update Docker Scout (if not already included in your Docker CLI):
    ```bash
    docker scout
    ```
![](https://drive.google.com/uc?export=download&id=105UpYFmEb_7P7tbW8ITqWEmczC6yE3kh)

**Figure shows the docker version used in the project setup.**

### Install or Update Docker Scout  
Docker Scout is bundled with the latest versions of Docker Desktop. To ensure you have the latest version:
1. Update Docker Desktop:
   - Download the latest version of Docker Desktop from [Docker's official website](https://www.docker.com/products/docker-desktop).
2. Verify Docker Scout installation:
    ```bash
    docker scout
    ```

---

![](https://drive.google.com/uc?export=download&id=1Lvbiqnv0_JOzidajCESvV_1U3HzOdXp1)

**Figure shows the docker scout version used in the project setup.**

## 2. Configuration

### Step 1: Authenticate with Docker Hub
To analyze container images, authenticate Docker Scout with your Docker Hub account:

```bash
docker login
```

### Step 2: Define the Project Docker Image
The project Dockerfile should look similar to this:

```bash
# Base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copy application files
COPY . .

# Run the application
CMD ["python", "app.py"]
```

![](https://drive.google.com/uc?export=download&id=1lgWnX2_dDT87mMG9j9mQvdIurrhIE0F4)

**Figure shows a snippet of the docker file used in the project**

### Step 3: Build the Project Docker Image
Build the Docker image for the project:

```bash
docker build -t team4_chatbot .
```

![Figure shows docker being built successfully.](http://bit.ly/3B9g8L4)

**Figure shows docker being built successfully.**

## 3. Implementation

### Step 1: Analyze the Image
Run Docker Scout to analyze the built image:

```bash
docker scout cves team4_chatbot
```

Example Output:

```bash
Image: team4_chatbot:latest
Vulnerabilities found:
- CVE-2023-1234: Medium severity in 'libssl1.1'
- CVE-2023-5678: High severity in 'libcurl4'
Recommendations:
- Upgrade 'libssl1.1' to version X.Y.Z
- Upgrade 'libcurl4' to version A.B.C
```

![](https://drive.google.com/uc?export=download&id=1PukHb0GYaxYPnLUTjC6MDfio_vS_e0YV)

**Figure shows running the scout command to analyze the image.**

![](https://drive.google.com/uc?export=download&id=1ML5585OcXIqeTr3869UHlBjslpihXFVM)

**Figure shows the output after analyzing the image, the overview of the run.**

**Following figures are also part of the output but it showcases each vulnerability in detail.**

![](https://drive.google.com/uc?export=download&id=18ict317PX5c68wQl4iDIFNvkQtaLQjA-)

![](https://drive.google.com/uc?export=download&id=1hcZ3MjyeY3UPudvLcrkuytfVb287YNpn)

![](https://drive.google.com/uc?export=download&id=1DGWSwEh7p1mS9aSRTm8EkAesU39ccx_h)

![](https://drive.google.com/uc?export=download&id=1c5xjfuJ52CVqGK5GbiqciJc1sN5DgXIT)

![](https://drive.google.com/uc?export=download&id=1RB3m9kUINJtnTYwPuu98GgrMlKFA723d)

![](https://drive.google.com/uc?export=download&id=1dCyc6R-nbpe8gmCQFiX7_Z4b4een8XKM)

**Figure shows the last section of output where it lists out all vulnerabilities and the degree of vulnerability**

### Step 2: Optimize the Image
Use Docker Scout’s optimization suggestions to improve the image:

```bash
docker scout recommendations team4_chatbot
```

Output may suggest:

Using a slimmer base image (python:3.11-slim vs python:3.11).
Removing unused dependencies in requirements.txt.

![](https://drive.google.com/uc?export=download&id=105Uz5grX4cCKig1ElTT363zXXRaYLyqF)

**Figure shows the output for the scout recommendations command on the project image.**

### Step 3: Generate a Report
Export the Docker Scout analysis as a report:

```bash
docker scout quickview team4_chatbot:latest format plain > scout_quickview.txt
```

![](https://drive.google.com/uc?export=download&id=1VGF_-xyXjsmRbnnG7RoTZ_T9Xmp4DRLx)

**Figure shows a new file is created for the report in the project directory.**

![](https://drive.google.com/uc?export=download&id=1WCnkbDrSwUu-WeXyghjgzKcYuEyVgQvY)

**Figure shows the report built using the docker scout command.**

## 4. Usage

### Step 1: Security Checks for Milvus
Run Docker Scout on Milvus container to check for vulnerabilities:

```bash
docker scout cves milvusdb/milvus:latest
```

![](https://drive.google.com/uc?export=download&id=1ogXmZzVIVsrxI91P6jtac1x-UBSb79-A)

**Figure shows milvus-server container is up and running.**

![](https://drive.google.com/uc?export=download&id=1LACN0S_-puCrwSgfbBehEdkOIWy5XdpM)

**Figure shows running of the scout command on the milvus-server container**

![](https://drive.google.com/uc?export=download&id=1bGYOtIAWmkziqZyR7iB0CZe9BaYGxQME)

**Figure shows the overview of the vulnerabilities on the milvus-server container after analyzing it.**

**The following figures shows each vulnerability in more detail.**

![](https://drive.google.com/uc?export=download&id=1CDKNDUf0nyc7EiWY5QktyPFwtsv2O9rB)

![](https://drive.google.com/uc?export=download&id=1Loll6yCHH_Y-bH9jpzr1dNvggUD4MfGJ)

![](https://drive.google.com/file/d/1zagehXlFq28tWDC5QqqNMvyyFE8mDwck/view?usp=sharing)

![](https://drive.google.com/uc?export=download&id=13tEAf6L3xfD09m9JUEPd3yAJq7SAIDDP)

**Figure shows the end output after analyzing the image, number of vulnerabilities and the degree of vulnerability.**

### Step 2: Iterative Development
Each time a change is made to the project, rebuild the image and rerun Docker Scout to ensure there are no regressions in security or efficiency:

```bash
docker build -t team4_chatbot .
docker scout cves team4_chatbot
```

## 5. Troubleshooting

## Common Issues and Fixes

**Issue 1**: Docker Scout Command Not Found
Ensure Docker CLI is up-to-date:

```bash
docker --version
```

If outdated, update Docker Desktop or Docker Engine to the latest version.

**Issue 2**: Authentication Issues
If Docker Scout cannot access Docker Hub images, ensure you are logged in:

```bash
docker login
```

**Issue 3**: Incomplete Recommendations
Sometimes, Docker Scout may not analyze certain base images. In this case, manually check the base image's documentation for updates:

```bash
docker scout recommendations python:3.11-slim
```