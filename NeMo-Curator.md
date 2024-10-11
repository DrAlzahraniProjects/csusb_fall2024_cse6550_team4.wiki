# NeMo Curator 
NeMo Curator is part of NVIDIA’s NeMo framework designed for managing and deploying neural network models for tasks like automatic speech recognition (ASR). This guide provides steps to set up NeMo Curator in a Miniconda-based Docker environment, aligned with a typical AI project workflow.

# Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
## Installation
Step 1: 
Base Image
We use Miniconda3 as the base image for managing Python environments:
```
FROM continuumio/miniconda3
```
![image](https://github.com/user-attachments/assets/17bc9b25-c94b-425f-955e-b752a5cefc98)

Step 2: 
Install System Dependencies
System dependencies like wget are installed for convenience:
```
RUN apt-get update && apt-get install -y wget && apt-get clean
```
![image](https://github.com/user-attachments/assets/32efbe5a-44e5-4cfe-af38-5b88b28a4aa1)

Step 3: 
Set up Conda Environment
Conda is updated and configured to work with Mamba for faster package management, and a new environment team4_env is created with Python 3.11:
```
RUN conda update -n base conda -y
RUN conda config --add channels defaults && conda config --add channels conda-forge
RUN conda install -c conda-forge mamba -y
RUN mamba create -n team4_env python=3.11 -y
```
![image](https://github.com/user-attachments/assets/3243bacf-4d29-439a-aa04-92a3e29b9efd)

Step 4:
Install NeMo
Install NeMo in the created Conda environment:
```
RUN source activate team4_env && mamba install --yes nemo_toolkit[all] && mamba clean --all -f -y
```
![image](https://github.com/user-attachments/assets/0ed68c75-f853-48f1-8495-51e2c16da374)
You can also install other necessary packages from requirements.txt:
```
COPY requirements.txt /app/requirements.txt
RUN source activate team4_env && mamba install --yes --file /app/requirements.txt
```
![image](https://github.com/user-attachments/assets/12ce6a51-07a0-4a60-bb96-f225d4d0ff26)

## Configuration
Step 1:
Environment Variables
Define environment variables to specify the data path and the configuration file for NeMo Curator:
```
ENV NEMO_DATA_PATH=/data
ENV CURATOR_CONFIG=/app/curator_config.yaml
```
![image](https://github.com/user-attachments/assets/914976db-0db8-4663-8d54-b85f8f6bc0d2)

Step 2: 
Configuration File
Create and copy the NeMo Curator configuration file (curator_config.yaml) into the container:
```
COPY curator_config.yaml /app/curator_config.yaml
```
![image](https://github.com/user-attachments/assets/0705cb79-72c7-4dfd-ad01-36ba0dbe1ca0)

Example configuration file (curator_config.yaml):
```
model:
  type: "asr"
  pretrained_model: "QuartzNet15x5"
  data:
    path: "/data/audio_files"
```
![image](https://github.com/user-attachments/assets/45a1e3a7-b038-4b11-b6f9-45dc0201fca1)

## Implementation
Step 1: 
Running NeMo Curator
To run NeMo Curator for ASR tasks, execute the following command inside the container:
```
python -m nemo.collections.asr.models.automatic_speech_recognition --config-file /app/curator_config.yaml
```
Step 2: Using NeMo Curator in Your Application
In your Python application, load the pre-trained ASR model using NeMo Curator:
```
import nemo.collections.asr as nemo_asr
# Load a pre-trained ASR model
asr_model = nemo_asr.models.ASRModel.from_pretrained(model_name="QuartzNet15x5")
# Transcribe an audio file
transcription = asr_model.transcribe(paths2audio_files=['/data/audio_files/sample.wav'])
print(transcription)
```
## Usage
Performing ASR Inference
Once NeMo Curator is set up, you can run ASR inference on audio data:
```
audio_file = '/data/audio_files/sample.wav'
transcription = asr_model.transcribe(paths2audio_files=[audio_file])
print(f"Transcription: {transcription}")
```
## Troubleshooting
Step 1: 
Installation Issues
Check if NeMo is correctly installed and the environment is set up properly. You can verify NeMo installation using:
```
docker exec -it <container_name> /bin/bash
python -c "import nemo"
```
![image](https://github.com/user-attachments/assets/398a67b6-b59c-49d2-b830-14136dc7b279)

Step 2: 
Configuration Problems
Ensure that the configuration file (curator_config.yaml) is correctly formatted and paths like NEMO_DATA_PATH are valid.

Step 3: 
Logs and Debugging
To debug any issues with the model loading or inference, inspect the container logs:
```
docker logs <container_name>
```
![image](https://github.com/user-attachments/assets/2927eefe-d341-4b68-87b6-6b6292cae130)

If the model doesn't load or transcriptions fail, check if the paths for the audio files exist and are accessible.