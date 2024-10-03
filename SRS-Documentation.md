# Software Requirements Specification
*Campus IT support chatbot*

Prepared by  
*Group Name:* - [csusb_fall2024_cse6550_team4](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4)  
## Prepared by 

| Name           | Student # | E-mail                  | Student GitHub username |
|----------------|-----------|-------------------------|-------------------------|
|  Shaik,Mohammed Farook | 008437371| 008437371@coyote.csusb.edu|farook3639|
| Jerripothula,Saurab Venkat Sai Bhagavath  | 008442740 | 008442740@coyote.csusb.edu|Bhagavath175|
|   Shaik, Fiza | 008451294 | 008451294@coyote.csusb.edu|Fizashaik12|
|   Shaik, Mohammad Reyaz | 008480557 | 008480557@coyote.csusb.edu |MohammadReyazT4|
|   Yeresi, Manohar Reddy | 008148927 |008148927@coyote.csusb.edu |Manohar008148927|
|   Vinjamuri, Sai Krishna |008501565 |008501565@coyote.csusb.edu |SaiKrishna1565|
|  Vangala, Mukesh Siva Subramanyam | 008445808 | 008445808@coyote.csusb.edu |Mukesh008759823|
|  Vij, Lakshita  |008437670 |008437670@coyote.csusb.edu |lakshita470|
|  Yalamanchili, Venkat | 008769690 | 008769690@coyote.csusb.edu|venkat-coyote|
|   Uppari, Vaishnavi |008448837 | 008448837@coyote.csusb.edu |Vaishnaviuppari37|
|   Vajja, Lok Sai|008440725| 0008440725@coyote.csusb.edu> |Lok Sai Vajja|
|   Velpula, Jaya Chandu|008769664 |008769664@coyote.csusb.edu |Jaya1809|
|   Settipalli, Aditya| 008782560 | 008782560@coyote.csusb.edu |SAditya0410|

*Professor:* - [Dr. Alzahrani](https://www.csusb.edu/profile/alzahran)

*Course:* CSE 6550: Software Engineer Concepts - Fall 2024 
## Contents
- [1 Introduction](#1-introduction)
- [2 Description](#2-overall-description)
- [3 Individual Requirements](#3-Individual-requirements)
- [4 Other Non-functional Requirements](#4-other-non-functional-requirements)
- [5 Validation and Verification](#5-Validation-and-Verification)
- [Appendix - Group Log](#appendix---group-log)

---
# 1 Introduction
### 1.1 Document Purpose

This document outlines the software specifications needed to create a research paper chatbot for the software engineering department. The chatbot will assist users by streamlining the research process, providing automated access to relevant papers and resources, and answering queries related to software engineering topics. By facilitating easier navigation of research materials, the chatbot aims to enhance the efficiency of academic research and support students and faculty in their scholarly endeavors.
### 1.2 Product Scope

The goal of the SE Research Paper Chatbot is to provide students and faculty with an intuitive interface for accessing research materials and obtaining assistance with software engineering topics. By delivering quick responses to queries and facilitating easy navigation of relevant resources, the chatbot aims to enhance the research experience, reduce search times, and improve overall satisfaction among users engaged in academic work.

### 1.3 Intended Audience and Document Overview

The client (university staff) and developers, project managers, and testers are the intended recipients of this document. The SRS is divided into sections that cover the general overview of the product, particular functional and non-functional requirements, and appendices that include a group log and data dictionary. Before focusing on the details, readers are advised to read the summary in its entirety to gain perspective.

### 1.4 Definitions, Acronyms and Abbreviations
- *SRS*: Software Requirements Specification
- *AI*: Artificial Intelligence
- *FR*: Functional Requirement
- *DoS*: Denial of Service

---

# 2 Overall Description
### 2.1 Product Overview
The SE Research Paper Chatbot will function as a web-based tool designed to streamline access to research materials for students and faculty in software engineering. Through an interactive chat interface, users can utilize it as a self-service resource to address common queries related to research papers and topics. To provide accurate and timely responses, the chatbot will integrate with existing databases and academic resources available at the university.

### 2.2 Product Functionality
-Respond to frequently asked questions about software engineering research.
-Provide step-by-step guides for accessing and utilizing research resources.
-Offer links to relevant research papers, articles, and documentation.
-Escalate complex inquiries to faculty or research support staff.

### 2.3 Design and Implementation Constraints

- The chatbot must be compatible with existing university IT systems.
- It should be developed using Python and deployable on a cloud platform.
- User data must be handled in compliance with university data protection policies.

---

# 3 Specific Requirements
### 3.1 External Interface Requirements
#### 3.1.1 User Interfaces
The university portal will provide access to the chatbot's web-based interface. Users will communicate with one another using a chat box that allows text entry and button choices, including liking and disliking the answer.

#### 3.1.2 Hardware Interfaces
The system will operate on standard web servers and will not require specific hardware interfaces beyond standard hosting capabilities.

#### 3.1.3 Software Interfaces
In order to gather data and handle user inquiries, the chatbot will establish a connection with the university's databases.

### 3.2 Functional Requirements
| ID  | Requirement                                   | Priority |
|-----|-----------------------------------------------|----------|
| FR-1| Chatbot shall respond to queries in less than 3 seconds. | High     |
| FR-2| Chatbot shall provide citations for answers.  | Medium   |
| FR-3| Chatbot shall allow users to rate answers (right/wrong) in the form of like and dislike. | Medium   |
| FR-4| Chatbot shall generate a 10-statistic report. | High     |

---

### 3.3 System Models

#### 3.3.1 Use case



---

<html>
<body>
<!--StartFragment--><h3>4. Other Non-functional Requirements</h3><ul><li><strong>Performance</strong>: The system should be capable of supporting up to 100 concurrent users efficiently.</li><li><strong>Security</strong>: Must incorporate protection mechanisms against Denial of Service (DoS) attacks.</li><li><strong>Usability</strong>: The interface must be simple, user-friendly, and align with the design of contemporary chatbot systems.</li><li><strong>Maintainability</strong>: The code architecture should be modular to ensure ease of maintenance and facilitate future updates.</li></ul><hr><h3>5. Validation and Verification</h3><h4>5.1 Testing Methods</h4><ul><li><strong>Performance Testing</strong>: Verify that response times meet the predefined performance criteria.</li><li><strong>Usability Testing</strong>: Conduct user feedback sessions to gather insights and assess the user-friendliness of the interface and functionality.</li><li><strong>Security Testing</strong>: Use tools like Burp Suite and Zed Attack Proxy to identify vulnerabilities and ensure they are resolved.</li></ul><h4>5.2 Acceptance Criteria</h4><ul><li>All functional requirements must be implemented and thoroughly validated.</li><li>The chatbot should consistently meet the response time benchmark of under 3 seconds.</li><li>User feedback and engagement metrics should be accurately collected and reported.</li></ul><hr><h3>Appendix</h3>
<h4>Data Dictionary</h4>

| Variable/Constant      | Description                                    | Possible States/Values               | Operations/Requirements                            |
|------------------------|------------------------------------------------|--------------------------------------|----------------------------------------------------|
| **userQuery**           | User’s input or question related to IT support | Text input                          | Processes the user's query for generating responses |
| **chatbotResponseTime** | Time taken for the chatbot to respond          | Numeric (in seconds)                | Must be less than 3 seconds (FR-1)                 |
| **response**            | Chatbot's generated answer                    | Text output                         | Provides relevant information or troubleshooting steps |
| **feedbackRating**      | User’s feedback on the response                | ‘Like’, ‘Dislike’                   | Used to monitor user satisfaction (FR-4)           |
| **userEngagementMetrics** | Metrics tracking user interactions            | Data points                         | Tracks engagement for performance monitoring (FR-3) |
| **report**              | Statistical report generated by the system    | 10 statistics (numeric, text)       | Required for admin purposes (FR-5)                 |
| **systemStatus**        | Current operational status of the chatbot      | Enum: ‘Active’, ‘Idle’, ‘Error’     | Monitors the system's health and functionality      |
| **citationList**        | Citations used in the chatbot's responses      | Array of text links                 | Ensures transparency and reliability (FR-2)        |
| **concurrentUsers**     | Number of active users at a given time         | Numeric                             | System must handle 100 concurrent users            |
| **dataFetch**           | Data retrieved from the IT database            | JSON data                           | Fetches relevant data to respond to user queries   |
| **DoSProtection**       | System's ability to defend against DoS attacks | Boolean: ‘Enabled’, ‘Disabled’      | Must be enabled to ensure security                 |
| **userSessionID**       | Unique identifier for each user session        | Alphanumeric                        | Tracks sessions for response personalization       |
| **serverStatus**        | Health status of the server                    | Enum: ‘Running’, ‘Down’, ‘Maintenance’ | Reflects server status for operational integrity    |
| **chatWindowState**     | State of the chat window                       | Enum: ‘Open’, ‘Closed’              | Monitors if the user is currently engaged in chat  |
| **userLanguage**        | Language preference for chatbot responses      | Enum: ‘English’, ‘Spanish’, ‘French’, etc. | Provides localized responses based on user settings |


## Group Log
Meeting Hours:
- Every Monday and Friday from 12:00pm(PST) to 1:00pm(PST)

## References

- [GitHub Repository](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4)
- [Project Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki)

<!--EndFragment-->
</body>
</html>