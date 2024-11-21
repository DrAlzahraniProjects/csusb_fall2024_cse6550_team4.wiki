Here’s the updated **Denial of Service (DoS) Documentation** without NGINX, tailored to your project setup:

---

# Denial of Service (DoS) Documentation

## **Folder Organization**
The documentation is organized into the following folders:
1. Installation
2. Configuration
3. Implementation
4. Usage
5. Troubleshooting

Each folder provides project-specific details on DoS protection.

---

## **Installation**

### **Setting Up Tools for DoS Protection**
1. **Install Flask-Limiter for Python Rate Limiting**:
   ```bash
   pip install flask-limiter
   ```
2. **Install iptables** (if not already installed for traffic filtering):
   ```bash
   sudo apt-get install iptables
   ```
3. **Install Prometheus and Grafana for Traffic Monitoring**:
   - Prometheus:
     ```bash
     sudo apt update
     sudo apt install prometheus
     ```
   - Grafana:
     ```bash
     sudo apt install grafana
     sudo systemctl start grafana-server
     ```
4. **Install Kubernetes CLI for Scalability**:
   ```bash
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x kubectl
   sudo mv kubectl /usr/local/bin/
   ```

![image](https://github.com/user-attachments/assets/67216a2a-bdb6-4f2f-bbf0-942f1a5f349c)


---

## **Configuration**

### **Configuring Tools**
1. **Flask-Limiter**:
   - Add the following configuration to your Flask app:
     ```python
     from flask_limiter import Limiter
     from flask_limiter.util import get_remote_address

     limiter = Limiter(app, key_func=get_remote_address, default_limits=["100 per hour"])
     ```
2. **iptables Rules for Traffic Filtering**:
   - Limit ICMP echo requests to prevent ping floods:
     ```bash
     sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s -j ACCEPT
     sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
     ```
   - Block specific malicious IPs:
     ```bash
     sudo iptables -A INPUT -s 192.168.1.100 -j DROP
     ```
3. **Prometheus and Grafana**:
   - Configure Prometheus to scrape traffic data:
     Update the `prometheus.yml` file:
     ```yaml
     scrape_configs:
       - job_name: 'chatbot'
         static_configs:
           - targets: ['localhost:5000']
     ```
   - Start Prometheus:
     ```bash
     prometheus --config.file=prometheus.yml
     ```
![image](https://github.com/user-attachments/assets/f4a77f79-99d9-45ee-b8b0-3c02a29fef41)
---

## **Implementation**

### **Implementing DoS Protection**
1. **Rate Limiting in Flask**:
   - Add rate-limiting to your Flask app:
     ```python
     from flask import Flask, jsonify, request
     from flask_limiter import Limiter

     app = Flask(__name__)
     limiter = Limiter(app, key_func=get_remote_address, default_limits=["50 per hour"])

     @app.route("/chat", methods=["POST"])
     @limiter.limit("30 per hour")
     def chat():
         user_input = request.json.get("message")
         response = generate_response(user_input)
         return jsonify({"response": response})

     def generate_response(message):
         return f"Echo: {message}"

     if __name__ == "__main__":
         app.run()
     ```

2. **Traffic Filtering with iptables**:
   - Block specific malicious traffic or allow traffic from safe IP ranges.

3. **Scaling with Kubernetes**:
   - Use the Horizontal Pod Autoscaler:
     Create `hpa.yaml`:
     ```yaml
     apiVersion: autoscaling/v1
     kind: HorizontalPodAutoscaler
     metadata:
       name: chatbot-hpa
     spec:
       scaleTargetRef:
         apiVersion: apps/v1
         kind: Deployment
         name: chatbot-deployment
       minReplicas: 2
       maxReplicas: 10
       targetCPUUtilizationPercentage: 70
     ```
   - Apply the configuration:
     ```bash
     kubectl apply -f hpa.yaml
     ```

![image](https://github.com/user-attachments/assets/95838911-adb8-4589-93f1-d76aa3060d6d)


---

## **Usage**

### **Using DoS Protection Tools**
1. **Flask Application**:
   - Run the Flask app:
     ```bash
     python app.py
     ```
   - Send POST requests to test rate limiting:
     ```bash
     curl -X POST -H "Content-Type: application/json" -d '{"message":"Hello"}' http://localhost:5000/chat
     ```

2. **iptables**:
   - Verify active rules:
     ```bash
     sudo iptables -L
     ```

3. **Prometheus and Grafana**:
   - Access Grafana via your browser: `http://<server-ip>:3000`.
   - Add Prometheus as a data source and create dashboards to monitor traffic.

4. **Kubernetes**:
   - Monitor scaling:
     ```bash
     kubectl get hpa
     ```

![image](https://github.com/user-attachments/assets/c1157061-cee1-4cd6-aa72-3c67922dcb2a)


---

## **Troubleshooting**

### **Common Issues and Solutions**
1. **Rate Limiting Not Working in Flask**:
   - Verify `Flask-Limiter` installation:
     ```bash
     pip show flask-limiter
     ```

2. **iptables Rules Not Applied**:
   - Check for conflicting rules:
     ```bash
     sudo iptables -L
     ```

3. **Prometheus Scraping Issues**:
   - Check Prometheus targets:
     ```bash
     curl http://localhost:9090/targets
     ```

4. **Kubernetes Scaling Issues**:
   - Ensure resource requests/limits are defined in the deployment spec:
     ```yaml
     resources:
       requests:
         cpu: "500m"
       limits:
         cpu: "1000m"
     ```

5. **Grafana Dashboard Errors**:
   - Verify Prometheus data source connection in Grafana.

![image](https://github.com/user-attachments/assets/e74c191d-bfc3-40f6-bb42-b5453925e343)


---
