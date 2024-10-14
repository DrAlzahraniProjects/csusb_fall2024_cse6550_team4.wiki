# NeMo Guardrails 

- NeMo Guardrails ensures AI chatbots follow predefined rules, providing safe, controlled, and predictable conversations

This wiki provides a guide for setting up and running Nemo Guardrails to docker container

# Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

# Installation

- To install NeMo Guardrails to the dockerfile provided, follow these steps:

1. Update ```requirements.txt``` file with the following

![image](https://github.com/user-attachments/assets/7d18504a-169f-4565-b3a1-fda22995bf07)

2. Check base image and dependencies

![image](https://github.com/user-attachments/assets/1f168c55-b505-4307-9b65-d10e3f55d824)

3. Install NeMo Guardrail dependencies

![image](https://github.com/user-attachments/assets/4da5cbdb-4bbc-4573-af62-c9d89360f07f)

3. . Modify the Dockerfile: To install NeMo Guardrails, you need to ensure that it's included in the environment setup.

Copy requirements into the docker by following command

![image](https://github.com/user-attachments/assets/3342887b-e43c-4e38-ad9a-db14b7aaa96b)

4. Install NeMo Guardrail to docker by using following command

- NeMo and its guardrails module are installed via ```pip```
- The repository is cloned and installed in editable mode

![image](https://github.com/user-attachments/assets/57172cf1-5e07-4467-9a65-d5d84f4bc8e4)


# Configuration

- 1. Environment path configuration: Ensure the environment created by Mamba (team4_env) is used for all processes

![image](https://github.com/user-attachments/assets/b306d12e-b6cc-4973-99c1-a362869c62d0)

- 2. Set Up the Guardrails in environment file (environment.yaml)

```environment.yml``` file should be updated to define the dependencies and configuration for the NeMo Guardrails chatbot

![image](https://github.com/user-attachments/assets/9610c3f0-c292-4753-9e3a-1b51c3563d1a)


# Implementation

![image](https://github.com/user-attachments/assets/c6af86f7-e966-478a-bd61-6328e36bb5d9)


The line ensures that NeMo Guardrails is implemented in the specified Conda environment ```(team4_env)```



# Usage

# Troubleshooting










