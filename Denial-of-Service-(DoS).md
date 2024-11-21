# **Denial of Service (DoS) Documentation**

---

## **Folder Structure**
The documentation is organized into the following folders, each with at least 5 pages as required:
1. Installation
2. Configuration
3. Implementation
4. Usage
5. Troubleshooting

Each folder includes labeled and highlighted screenshots specific to the project.

---

## **1. Installation**

### **Setting Up Tools for DoS Protection**
1. **Install iptables for Traffic Filtering**:
   - Command:
     ```bash
     sudo apt-get install iptables
     ```
   - **[Screenshot 1]**: Terminal output confirming successful installation of `iptables`.
![image](https://github.com/user-attachments/assets/7f8b5942-49e8-4fbf-9a1f-aff21f20c4f4)


2. **Install Docker**:
   - Commands:
     ```bash
     sudo apt-get update
     sudo apt-get install docker
     docker --version
     ```
- **[Screenshot 2]**: Terminal output showing Docker version.

   ![image](https://github.com/user-attachments/assets/25ab153f-f016-4add-a7ed-7e81e46559b3)

3. **Set Up Mamba Environment**:
   - Install Mamba:
     ```bash
     curl -L https://micro.mamba.pm/install.sh | bash
     ```
   - Create and activate the environment:
     ```bash
     mamba create -n dos-protection python=3.9
     mamba activate dos-protection
     ```
   - **[Screenshot 3]**: Terminal output confirming Mamba environment creation and activation.
   ![image](https://github.com/user-attachments/assets/03c4aa44-91f7-43b5-85f7-3725296f7e15)
4. **Install Required Python Libraries**:
   - Command:
     ```bash
     pip install requests flask
     ```
   
5. **Clone Project Repository from GitHub**:
   - Command:
     ```bash
     git clone https://github.com/example/dos-protection.git
     cd dos-protection
     ```
   - **[Screenshot 4]**: Terminal showing the cloned repository structure.

![image](https://github.com/user-attachments/assets/6e62625d-6dfb-47cf-b710-888b1889fc4e)

---

## **2. Configuration**

### **Configuring DoS Protection**

1. **Set Up iptables Rules for Traffic Filtering**:
   - Commands:
     ```bash
     sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s -j ACCEPT
     sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
     sudo iptables -A INPUT -s 192.168.1.100 -j DROP
     ```

2. **Create a Dockerfile for Deployment**:
   - Dockerfile content:
     ```dockerfile
     FROM python:3.9
     WORKDIR /app
     COPY . .
     RUN pip install -r requirements.txt
     CMD ["python", "app.py"]
     ```
   - **[Screenshot 5]**: Dockerfile content in a text editor.
![WhatsApp Image 2024-11-21 at 2 57 41 PM](https://github.com/user-attachments/assets/9d202ddb-c173-4ac8-ad19-8f972a341599)


3. **Update Environment Variables**:
   - Add the following variables in `.env`:
     ```env
     APP_PORT=5000
     RATE_LIMIT=10  # Requests per minute
     ```
 

4. **Run Docker Compose**:
   - Command:
     ```bash
     docker-compose up --build
     ```
- **[Screenshot 6]**: Terminal output confirming successful build and run.
   ![image](https://github.com/user-attachments/assets/2683bfbb-f160-4af3-b64b-43624c84596c)

---

## **3. Implementation**

### **Implementing DoS Protection**

1. **Develop `app.py`**:
   - Code for simulating requests:
     ```python
     from flask import Flask, request
     import time

     app = Flask(__name__)

     request_count = {}

     @app.route("/")
     def handle_request():
         client_ip = request.remote_addr
         current_time = time.time()

         if client_ip not in request_count:
             request_count[client_ip] = [current_time]
         else:
             request_count[client_ip].append(current_time)

         recent_requests = [
             req_time for req_time in request_count[client_ip] if current_time - req_time < 60
         ]
         request_count[client_ip] = recent_requests

         if len(recent_requests) > 10:  # Limit to 10 requests per minute
             return "Too Many Requests", 429

         return "Request Processed", 200

     if __name__ == "__main__":
         app.run(host="0.0.0.0", port=5000)
     ```

   - **[Screenshot 6]**: `app.py` code displayed in a text editor.
![image](https://github.com/user-attachments/assets/6282e045-2aa5-413c-8749-9f9608c49c50)


2. **Test Application Locally**:
   - Run the Flask application:
     ```bash
     python app.py
     ```
   - Simulate requests:
     ```bash
     for i in {1..20}; do curl http://localhost:5000; done
     ```
   

3. **Dockerize and Deploy**:
   - Build and run the Docker container:
     ```bash
     docker build -t team4-app .
     ```
```bash
docker run -p 5004:5004 -p 6004:6004 team4-app
```
- **[Screenshot 7]**: Docker build and run logs.

![image](https://github.com/user-attachments/assets/1e1d0500-3897-42df-bb39-49a20826d9ca)

---

## **4. Usage**

### **Using the DoS Protection System**

1. **Simulate Traffic**:
   - Run the `app.py` script or Docker container:
     ```bash
     python app.py
     ```
     or
     ```bash
     docker run -p 5000:5000 dos-protection
     ```

2. **Monitor Logs**:
   - Command:
     ```bash
     docker logs <container-id>
     ```
   - **[Screenshot 8]**: Terminal showing logs for rate-limited requests.
![image](https://github.com/user-attachments/assets/0aa5682c-1c58-469f-a93d-a2729b15fc66)


3. **Verify iptables Rules**:
   - Command:
     ```bash
     sudo iptables -L
     ```
  

---

## **5. Troubleshooting**

### **Common Issues and Solutions**

1. **iptables Rules Not Applied**:
   - **Error**: Traffic is not blocked.
   - **Solution**: Ensure `iptables` rules are active:
     ```bash
     sudo iptables -L
  - **[Screenshot 9]**: Output confirming active rules.    ```
![image](https://github.com/user-attachments/assets/8e7bcd63-bf6e-47e7-8b8f-8b28c4820aab)
  

2. **Docker Container Does Not Start**:
   - **Error**: Flask app fails to start.
   - **Solution**: Check Docker logs for errors:
     ```bash
     docker logs <container-id>
     ```
   - **[Screenshot 10]**: Docker logs displaying errors.
![image](https://github.com/user-attachments/assets/6f12d432-2e5f-4f02-927f-078164eaea5a)


---

**Additional Requirements**

### **SRS (Software Requirements Specification)**
- Description of the system requirements for DoS protection.


### **System Design (Low-Fidelity)**
- Includes architecture diagrams for DoS protection.


### **GitHub Features**
- List and explanation of 10 GitHub features used in the project (e.g., branching, pull requests).


### **ZAP Usage**
- Instructions for using ZAP for security testing.


---

