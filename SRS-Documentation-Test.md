# Software Requirements Specification

---

**Software Requirements Specification for AI Chatbot Project**

**Version 1.0 approved**

**Prepared by:** Bhagavath Jerripothula

**Organization:** California State University San Bernardino

**Date Created:** 10/09/2024

---

## Revision History

| Name      | Date       | Reason for Changes | Version |
|-----------|------------|--------------------|---------|
| NA        | NA         | NA                 | 1.0     |

---

# Table of Contents

1. [Introduction](#1-introduction)  
   1.1 [Purpose](#11-purpose)  
   1.2 [Document Conventions](#12-document-conventions)  
   1.3 [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)  
   1.4 [Product Scope](#14-product-scope)  
   1.5 [References](#15-references)

2. [Overall Description](#2-overall-description)  
   2.1 [Product Perspective](#21-product-perspective)  
   2.2 [Product Functions](#22-product-functions)  
   2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)  
   2.4 [Operating Environment](#24-operating-environment)  
   2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)  
   2.6 [User Documentation](#26-user-documentation)  
   2.7 [Assumptions and Dependencies](#27-assumptions-and-dependencies)

3. [External Interface Requirements](#3-external-interface-requirements)  
   3.1 [User Interfaces](#31-user-interfaces)  
   3.2 [Hardware Interfaces](#32-hardware-interfaces)  
   3.3 [Software Interfaces](#33-software-interfaces)  
   3.4 [Communications Interfaces](#34-communications-interfaces)

4. [System Features](#4-system-features)  
   4.1 [System Feature 1: Query Processing](#41-system-feature-1-query-processing)

5. [Other Nonfunctional Requirements](#5-other-nonfunctional-requirements)  
   5.1 [Performance Requirements](#51-performance-requirements)  
   5.2 [Safety Requirements](#52-safety-requirements)  
   5.3 [Security Requirements](#53-security-requirements)  
   5.4 [Software Quality Attributes](#54-software-quality-attributes)  
   5.5 [Business Rules](#55-business-rules)

6. [Other Requirements](#6-other-requirements)

[Appendix A: Glossary](#appendix-a-glossary)

[Appendix B: Analysis Models](#appendix-b-analysis-models)

[Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)

---

# 1. Introduction

## 1.1 Purpose
This Software Requirements Specification (SRS) outlines the functional and non-functional requirements for the AI Chatbot project. The chatbot is intended to serve multiple use cases, including Campus IT support, CSE academic advising, SE textbook referencing, and SE research paper inquiries. The scope of this SRS covers the development and deployment of the chatbot within the CSE department’s web server environment.

## 1.2 Document Conventions
- **TBD** is used as a placeholder where details are yet to be determined.
- Requirements labeled with "REQ" followed by a number (e.g., REQ-1) are mandatory.
- Priorities are indicated as **High**, **Medium**, or **Low** based on their importance.

## 1.3 Intended Audience and Reading Suggestions
This document is intended for the following readers:
- **Developers**: To understand the system requirements for coding and implementation.
- **Project Managers**: To track progress and ensure all requirements are met.
- **Testers**: To validate that the chatbot meets the documented requirements.
- **Users**: To gain insight into the chatbot's capabilities and intended use cases.

It is recommended to start with the introduction and overall description before diving into the specific functional and non-functional requirements.

## 1.4 Product Scope
The AI Chatbot will be capable of handling user queries related to campus IT, academic advising, textbooks, and research papers. The chatbot will integrate with Docker, LangChain, FAISS, and be hosted on the CSE department’s web server. The main goal is to provide responses in under 3 seconds with built-in rate limiting and security mechanisms.

## 1.5 References
- IEEE Standard for Software Requirements Specifications (IEEE 830-1998)
- [GitHub Documentation](https://docs.github.com/)
- [Docker Documentation](https://docs.docker.com/)

---

# 2. Overall Description

## 2.1 Product Perspective
The AI Chatbot is a web-based application designed to integrate with the CSE department’s server, developed as part of a course project. It will leverage Docker for containerization and be powered by generative AI tools such as LangChain for retrieval-augmented generation and FAISS for vector search.

## 2.2 Product Functions
- **Query Processing**: The chatbot will process user queries based on its predefined corpus.
- **User Feedback**: Users will rate the responses as correct or incorrect.
- **Statistics Reporting**: The system will track user interactions, response times, and engagement metrics.
  
## 2.3 User Classes and Characteristics
- **Students**: Querying for IT support and academic advice.
- **Faculty**: Accessing research papers or advising students.
- **Researchers**: Searching for relevant research materials.

## 2.4 Operating Environment
- Dockerized container running on the CSE department server.
- Supports Linux, MacOS, and Windows 11.

## 2.5 Design and Implementation Constraints
- Response time must be under 3 seconds.
- Docker containers must run seamlessly on all required platforms.
- Security protocols, including rate limiting and vulnerability testing, must be implemented.

## 2.6 User Documentation
The system will include:
- Online help files.
- User guides for interacting with the chatbot.

## 2.7 Assumptions and Dependencies
- Docker must be installed on the CSE department server.
- Users must have a stable internet connection to interact with the chatbot.

---

# 3. External Interface Requirements

## 3.1 User Interfaces
- Simple, intuitive interface similar to ChatGPT.
- Feedback icons for user rating.

## 3.2 Hardware Interfaces
- The chatbot will interact with server hardware through Docker containers.

## 3.3 Software Interfaces
- Interfaces with LangChain for AI processing.
- Integration with FAISS for vector-based search.

## 3.4 Communications Interfaces
- HTTP/HTTPS for communication.
- Supports ports `5001-5004` for different team containers.

---

# 4. System Features

## 4.1 System Feature 1: Query Processing

### 4.1.1 Description and Priority
This feature allows users to query the chatbot on topics such as IT support, academic advising, textbooks, and research papers. The priority is **High**.

### 4.1.2 Stimulus/Response Sequences
- **Stimulus**: User submits a query.
- **Response**: Chatbot responds with relevant information from its corpus within 3 seconds.

### 4.1.3 Functional Requirements
- **REQ-1**: The chatbot must process queries and respond within 3 seconds.
- **REQ-2**: The chatbot must provide feedback options (correct/incorrect) for user responses.

---

# 5. Other Nonfunctional Requirements

## 5.1 Performance Requirements
- **REQ-3**: The chatbot must support at least 100 concurrent users.
- **REQ-4**: Response time must not exceed 3 seconds.

## 5.2 Safety Requirements
No specific safety requirements.

## 5.3 Security Requirements
- **REQ-5**: Rate limiting to 10 queries per minute.
- **REQ-6**: Integration with Burp Suite and ZAP for vulnerability testing.

## 5.4 Software Quality Attributes
- **Availability**: 99.9% uptime is required.
- **Maintainability**: All code and documentation must be hosted on GitHub.

## 5.5 Business Rules
N/A

---

# 6. Other Requirements
No additional requirements at this time.

---

# Appendix A: Glossary
- **AI**: Artificial Intelligence
- **RAG**: Retrieval-Augmented Generation
- **Docker**: A platform for developing, shipping, and running applications in containers.

---

# Appendix B: Analysis Models
Analysis models such as Data Flow Diagrams (DFD) or Entity-Relationship Diagrams (ERD) will be provided in separate documentation.

---

# Appendix C: To Be Determined List
- Exact corpus sources for each chatbot (TBD).
- Final design of user interface (TBD).
