## Dockerfile Documentation
## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

  

## Installation

### Prerequisites
- **OS Requirements**: Docker supports macOS, Linux, and Windows.
- **System Requirements**:
  - Minimum 4 GB RAM
  - CPU: 64-bit processor

### Steps for Installation

#### macOS:
- Download Docker Desktop from [Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-mac).
- Open the `.dmg` file and drag the Docker icon to the Applications folder.
- Launch Docker from Applications.

Verify Installation:
```bash
docker --version
```
Linux:
Update your package index:
```bash
sudo apt-get update
```
Install Docker using APT:
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
Verify Installation:
```bash
docker --version
```
Windows:
Download Docker Desktop from Docker Hub.
Follow the installer’s instructions.
Verify Installation:
```

docker --version
```
## Configuration
macOS and Windows:
Docker Desktop allows you to configure memory and CPU limits from the Preferences/Settings section.
Go to Preferences/Settings > Resources to allocate memory, CPU, and disk space as needed.
Linux:
Configure Docker daemon by editing the /etc/docker/daemon.json file.
Example:

```bash
{
  "log-level": "info",
  "storage-driver": "overlay2",
  "data-root": "/mnt/docker-data"
}
```
Restart Docker:
```

sudo systemctl restart docker
```
Network Configuration:
By default, Docker uses a bridge network. You can also configure a custom network.
Create a custom network:
```

docker network create my_network
```
Use the custom network in containers:
```


docker run --network my_network my_container
```
## Implementation
Creating a Dockerfile
The Dockerfile defines how your application runs inside a container. Here's an example for a Python application:
![image](https://github.com/user-attachments/assets/703b83fe-e03b-4eda-b2d0-2f76870a5358)
```bash
# Use an official Python runtime as a base image
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy the current directory contents into the container
COPY . .

# Install the dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Make port 80 available to the outside world
EXPOSE 80

# Run the application
CMD ["python", "app.py"]
```
Building and Running Containers
Build the image:
```
docker build -t team4-app .
```
![image](https://github.com/user-attachments/assets/6f1c24cd-7a8f-46c5-8b8a-7e7f7ac44448)Run the container:
```

docker run -d -p 80:80 my-python-app
```
![image](https://github.com/user-attachments/assets/e2dd84b9-b4a9-4a60-98b4-9a9d26c2787b)

Can confirm the docker container running in docker app

![image](https://github.com/user-attachments/assets/5331a763-317c-44ed-a50e-b0e485ec7fbe)
App can be directly opened in browser through "https//localhost:5004"
![image](https://github.com/user-attachments/assets/acb28ccf-b9db-40e0-9fe1-e5e64d82ff42)

Docker Compose

For multi-container setups, use Docker Compose.

Sample docker-compose.yml:
```bash
version: '3'
services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
    depends_on:
      - redis
  redis:
    image: "redis:alpine"
```
Run it with:
```

docker-compose up
```
## Usage
Basic Commands:
List running containers:
```
docker ps
```
![image](https://github.com/user-attachments/assets/3ad2035b-fe9a-4331-8e08-55ab6c8801da)Stop a container:
```
docker stop <container_id>
```
![image](https://github.com/user-attachments/assets/2ab93ab6-ace8-4e92-aa2e-097a727c9fbe)Remove a container:

docker rm <container_id>
List images:

```
docker images
```
![image](https://github.com/user-attachments/assets/5a219d23-db43-4e1a-800f-82cb7ada01dd)Remove an image:
```
docker rmi <image_id>
```
![image](https://github.com/user-attachments/assets/b31fbe56-7ba0-420e-9be9-5252d0244cd5)Accessing a Running Container
To access a shell inside a running container:

```
docker exec -it <container_id> /bin/bash
```
Logging
View logs of a running container:

```
docker logs <container_id>
```
## Troubleshooting
Common Issues:
Docker Daemon Not Starting:

Check if Docker is running:
```
sudo systemctl status docker
```
Start the Docker service:
```
sudo systemctl start docker
```
Permission Issues:

If you encounter permission issues when running Docker without sudo, add your user to the docker group:
```
sudo usermod -aG docker $USER
```
Restart your system after running the above command.
Container Not Starting:

Check the logs for error messages:
```
docker logs <container_id>
```
Inspect the container for issues:
```
docker inspect <container_id>
```
Network Issues:

If containers are unable to communicate, ensure they are on the same network:
```
docker network ls

docker network inspect <network_name>
```
Image Build Failing:

Verify the Dockerfile for syntax errors and ensure all dependencies are correctly specified.
Build the image with verbose logging for more details:
```
docker build --progress=plain -t <image_name> .
```
