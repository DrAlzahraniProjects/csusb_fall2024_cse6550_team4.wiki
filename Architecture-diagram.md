[Component diagram](#Component-diagram)<br/>
[data flow diagram](#data-flow-diagram)<br/>
[Deployment diagram](#Deployment-diagram)<br/>
[Class diagram](#Class-diagram)<br/>
[Sequence diagram](#Sequence-diagram)<br/>
[Usecase diagram](#Usecase-diagram)<br/>
[Activity diagram](#activity-diagram)<br/>

## Component diagram
Purpose: Illustrates the individual components that make up the system and their relationships. Each component could be a module or service.

Use Case: When you want to show how individual parts of the system (e.g., UI, RAG, FAISS, Docker) interact.

Example: Streamlit Frontend → Backend API → FAISS Retrieval → RAG Model → Knowledge Base
```
https://www.plantuml.com/plantuml/uml/PPB1gk9044Nt-OeYUtzW5eEECY88esbrN-cKfZ7f3jMb8iFxzrUsuT545oBUa-BUG-PHaENMTyM0zeeNWhAYICYsXG47ObYsA7MG4luNe9_qPKC_14zUe3n6PJPUYCzegGICSDnCeVsD-0ax3fPY39oe_MvALIJiw8uTc6SKwXDMcIcsyF5136lon2ZZjSLwYgrGiCP8ALxzcSP6K5mKPoCSMASJ9z0SFku4ysekPCK5_xxsxwFxwTQzwjIkS_84Oz7xyUB950a-Rc0s-wspuHSaQKbAYlG_ZNIgHgCaQh9S0yrrXEQZ9D8VdRho0ZiSY6C6gWm53VdcXsvoIcEbj91IeqK2L3ezyjQRW-QWu3PSnWWUJbfOEi6Na7oRWcd0tJK4VucQMiNc2rMS4ikMx1Kg58AjwvqaufHNLtrm3WovLKUn-2hcMb7Vrcy0
```
![image](https://github.com/user-attachments/assets/dc7777d5-9063-458e-bb69-09704061850d)



## Data flow diagram
Purpose: Focuses on the flow of data through the system, highlighting how data moves between components.

Use Case: Useful when you want to visualize how information is processed and passed between components.

Example: Shows how a user query moves from Streamlit to FAISS, RAG processes it, and the response is returned to the user.

```
https://www.plantuml.com/plantuml/uml/RP71Ri8m38RlVGgBqtP0k-ymmTOD8I6DDl00Nkf1HPkYn0LLqzvzTjimXfRZ_pdsxz-pmEYvhQi4BJSUje5yadYoZ6vN4KnKWALZyfzeQG8OOBk4hmJazMmwVLBb4Lwr2BAMVFSFNVlcL1O4RqJ51zf3ylrdZEa2KwrLbaAWC1b7tBtioHuWHoPObNN9z-eWVLyFTAmVflOe6qbEx4iw4QpnI3xqB3S3Mv0ZhntdBfp9zso-k76K8YCOoUJAJ4w1qDlzTTFqUM26aSl0fHraiz5-swKce7ub0aEk6FDHGK6c-hogclD3IgvBia7EZSWnY_X7H64oJzXbkvmgEg7ZqL4YD3RGejQxI8RlicTq4diKiKBGvLmt4SL5zAP2qp8SA-nkeDa8MZMxtnlFP4vRLpy0
```
![image](https://github.com/user-attachments/assets/d8df6da5-4f82-4972-8bcb-81d462c4e9a5)


## Deployment diagram

Purpose: Shows how software components are deployed on physical or virtual hardware, including servers, cloud services, and containers.

Use Case: When describing how the system is deployed in real-world environments (e.g., local, cloud, or container-based environments).

Example:
Docker container: Application components (Streamlit, FAISS, RAG, etc.) deployed in containers on different nodes or servers.
Cloud services for data storage (e.g., AWS S3 for research papers).


```
https://www.plantuml.com/plantuml/uml/TP8nRy8m48Lt_ueJE-hEK44RKLNgG4dRfM8mvY4i7ASwNu9GrVzUJ6A43CduxdrvT-UR1j4iJUMKhpUWqMS0Ku7M6epeLz7f-pvhhrx0MssmKd-gDpzfiuVVK0bkmHV_UmC-qe9hWn1gNdNg4i8MhNPK7eEWwkMP3mSmlS23jLpSfMYnGQm9zC4n9XMAkeo_5XYnjU_5hyP5V6sTbIELHdiFlcgqqABNEY3lDEbdQpudZSUFjyFGXCeuyrbNURc3iYOZyxo3sTDI2-ZDLbPKxXbCcpbN7nuA-C6qVBEHwZsfpTpIasd-ICmXPaTBEBJQ2otq3pWCaZVFblQIkDpGS_cE9ya1weY1PxXp3obn3cpM9qdTFOCKV7sh7HphjAsPhZ6BeAOdNrEvVm00
```
![image](https://github.com/user-attachments/assets/325cf60f-69a0-4a57-8a96-450c84911249)

## Class diagram

Purpose: Shows the structure of the system by illustrating the classes and their relationships.

Use Case: More relevant in object-oriented programming environments to represent data models.

Example: Could represent the entities involved like queries, documents, users, feedback, etc.

```
https://www.plantuml.com/plantuml/uml/RLJDRjim3BxxANHqiFO5SXZQPUWme8SspdOPTb1ajXLYYnb9PmYAlVjCMOfZrqVp-o6fZ_0TYoNfsgPmZMKsFnZ8l1V6V7hkWCvcRIeX7rwryaHuyZKy0DHxwmxbgaTzaE9VaSHHqhCSC6EoIPyHAlzCF5L_GbyhRVC6xh2r0e--zL8gj4Tim8RHVWkz34wsgSuiq0x-gGXVqNKj1E7oE7I4-lb3jqpwzNjqpRN1RkUbWSdMzvsy8KrA6moYYadDYnMFOInUEjm7_Wlq3GAGbVmkwHC6iApHyMJ0rO9HfIrOlECTMNV8IJtYwnRuY86XzBn18d1oURyRGmdS-HRMvgL1ApUcOw2SP8nnbSAuUfZgYL30nRNU5r9IZ-zrddCnivzTetlkVUFbN3aRGfvQFnwGhWaUE2Q_XIEIg4aynzlRp_FJwdj2g8VgI9g_Z_BIqPgyQp5pKjtii5GruAd135VDU3RhB8TBZOjvvAhGCVFW0xv8MrgYJpX9biQV1DMpOqf6Op8nfs8n15L-qGQXhe1EiOzYvWN9p58fYhkUfd-9_m00
```
![image](https://github.com/user-attachments/assets/64debb79-52f7-4f03-a19c-9a0a88e6536d)

## Sequence diagram

Purpose: Describes the sequence of interactions between system components, showing how data flows step-by-step.

Use Case: To depict the specific flow of data, especially useful for understanding a process (e.g., from user query to generated response).

Example:
User sends a query via Streamlit UI.
The query is sent to the backend.
FAISS retrieves the relevant papers.
RAG processes and generates a response.
The response is sent back to the UI.

```
https://www.plantuml.com/plantuml/uml/RPB1JiCm38RlUOgymCIT0zfW325n60lZxgL6YvOca-rkwjlZi52jLIzLu__x_ITnbYn0qhNHW9TCTiz8fdpiuidkt-sZVKsYgyyEgJTQqFBV_vQoH-PCYZXCJIKccjBhx7Gjw2NafF3B4Vt9xa3GVeGsY1a3Yxc0LOpv-h36D1UmGw605uYkPy5MyIfRICtztgPWsHm8781HJHiKVzHcKOaaTWjd93O3i9XDqaf7gS9p0Ql4LwGtJ4WWvIpAClyR9kfmvxM2vGGretQg8oWJKcuT-1oXhzfuRkM6noOd884bUFuYy2SSHhT1R0vQCTzTBC6748FqpaDAjuRFAYhea2utbqhs9vEzDmHaOvQAbTVq2m00
```
![image](https://github.com/user-attachments/assets/3dfee848-894c-458c-862e-8cf2c1833b42)
## Usecase diagram

Purpose: Illustrates different ways in which users interact with the system.

Use Case: Typically used to depict all possible user interactions with the system.

Example: Users can ask queries, receive answers, provide feedback, etc.

```
https://www.plantuml.com/plantuml/uml/LT0_JyCm50Jm_NsAK_SEzC-AYY8nCK1HsL-SWrfD7EdvEGWXlZj4yc2sE_itd7tAhkPb6aM3puPBfeaOWslw68dkgjxFZcy1IcRGJ6nUIpz5nqkXVMsW6PVkhhq_Cp0kn4FAdxGgTgrujdc90_583hs6MpNxrdHNXXlEwiHJdA9NS_Yt96Z2-snuAsEYQH_7w96vsgFyYAnFmdPxlwviowujU_axgFdGvAESc8RrVtu1
```
![image](https://github.com/user-attachments/assets/5eb9b596-c5ff-4fb1-a488-d58b304a8800)

## Activity diagram

Purpose: Describes the flow of activities (actions) in the system.

Use Case: Useful for explaining dynamic behaviors in the system like how queries are processed, feedback is received, etc.

Example: Activity starting with user input, moving through retrieval and response generation, and ending with feedback collection.

```
https://www.plantuml.com/plantuml/uml/LL51JWCn3Bpd5JvkJzox1ofHYGi7QE41xcRQHkmcY-qM-WYGU05Vv0baqwWLKHJPdiaudYpKMEmmzAu4pirV54A81b5YUZj0JgsRt-tHlPAmWVem16kT2rjgLfS2uQC3FFpjZ6oFICq9EdEKrtmPTEpvH119GWDKUOUsO6ffTEWLrCHKwMj4VsvCbkYf18-IEgWcQS-Sca-jpjHQNy4au0WIz3XoD1fvd4RPIXeAUyd66rRK2_U8A6Dnp5lV8JIXdb8agMA-YhJ_nwbqIpHvLi5YtoZf63noLy1lE3lN_FvyVzxausjMYGzfTuMpnjhOWbheb9ubrwwAev_UfnSyUu_emzQvujuY9zC7_W40
```
![image](https://github.com/user-attachments/assets/2ce0cda2-5d8a-44a1-9b5b-f7a1e76ccb69)

