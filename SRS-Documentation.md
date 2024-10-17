# Software Requirements Specification (SRS)  
for AI Chatbot Project  

**Prepared by:**  
Group Name: [csusb_fall2024_cse6550_team4](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/SRS#csusb_fall2024_cse6550-team4)

| S.No | Name                  | Email                           | GitHub Username |
|------|-----------------------|---------------------------------|-----------------|
| 1    | Bhagavath Jerripothula| 008442740@coyote.csusb.edu      | Bhagavath175    |

**Instructor:** [Dr. Nabeel Alzahrani](https://www.csusb.edu/profile/alzahran)  
**Course:** CSE 6550: Software Engineering Concepts - Fall 2024  

---

## Contents  

1. [Introduction](#1-introduction)  
   1.1 [Document Purpose](#11-document-purpose)  
   1.2 [Document Overview](#12-document-overview)  

2. [Overall Description](#2-overall-description)  
   2.1 [Product Perspective](#21-product-perspective)  
   2.2 [Product Functions](#22-product-functions)  
   2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)  
   2.4 [Assumptions and Dependencies](#24-assumptions-and-dependencies)  
   2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)  
   2.6 [Required Tools and Technologies](#26-required-tools-and-technologies)  

3. [External Interface Requirements](#3-external-interface-requirements)  
   3.1 [User Interfaces](#31-user-interfaces)  
   3.2 [Software Interfaces](#32-software-interfaces)  
   3.3 [Hardware Interfaces](#33-hardware-interfaces)  
   3.4 [Communications Interfaces](#34-communications-interfaces)  

4. [System Features](#4-system-features)  
   4.1 [Query Processing](#41-query-processing)  
   4.2 [Feedback Mechanism](#42-feedback-mechanism)  
   4.3 [Usage Statistics and Analytics](#43-usage-statistics-and-analytics)  

5. [Non-functional Requirements](#5-non-functional-requirements)  
   5.1 [Performance Requirements](#51-performance-requirements)  
   5.2 [Security Requirements](#52-security-requirements)  
   5.3 [Usability](#53-usability)  
   5.4 [Availability](#54-availability)  

---

## 1. Introduction  

### 1.1 Document Purpose  
This document specifies the required functionalities, technical details, and performance expectations for the AI chatbot project. The chatbot is designed to support students by automating responses to academic inquiries, offering personalized advice, and managing typical administrative tasks related to university activities.

### 1.2 Document Overview  
The document lays out the system’s core requirements and constraints. It covers the scope of the project, including functionality, user interface design, system architecture, and external integrations. This SRS serves as a reference throughout development and ensures clarity among all stakeholders.

---

## 2. Overall Description  

### 2.1 Product Perspective  
The chatbot acts as an interactive tool that supports both web and mobile access. It streamlines routine tasks that academic advisors typically manage, such as answering common questions and calculating GPA. By offloading these duties, the system enhances overall efficiency in academic advising.

### 2.2 Product Functions  
The chatbot will:
- Handle academic inquiries, including course advice and administrative questions.
- Calculate and display GPA based on user-provided data.
- Suggest personalized courses for students by analyzing their academic progress.

### 2.3 User Classes and Characteristics  
- **Students**: The primary users, looking for academic support and recommendations.
- **Advisors**: Review the chatbot’s suggested answers for correctness.
- **Administrators**: Manage the system's backend and data accuracy.

### 2.4 Assumptions and Dependencies  
The system assumes that students and users have access to a stable internet connection and a device that can support modern web browsers or mobile apps. The chatbot relies on external databases to provide accurate academic information and assumes that these databases will be available and updated regularly.

### 2.5 Design and Implementation Constraints  
The system’s design must meet several technical constraints to ensure compliance, performance, and reliability:
- **FERPA Compliance**: The chatbot must ensure that all student-related data is encrypted and handled in accordance with FERPA regulations to protect privacy.
- **Cross-Platform Compatibility**: The chatbot should offer the same experience across web and mobile platforms, ensuring ease of use regardless of device.
- **Scalability and Performance**: The chatbot must be able to scale efficiently and handle up to 150 concurrent users during high-demand periods, such as registration times, without significant degradation in response times.
- **Database Integration**: The system must integrate seamlessly with CSUSB’s internal databases to provide real-time, accurate information for queries.
- **Response Time**: The chatbot should maintain fast response times, returning results within 2-3 seconds to ensure a smooth user experience.

### 2.6 Required Tools and Technologies  
The development of the AI chatbot requires the following 12 tools and technologies to ensure effective implementation and deployment:

- **Visual Studio Code**: The primary Integrated Development Environment (IDE) used for code writing, debugging, and project management.
- **Docker**: Used to containerize the development environment, ensuring consistency across different platforms and making deployment easier.
- **Mamba**: A lightweight tool for managing Python virtual environments and handling dependencies efficiently.
- **Jupyter**: Allows interactive development and testing of the chatbot, facilitating the documentation of progress and experiments.
- **GitHub**: The main version control system used for collaboration, managing code changes, and storing documentation and project artifacts.
- **Python**: The core programming language used to develop the chatbot's logic, handling data, and integrating AI models.
- **Streamlit**: A framework used to create the chatbot’s user interface, offering easy integration with Python for building interactive web apps.
- **LangChain**: A framework used for handling natural language processing tasks, allowing the chatbot to understand user queries and generate relevant responses.
- **FAISS (Facebook AI Similarity Search)**: A tool used to perform efficient similarity searches in large datasets, enabling the chatbot to retrieve accurate responses based on user input.
- **NeMo Curator**: Utilized to enhance the chatbot’s ability to process language, helping to curate and organize conversational datasets.
- **NeMo Guardrails**: A framework to ensure the chatbot operates within ethical and policy guidelines, avoiding inappropriate or unintended responses.
- **Milvus**: A vector database that stores and indexes large amounts of vector data generated by the chatbot, ensuring quick and efficient retrieval of relevant information.

---

## 3. External Interface Requirements  

### 3.1 User Interfaces  
The chatbot will present a simple, conversational interface that allows students to input their queries and receive real-time responses. It will offer a seamless experience across both web browsers and mobile devices.

### 3.2 Software Interfaces  
The system will securely integrate with the university’s student records database to retrieve accurate and up-to-date academic information. It will also communicate with external APIs for natural language processing and search functionalities.

### 3.3 Hardware Interfaces  
Hosted on servers managed by the university or a cloud provider, the system ensures consistent access and the ability to handle multiple simultaneous users. End users do not require specialized hardware to interact with the chatbot.

### 3.4 Communications Interfaces  
All communications between the user, the chatbot, and backend servers will occur over secure HTTP/HTTPS protocols, ensuring data privacy and integrity during the transfer.

---

## 4. System Features  

### 4.1 Query Processing  
- **Description**: The chatbot processes user-submitted questions using natural language processing algorithms to provide relevant responses.
- **Priority**: High, as the chatbot’s main function is to interpret and respond to user queries efficiently.

### 4.2 Feedback Mechanism  
- **Description**: Users can rate the accuracy and helpfulness of the chatbot’s responses using thumbs-up/thumbs-down options, allowing for ongoing improvements in response quality.

### 4.3 Usage Statistics and Analytics  
- **Description**: The system tracks data on user interactions, including the number of queries processed, common topics, and average response times. This data will be used for performance evaluation and future improvements.

---

## 5. Non-functional Requirements  

### 5.1 Performance Requirements  
The chatbot must handle user queries within a 2-3 second timeframe and be able to support up to 150 concurrent users during peak usage times without experiencing noticeable performance degradation.

### 5.2 Security Requirements  
The system must comply with all relevant data protection laws, including FERPA, to safeguard student records. All communication and data must be encrypted, and user authentication measures must be in place to ensure that only authorized individuals access the system.

### 5.3 Usability  
The user interface must be intuitive and simple to use, requiring minimal training or instruction. It should adhere to accessibility guidelines to ensure that all students, regardless of ability, can effectively use the system.

### 5.4 Availability  
The system must maintain 99.9% uptime, particularly during crucial academic periods such as course registration and finals. It should include robust maintenance schedules to ensure minimal downtime.

---

## Appendix A – Definitions and Acronyms  
- **AI**: Artificial Intelligence  
- **API**: Application Programming Interface  
- **NLP**: Natural Language Processing  
- **FERPA**: Family Educational Rights and Privacy Act  

## Appendix B – References  
- CSUSB Student Information System  
- IEEE Software Engineering Standards  
- Research on AI and Chatbot Technologies
