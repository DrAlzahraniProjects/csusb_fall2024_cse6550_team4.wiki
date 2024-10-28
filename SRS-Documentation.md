# Software Requirements Specification  
for  

**SE research paper chatbot**

**Prepared by** 
 
**Name**: Upputuri, Sai Hemanth(008477008@coyote.csusb.edu)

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

This Software Requirements Specification (SRS) document describes the requirements and specifications for the Paper Chatbot, 
a system designed to facilitate interaction with academic papers. The Paper Chatbot allows users to upload research papers and 
engage in a conversational interface to ask questions, receive summaries, and clarify complex topics within the document. The 
primary goal is to enable users, including students, researchers, and professionals, to efficiently extract information from
lengthy or complex research papers without the need to read the entire document. This document will serve as a blueprint for 
the development team, detailing functional and non-functional requirements, system behavior between users and the chatbot.

### 1.1 Purpose  

The purpose of this Software Requirements Specification (SRS) document is to outline the requirements for the development of 
the Paper Chatbot, an AI-powered tool designed to assist users in extracting, summarizing, and understanding content from academic 
and research papers. The chatbot will provide an interactive Q&A experience, enabling users to query specific sections of a paper 
and receive accurate, context-based answers. This SRS will serve as a foundational document to guide the development team, 
stakeholders, and end-users, ensuring all requirements are thoroughly captured and agreed upon before implementation begins.

### 1.2 Document Conventions  

Throughout this document, we will use a set of conventions to ensure clarity and consistency. Terms such as "system" refer
to the Paper Chatbot application, and "user" designates individuals interacting with the system. Requirements are numbered 
sequentially and prefixed with identifiers for example Functional Requirements (FR). Definitions and abbreviations of technical 
terms are provided in the glossary section to aid in comprehension.

### 1.3 Intended Audience and Reading Suggestions  

This SRS is intended for several key audiences, including project stakeholders, developers, testers, and end-users interested
in understanding the scope and functionalities of the Paper Chatbot. Stakeholders may focus on sections detailing the chatbot’s 
product scope and overall description. Developers and testers will find value in the system feature descriptions and the specific
requirements. End-users, such as students or researchers, can refer to this document to understand the chatbot’s intended 
functionality and limitations.

### 1.4 Product Scope 
 
The Paper Chatbot is designed to serve as an advanced assistant for navigating and comprehending research papers. 
By utilizing natural language processing and machine learning, the chatbot will enable users to interact with content
in ways that simplify learning and support research activities. The chatbot will allow users to upload documents, 
generate summaries, and answer questions based on the content. The system is intended for deployment as a web-based 
platform accessible via standard web browsers. This scope also includes the Paper Chatbot's potential to integrate into 
learning management systems or research tools, making it a valuable addition for institutions and individuals alike.

### 1.5 References  

- GitHub Repository: [csusb_fall2024_cse6550_team4](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4)  
- IEEE SRS Standard Template: [SRS Template](https://dspmuranchi.ac.in/pdf/Blog/srs_template-ieee.pdf)

---

## 2. Overall Description  

### 2.1 Product Perspective  

The Paper Chatbot functions within the broader context of digital tools for knowledge acquisition and academic research assistance. With advancements in artificial intelligence, it has become feasible to design systems that can process, summarize, and analyze documents effectively. The chatbot seeks to bridge the gap between users and dense academic texts, enabling users to ask questions in conversational language and receive targeted, concise answers. Compared to traditional text analysis tools, the Paper Chatbot offers an interactive approach, empowering users to query specific document sections, understand complex topics more easily, and extract actionable insights from lengthy papers.

### 2.2 Product Features 
 
The Paper Chatbot will provide several primary functions to users. First, it allows users to upload and process documents, extracting and storing text for efficient querying. Following the upload, users can request a summary, which condenses the document's content into an easily digestible format. The core functionality lies in the chatbot’s ability to respond to user questions based on the document's contents, parsing user inputs and returning contextually relevant responses. Additionally, the chatbot will provide in-text references or citations within responses, ensuring users understand the information source.

### 2.3 User Classes and Characteristics  

The chatbot is designed with several user types in mind. Students represent a primary user group, typically seeking assistance in understanding complex academic content for their studies. Researchers form another significant user base, as they often need to identify relevant information quickly within extensive research papers. Lastly, Professionals who rely on technical literature in fields such as engineering, law, or medicine may use the chatbot to obtain quick summaries and extract specific insights without needing to read through every detail manually. Each user class is characterized by a need for reliable, accurate, and clear information processing within the chatbot environment.

### 2.4 Operating Environment  

The Paper Chatbot will operate as a web-based application accessible on various devices, including desktops, laptops, and tablets. The application is optimized for compatibility with major operating systems, including Windows, macOS, and Linux. The Paper Chatbot system can be hosted either on university servers or in the cloud, depending on how it's set up. This setup is built to handle a large number of users, allowing up to 100 people to use it at the same time, while keeping response times under 3 seconds.

Using cloud-based hosting makes it easier to update and maintain the chatbot without needing to take it offline, so users always have access to the latest version. The system can also connect with the university’s login system, so only authorized users, like students and teachers, are able to access the chatbot’s features.

### 2.5 Design and Implementation Constraints 

The SE paper chatbot is designed and set up with specific requirements to ensure it runs smoothly and meets high standards for performance and security. It uses several advanced AI tools, such as ChatGPT and LangChain, for natural language processing, and FAISS for quick document searches. The chatbot also includes Mistral 7b, a powerful language model that improves response quality. To manage the large datasets it uses, the system relies on NeMo Curator, and NeMo Guardrails is in place to ensure all chatbot responses meet safety and appropriateness standards.

To make it easy to scale, the chatbot runs inside Docker containers, which package all necessary files, like the main application, configuration files, and dependencies, to keep everything organized and easily deployable. The chatbot is available on port 5004 for Team 4's deployment and can support up to 100 users at once, with response times under 3 seconds. For security, there’s Denial-of-Service (DoS) protection, which limits users to 10 queries per minute to prevent overloading the system.
 
- **Natural Language Processing**: The chatbot uses AI models, including ChatGPT and LangChain, to handle natural language queries. FAISS is used for fast document retrieval.
- **Language Model**: Mistral 7b is employed to enhance the chatbot’s response quality.
- **Dataset Management**: NeMo Curator manages large datasets that drive document retrieval.
- **Safety and Interaction Guidelines**: NeMo Guardrails ensures the chatbot adheres to safety and content guidelines.
- **Docker Deployment**: The chatbot is packaged in Docker containers, with components like `app.py`, `Dockerfile`, and `requirements.txt` ensuring consistent performance.
- **Scalability**: The system supports up to 100 concurrent users and ensures a response time under 3 seconds. Port 5004 is used for Team 4’s deployment.
- **DoS Protection**: To avoid overload, users are limited to 10 queries per minute.
- **GitHub Features**: Various GitHub tools like **Pages**, **Wiki**, **Copilot**, **Projects**, **Issue Tracking**, and **Pull Requests** support development, documentation, and collaboration.

### 2.6 User Documentation  
The SE paper chatbot project offers detailed documentation to help both developers and users understand and work with the system. The README file covers the project’s goals, how to install it, and how to deploy the chatbot using Docker. It also gives a quick overview of the main technologies the chatbot uses, like ChatGPT, FAISS, LangChain, and Mistral 7b.

There’s also a Wiki, which serves as a central place for more detailed information, including the Software Requirements Specification (SRS), architecture design, and a step-by-step setup guide. Additionally, a Jupyter Notebook is included, providing an interactive way for users and developers to explore the chatbot’s features. The notebook explains key code elements, offers tutorials, and demonstrates how the chatbot processes queries and retrieves information, which is especially helpful for users who want a deeper technical understanding of the system.

### 2.7 Assumptions and Dependencies  
The successful implementation of the chatbot assumes that the documents uploaded are in English and formatted correctly for text extraction. Dependencies include the availability and compatibility of LLM (Large language model) frameworks and libraries for PDF processing. Additionally, we assume that users have access to reliable internet to interact with the online platform effectively.

---

## 3. External Interface Requirements  

### 3.1 User Interfaces 
 
The chatbot interface consists of a simple chat window where users can type questions and receive answers, a file upload button for document submission, and a response window displaying answers. The user interface should be intuitive, with minimal input fields and buttons, ensuring that users of all technical skill levels can navigate the application easily.

The SE paper chatbot interface is simple and easy to use, making it accessible to people with different levels of technical experience. Built with StreamLit, the interface lets users type in questions, get quick answers, and use other features like giving feedback on how accurate the responses.

# # ##  Fig. 1: Low-Fidelity Diagram for SE Research Paper Chatbot Interface
![SRS image](https://github.com/user-attachments/assets/7543abe5-bf44-454d-9bc3-e72cacfb91ac)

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
