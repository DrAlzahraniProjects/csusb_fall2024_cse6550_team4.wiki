# 1. Introduction

## 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) is to define the functionalities, design constraints, and system requirements for the AI chatbot developed as part of the CSE course project. This chatbot is intended to serve multiple use cases, including Campus IT support, CSE academic advising, SE textbook reference, and SE research paper queries. This document will guide developers, testers, and stakeholders throughout the project's lifecycle.

## 1.2 Scope
This project involves developing a chatbot that answers queries in less than 3 seconds, is based on Docker containers, and integrates with the CSE department’s web server. The chatbot will utilize generative AI technologies such as LangChain and FAISS to process corpus-based responses. Key features include response time analysis, user engagement tracking, and detailed statistics reporting.

## 1.3 Definitions, Acronyms, and Abbreviations
- **AI**: Artificial Intelligence
- **RAG**: Retrieval-Augmented Generation
- **Docker**: A platform for developing, shipping, and running applications inside containers
- **SRS**: Software Requirements Specification
- **FAISS**: Facebook AI Similarity Search

## 1.4 References
- [IEEE SRS Standards](https://standards.ieee.org/standard/830-1998.html)
- [GitHub Documentation](https://docs.github.com/en)
- [Docker Documentation](https://docs.docker.com/)
- [LangChain Documentation](https://langchain.com/)

## 1.5 Overview
This document provides a detailed description of the functional and non-functional requirements for the AI chatbot. It covers the system's interaction with external interfaces, design and implementation constraints, and security considerations.

---

# 2. Overall Description

## 2.1 Product Perspective
The AI chatbot is designed as a web-based application deployed in a Docker container and hosted on the CSE department’s server. It will use existing AI technologies, such as LangChain and FAISS, to retrieve information from a pre-defined corpus, and provide real-time responses to user queries. The system must integrate seamlessly with the CSE department’s server environment and maintain high performance with minimal latency.

## 2.2 Product Features
The following are the core features of the chatbot:
- **Query Response**: Provide responses within 3 seconds.
- **Corpus Retrieval**: Answers are generated based on predefined datasets such as IT support documentation, CSE advising resources, textbooks, and research papers.
- **User Feedback**: Users can provide feedback by rating answers as correct or incorrect.
- **Statistics Reporting**: The chatbot will generate reports tracking the number of queries, response times, correct/incorrect answers, and user satisfaction.

## 2.3 User Classes and Characteristics
- **Students**: Querying for IT support or academic advising.
- **Faculty**: Using the chatbot for academic advising or research-related inquiries.
- **Researchers**: Accessing research paper-related information.

## 2.4 Operating Environment
The chatbot will run in a Docker container and be accessible via the CSE department’s web server. It will operate on the following platforms:
- **Linux**
- **MacOS**
- **Windows 11**

## 2.5 Design and Implementation Constraints
- **Performance**: All queries must be processed within 3 seconds.
- **Dockerized Environment**: The application must be containerized using Docker for deployment.
- **Security**: The chatbot must include protections against denial-of-service (DoS) attacks, such as rate-limiting users to 10 queries per minute.

## 2.6 Assumptions and Dependencies
- Users have access to a stable internet connection.
- Docker is fully configured on the CSE department's server for deployment.
- The chatbot’s corpus is regularly updated to ensure accurate and relevant responses.

---

# 3. Specific Requirements

## 3.1 External Interface Requirements

### 3.1.1 User Interfaces
- The user interface must be simple and intuitive, modeled after ChatGPT.
- Feedback icons will allow users to mark responses as correct or incorrect.
- The chatbot must provide clear, readable text and highlight citations where necessary.

### 3.1.2 Hardware Interfaces
- The application will run on the CSE department’s server using Docker. It must be capable of handling concurrent users across different platforms (Linux, MacOS, Windows).

### 3.1.3 Software Interfaces
- The chatbot will integrate with external libraries and APIs such as LangChain for query retrieval and FAISS for vector-based searches.
- The application must interface with GitHub for version control, project management, and deployment automation.

### 3.1.4 Communications Interfaces
- The system will use HTTP/HTTPS protocols for communication between the client and the server.
- The chatbot will operate on ports `5001-5004` as defined by the respective teams (e.g., `team1-app: 0.0.0.0:5001/tcp`).

## 3.2 Functional Requirements

### 3.2.1 Query Processing
- The chatbot will accept user queries and return responses based on its corpus in less than 3 seconds.
- The chatbot must use retrieval-augmented generation (RAG) techniques to enhance the quality and relevance of responses.

### 3.2.2 User Feedback System
- Users will be able to rate responses using "correct" and "incorrect" icons.
- User feedback will be stored in a log file or database and analyzed to improve chatbot accuracy over time.

### 3.2.3 Statistics Reporting
- The chatbot will generate the following statistics:
  - Number of questions asked.
  - Number of correct and incorrect answers.
  - Average response time per query.
  - Common keywords or topics queried.
  - User satisfaction ratings.
  - Daily and overall user engagement metrics.

### 3.2.4 Rate Limiting
- The chatbot will implement rate-limiting: no more than 10 questions per user per minute. If exceeded, the system will return an error message prompting the user to wait 3 minutes before trying again.

---

# 4. Performance Requirements
- All responses must be provided within a maximum of 3 seconds.
- The system should support at least 100 concurrent users.
- The uptime requirement for the system is 99.9%.

---

# 5. Logical Database Requirements
- If a database is required, it will store:
  - User queries and responses.
  - Feedback ratings (correct/incorrect).
  - Statistics such as engagement, response times, and satisfaction metrics.

For now, the chatbot is designed to handle real-time queries without persistent database storage, relying on in-memory data structures for rapid access and response.

---

# 6. Design Constraints

## 6.1 Standards Compliance
- The chatbot must adhere to IEEE SRS standards and guidelines for software documentation.
- Docker and GitHub standards must be followed for containerization and project management.

## 6.2 Security
- The system must include protections against potential DoS attacks by limiting the rate of user queries.
- Vulnerability testing must be conducted using Burp Suite and ZAP, with all identified issues addressed in the Docker image.

---

# 7. Other Non-Functional Requirements

## 7.1 Reliability
- The system must provide reliable and consistent responses within the performance limits.

## 7.2 Maintainability
- The project’s codebase, documentation, and all other artifacts must be stored in GitHub for easy version control and collaborative work.
- The project must use GitHub features such as Issues, Pull Requests, and Actions for continuous integration and tracking.

## 7.3 Portability
- The chatbot must be deployable on Linux, MacOS, and Windows environments without requiring modifications to the code.

## 7.4 Usability
- The user interface must be simple and familiar, resembling the ChatGPT interaction model to minimize the learning curve for users.

---

# 8. Appendices

## 8.1 Assumptions and Dependencies
- Docker must be configured on the target server.
- The chatbot’s corpus data must be relevant and updated regularly.
- Users are expected to have access to a stable internet connection.

## 8.2 Glossary
- **AI**: Artificial Intelligence
- **RAG**: Retrieval-Augmented Generation
- **Docker**: A containerization platform for applications
