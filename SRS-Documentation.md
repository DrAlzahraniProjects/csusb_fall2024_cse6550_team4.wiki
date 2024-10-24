# Software Requirements Specification  
for  

**SE Textbook Chatbot**

---

**Prepared by**  
**Name**: Bhagavath, Jerripothula (008442740@coyote.csusb.edu)

**Group Name**: [csusb_fall2024_cse6550_team4](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4)  

**Instructor**: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/faculty/nabeel-alzahrani)  

**Course**: CSE 6550: Software Engineer Concepts Fall 2024



---

## Table of Contents  
1. [Introduction](#introduction)  
   1.1 [Purpose](#purpose)  
   1.2 [Document Conventions](#document-conventions)  
   1.3 [Intended Audience and Reading Suggestions](#intended-audience-and-reading-suggestions)  
   1.4 [Product Scope](#product-scope)  
   1.5 [References](#references)  
2. [Overall Description](#overall-description)  
   2.1 [Product Perspective](#product-perspective)  
   2.2 [Product Features](#product-features)  
   2.3 [User Classes and Characteristics](#user-classes-and-characteristics)  
   2.4 [Operating Environment](#operating-environment)  
   2.5 [Design and Implementation Constraints](#design-and-implementation-constraints)  
   2.6 [User Documentation](#user-documentation)  
   2.7 [Assumptions and Dependencies](#assumptions-and-dependencies)  
3. [External Interface Requirements](#external-interface-requirements)  
   3.1 [User Interfaces](#user-interfaces)  
   3.2 [Hardware Interfaces](#hardware-interfaces)  
   3.3 [Software Interfaces](#software-interfaces)  
   3.4 [Communication Interfaces](#communication-interfaces)  
4. [System Features](#system-features)  
   4.1 [System Feature 1: Query Answering](#system-feature-1-query-answering)  
   4.2 [System Feature 2: Feedback Mechanism](#system-feature-2-feedback-mechanism)  
5. [Other Nonfunctional Requirements](#other-nonfunctional-requirements)  
   5.1 [Performance Requirements](#performance-requirements)  
   5.2 [Safety Requirements](#safety-requirements)  
   5.3 [Security Requirements](#security-requirements)  
   5.4 [Software Quality Attributes](#software-quality-attributes)  
6. [Other Requirements](#other-requirements)  
7. [Appendices](#appendices)  

---

## 1. Introduction  

### 1.1 Purpose  
The SE Textbook Chatbot is designed to enhance access to textbook content for students and educators by providing query-based access. It retrieves relevant information from the textbook "Software Engineering: A Practitioner’s Approach," reducing time spent searching for information.

### 1.2 Document Conventions  
This document follows IEEE standards. Requirements are labeled uniquely, such as REQ-1, for easier reference. Headings are organized hierarchically, and key terms are explained in the appendices.

### 1.3 Intended Audience and Reading Suggestions  
The audience includes developers, testers, project managers, and end-users. Developers should refer to Sections 3 and 4 for technical details. Testers can find relevant performance requirements in Section 5, while project managers and users should focus on Sections 2 and 4.

### 1.4 Product Scope  
The SE Textbook Chatbot provides fast access to textbook information with features like citation references and content highlights. The system is scalable, using Docker-based deployment to maintain performance across various platforms.

### 1.5 References  
- GitHub Repository: [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)  
- IEEE SRS Standard Template: [SRS Template](https://dspmuranchi.ac.in/pdf/Blog/srs_template-ieee.pdf)

---

## 2. Overall Description  

### 2.1 Product Perspective  
The SE Textbook Chatbot operates as a supplementary educational tool within a university setting. By using Retrieval-Augmented Generation (RAG), it efficiently retrieves and provides contextually relevant textbook content. The system is deployed in Docker containers, ensuring seamless integration and scalability.

### 2.2 Product Features  
The chatbot processes natural language queries, retrieves relevant textbook sections, and provides citations with direct links to the textbook. It also includes a feedback mechanism for users to rate responses, enabling continuous improvement of the system.

### 2.3 User Classes and Characteristics  
- **Students**: Can use the chatbot to retrieve textbook content for academic work.
- **Teachers**: Can use the chatbot to reference content for teaching purposes.

### 2.4 Operating Environment  
The system runs in Dockerized environments, accessible through common web browsers like Chrome and Edge on both desktop and mobile devices.

### 2.5 Design and Implementation Constraints  
- **Natural Language Processing**: The chatbot uses AI models, including ChatGPT and LangChain, to handle natural language queries. FAISS is used for fast document retrieval.
- **Language Model**: Mistral 7b is employed to enhance the chatbot’s response quality.
- **Dataset Management**: NeMo Curator manages large datasets that drive document retrieval.
- **Safety and Interaction Guidelines**: NeMo Guardrails ensures the chatbot adheres to safety and content guidelines.
- **Docker Deployment**: The chatbot is packaged in Docker containers, with components like `app.py`, `Dockerfile`, and `requirements.txt` ensuring consistent performance.
- **Scalability**: The system supports up to 100 concurrent users and ensures a response time under 3 seconds. Port 5003 is used for Team 3’s deployment.
- **DoS Protection**: To avoid overload, users are limited to 10 queries per minute.
- **GitHub Features**: Various GitHub tools like **Pages**, **Wiki**, **Copilot**, **Projects**, **Issue Tracking**, and **Pull Requests** support development, documentation, and collaboration.

### 2.6 User Documentation  
Detailed user and developer documentation is available through GitHub, including setup guides and interactive tutorials via Jupyter Notebooks.

### 2.7 Assumptions and Dependencies  
The system relies on university infrastructure for authentication and cloud services for scalability and uptime.

---

## 3. External Interface Requirements  

### 3.1 User Interfaces  
The chatbot’s interface allows users to input queries, view results in real-time, and access feedback statistics on system performance.

### 3.2 Hardware Interfaces  
The system operates on university or cloud-based servers that run Docker containers. The servers must handle multiple users simultaneously and maintain quick response times.

### 3.3 Software Interfaces  
The chatbot integrates with backend systems like **FAISS** and **LangChain** for document retrieval and query processing. Docker containers are used to ensure smooth deployment across platforms.

### 3.4 Communication Interfaces  
The system communicates over secure HTTP/HTTPS protocols, ensuring fast and secure data transmission between users and the backend.

---

## 4. System Features  

### 4.1 System Feature 1: Query Answering  
The chatbot processes queries using natural language understanding tools and retrieves relevant textbook content. Responses include citations and direct links to specific sections of the textbook.

### 4.2 System Feature 2: Feedback Mechanism  
The chatbot allows users to rate its responses. Aggregated feedback data provides insights into system accuracy and performance, driving future improvements.

---

## 5. Other Nonfunctional Requirements  

### 5.1 Performance Requirements  
The system must handle up to 100 concurrent users, providing responses within 3 seconds even during high traffic periods.

### 5.2 Safety Requirements  
The chatbot adheres to university data protection policies and uses encryption for secure communication. DoS protection limits users to 10 queries per minute.

### 5.3 Security Requirements  
The system uses tools like **Burp Suite** and **ZAP** for security testing. Communication is encrypted, and vulnerability scans are conducted regularly.

### 5.4 Software Quality Attributes  
The chatbot is designed for 99.9% uptime and modular updates, ensuring minimal disruption during new deployments.

---

## 6. Other Requirements  
The system must comply with university policies on using third-party tools and services. Administrators are provided with detailed reports on system usage, performance, and user feedback for ongoing monitoring.

---

## 7. Appendices

### Appendix A: Glossary  

- **RAG (Retrieval-Augmented Generation)**: A method that combines document retrieval and AI-generated responses to answer queries using existing documents.  
- **LangChain**: A framework for building applications powered by large language models, such as ChatGPT, facilitating advanced natural language processing.  
- **FAISS (Facebook AI Similarity Search)**: A tool for fast similarity searches and clustering of vectors, useful for efficient textbook content retrieval.  
- **Docker**: A platform that packages applications and their dependencies into containers for easy deployment and scalability across environments.  
- **StreamLit**: A Python-based framework for building interactive web applications, often used in data science and machine learning. It powers the chatbot's frontend interface.  
- **NeMo Guardrails**: A tool ensuring AI systems adhere to predefined safety and interaction rules, providing appropriate responses.  
- **NeMo Curator**: Manages large datasets efficiently, supporting retrieval and generation tasks by organizing data for optimal performance.  
- **Jupyter Notebook**: An interactive development environment that allows developers to create and share live code, visualizations, and documentation. It helps document and test the chatbot’s functionalities.  
- **DoS Protection (Denial-of-Service Protection)**: A security measure that limits the number of queries a user can submit in a short period to prevent server overload.  
- **Python**: A high-level programming language used to develop the chatbot, known for its simplicity and extensive libraries for machine learning, AI, and web development.  
- **Visual Studio Code (IDE)**: An integrated development environment (IDE) popular with developers for writing, debugging, and managing the chatbot’s code, supporting Python and other languages with features like version control and code completion.  
- **GitHub**: A version control platform that allows teams to track changes, collaborate on code, and manage the development process. GitHub also hosts the project's source code, documentation, and project management resources like issues, pull requests, and workflows.  


### Appendix B: Analysis Models  
The chatbot follows a modular architecture, integrating **RAG** for enhanced document retrieval and response generation. Queries are processed by **LangChain**, with relevant content retrieved by **FAISS**. **ChatGPT** then generates detailed responses, enriched with citations and links.

### Appendix C: Project Data  
Key metrics tracked include:
- **chatbotResponseTime**: Measures response time (target: <3 seconds).
- **concurrentUsers**: Tracks system load (up to 100 users).
- **feedbackRating**: User feedback on response quality.
- **DoSProtection**: Prevents system overload by limiting queries.
- **citationList**: Stores textbook citations retrieved for each query.
- **userEngagementMetrics**: Data collected to analyze user interactions, including the number of questions asked, user satisfaction ratings, and response accuracy over time.
