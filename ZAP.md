1. [Installation](Installation)
2. [Configuration](Configuration)
3. [Implementation](Implementation)
4. [Usage](Usage)
5. [Troubleshooting](troubleshooting)


# Introducing ZAP
Zed Attack Proxy (ZAP), a security tool for finding web vulnerabilities


# Installation
This guide aims to facilitate the installation of OWASP Zed Attack Proxy (ZAP), a tool for testing the security of your web applications during development and before deployment.

**Prerequisites:**

Ensure your system has Java Runtime Environment (JRE) installed, as ZAP requires Java to operate. Download JRE from Oracle’s official [Java download page](https://www.oracle.com/java/technologies/javase-downloads.html).
![image](https://github.com/user-attachments/assets/81ed77b3-e82e-4083-99eb-9c33303c4879)

Supported Platforms: Windows, MacOS, Linux.
Note that ZAP requires Java 11+ in order to run. The macOS installer includes an appropriate version of Java but you must install Java 11+ separately for Windows, Linux, and Cross-Platform versions. The Docker versions do not require you to install Java.
## 1. Windows Installation
**Steps:**

**1. Download ZAP:**

* Visit the official ZAP download page: https://www.zaproxy.org/download/
![Screenshot (5)](https://github.com/user-attachments/assets/69fc9565-b507-4dd7-a25c-2f6dc34b9058)

* Download the installer for Windows (.exe file).
![Screenshot (6)](https://github.com/user-attachments/assets/c4c47c73-7842-4ff3-aedc-31433a038244)



**2. Run the Installer:**

* Double-click the downloaded .exe file.
* Follow the prompts of the setup wizard:
* Select the installation location.
* Optionally, choose to create a desktop shortcut.

**3. Launch ZAP:**

* Once the installation is complete, launch ZAP either from the desktop shortcut or from the Start menu.
## 2. Linux Installation:
ZAP can be installed on Linux either via a package manager (for certain distributions) or manually.

**A. Installing via the Package Manager (for Debian-based distributions):**

**1. Add ZAP’s repository:**

```
sudo add-apt-repository ppa:owasp/zap
```
**2. Update Package Lists:**
```
sudo apt update
```
**3. Install ZAP:**
```
sudo apt install zaproxy
```
**B. Manual Installation:**

****1. Download the Package:****
* Go to the official ZAP website: https://www.zaproxy.org/download/
* Download the Linux package.

****2. Extract and Run:****

* Navigate to the downloaded package and extract it
```
tar -xvf ZAP_<version>_Linux.tar.gz
```
* Move into the ZAP directory:
```
cd ZAP_<version>
```
* Run ZAP using:
```
./zap.sh
```
**Optional Step:**


You may need to install Java if it’s not already installed on your Linux machine. ZAP requires JRE 8 or higher.

## 3. macOS Installation:
There are multiple ways to install ZAP on macOS, either via Homebrew or manually.
****A. Homebrew Installation:****
**1. Install Homebrew (if not installed):**
* If you don’t have Homebrew installed, run this command:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
**2. Install ZAP using Homebrew:**
```
brew install owasp-zap
```
**3. Run ZAP:**
* Once installed, you can launch ZAP from the terminal:
```
zaproxy
```
**B. Manual Installation:**

**1. Download ZAP:**
* Go to https://www.zaproxy.org/download/
* Download the macOS package.

**2. Install ZAP:**
* Open the .dmg file and drag the ZAP application into your Applications folder

****3. Launch ZAP:****
* Open the Applications folder and double-click the ZAP application to run it.

**Optional Step for macOS:**



* Java Requirement: Ensure you have the latest version of Java installed by downloading it from https://www.java.com/download/.





# Configuration

**1. Download and Install ZAP**
* Visit the official OWASP ZAP website: https://www.zaproxy.org/download/.
* Download the appropriate version for your operating system (Windows, macOS, or Linux).
* Install the software by following the installation instructions.

**2. Launching ZAP**
* Start ZAP from your system menu or command line.
* When ZAP starts for the first time, it will ask whether you want to persist the session. You can either select a database file or continue without persistence.
![image](https://github.com/user-attachments/assets/2818be01-266d-4431-b4ab-84211c8b6a93)
* ZAP will also ask if you want to start in **Safe Mode,** ****Protected Mode,**** or **Standard Mode**. For beginners, it's recommended to use **Standard Mode**.

**3. Set Up ZAP as a Proxy**

ZAP works as a "man-in-the-middle" proxy. You'll need to configure your browser to route traffic through ZAP.

* Open ZAP.
* Navigate to _Tools > Options > Local Proxy_.

![image](https://github.com/user-attachments/assets/595aaf7c-3663-4198-b99b-fa60dc064ad0)

* Take note of the proxy address (**usually 127.0.0.1**) and port (**default is 8080**).

![image](https://github.com/user-attachments/assets/84fe50f4-512f-40c6-9e43-8fb87b64c2cb)

* Open your web browser settings, and configure the proxy settings:
   * Set HTTP proxy to **127.0.0.1** and the port to **8080**.
   * Make sure to apply the settings.

![image](https://github.com/user-attachments/assets/16e64b40-fe95-4ec3-9cfc-9443391edb9e)

****4. Install ZAP Root CA Certificate in Your Browser****

Since ZAP intercepts HTTPS traffic, it acts as a certificate authority (CA). You need to install ZAP's root certificate in your browser to avoid HTTPS warnings.

* In ZAP, navigate to _Tools > Options > Dynamic SSL Certificates_.
* Click **Save **to download the certificate.

![image](https://github.com/user-attachments/assets/c7479676-e3ea-4ad5-80d8-b8ec100de8b0)

* Open your browser, and import the downloaded certificate as a trusted root certificate.

**5. Spider the Application**

ZAP's Spider tool is used to discover all available resources on a website.

* In ZAP, type the target URL into the _URL to Attack_ box.
![image](https://github.com/user-attachments/assets/1f002f5f-7ef4-432a-ab25-5c6b697c4325)

* Click on the **Spider** tab, and start the scan to crawl the website and map out its structure.
* ZAP will automatically find and list all the links and resources it can access.

![image](https://github.com/user-attachments/assets/bbd36a61-d559-4431-9477-28b286cadda8)

**6. Active Scanning**

Once the Spider has mapped out the application, you can run an **Active Scan **to find vulnerabilities.

* Right-click on the site tree (the list of all pages/resources that were discovered).

* Choose _Attack > Active Scan_.

![image](https://github.com/user-attachments/assets/b4fb7624-7d60-4687-9785-a27b17be6b0d)
* ZAP will now actively probe the site for vulnerabilities like SQL injection, XSS, and more.

**7. Intercepting and Modifying Requests**

You can manually intercept and modify HTTP requests using ZAP’s **Breakpoints** feature.

* Go to _Break_ on the ZAP toolbar.

* Set the breakpoint by right-clicking on the request.

![image](https://github.com/user-attachments/assets/3b253a2f-395c-49b7-a27b-999193e9b8d9)

* When the browser sends a request, ZAP will intercept it, allowing you to inspect and modify the request before forwarding it.

****8. Reviewing Alerts and Vulnerabilities****

ZAP lists the vulnerabilities and security alerts it finds in the Alerts tab.

* Each alert will have a description, risk level (e.g., low, medium, high), and potential impact.

* Review these findings and take steps to address the issues in your application.

![image](https://github.com/user-attachments/assets/b7d42294-2f7b-4472-aab5-46acbfc664db)

**9. Session Management**

ZAP can be used to handle authentication and session management testing:

* You can configure the application’s authentication mechanisms in_ Session Properties > Authentication_.

![image](https://github.com/user-attachments/assets/7d1f5ba1-6020-4444-83e6-8b6c4ce94cc5)
* Define login/logout URLs and the session token name, which helps ZAP maintain session state during scans.

**10. Generate Reports**

Once the scan is complete, you can export the results:

* Navigate to _Reports > Generate Report_.

* Choose the desired format (HTML, XML, etc.) and save the report.

![image](https://github.com/user-attachments/assets/264a8455-c0ad-4751-b4f1-b3d8aa9bf182)

**Optional Configuration Steps**:

**11. Automate Scans with Scripts**

ZAP allows scripting for more complex scenarios:

* Go to _Scripts_ tab.
 
* You can write custom scripts for authentication, scan logic, or any specific scenario testing using languages like Python or JavaScript.

**12. Install Add-ons**

ZAP has a wide range of add-ons that enhance functionality:

* Go to _Manage Add-ons_ under _Tools_.

* Browse and install additional scanning rules or utilities from the marketplace.

**13. API Integration**

ZAP can be controlled using its REST API, allowing you to integrate it into automated pipelines (CI/CD):

* Go to _Tools > Options > API _to configure the API.

* Enable the API and generate API keys for authentication.





# Implementation

The Zed Attack Proxy (ZAP) is an open-source tool for finding security vulnerabilities in web applications. Implementing ZAP involves several key steps, from installation to testing. Here's a guide on how to implement ZAP in a typical penetration testing or security assessment workflow:

**1. Install ZAP**

* **Option 1: GUI Version**

    * Download ZAP from the official OWASP website: OWASP ZAP.

    * Choose the appropriate version for your operating system (Windows, macOS, Linux).

    * Install the application and launch the graphical user interface (GUI).

* **Option 2: Docker Installation (Headless)**

    * Run the following command to pull the ZAP Docker image:

     ```
      docker pull owasp/zap2docker-stable
     ```
    * You can use this for automation, scripting, or integrating ZAP into CI/CD pipelines.

**2. Configure ZAP**

* Proxy Setup:

  * Set ZAP as a proxy for your browser. ZAP intercepts and analyzes traffic.
  
  * Change your browser's proxy settings to point to ZAP, usually at localhost:8080 (this may vary depending on your configuration).

  * You may also use browser add-ons like ZAP HUD for better integration.

* **SSL/TLS Setup:**

   * Import ZAP’s SSL certificate into your browser to handle HTTPS traffic inspection.
   
   * In ZAP, go to _Tools -> Options -> Dynamic SSL Certificates_ to export the certificate.

   * Import the certificate into your browser’s trusted authorities list.

**3. Explore the Web Application**

* **Manual Exploration:**

   * Use the application manually in the browser while ZAP is running as a proxy. ZAP will record all the requests and responses.

* **Spidering (Automated Exploration):**

   * Use ZAP's spider to automatically crawl the web application and discover all the URLs and forms.

   * Go to Quick Start -> Automated Scan, select a target, and start the spider.

**4. Active Scanning**

* Once you’ve explored the application (manually or with the spider), you can run an active scan to identify vulnerabilities like SQL injection, cross-site scripting (XSS), and others.

* Select the URLs or areas to test, then right-click and select _Attack -> Active Scan_.

* ZAP will send malicious payloads to test the site’s defenses.

**5. Analyze the Results**

* Review the list of vulnerabilities discovered in the Alerts tab.

* Each vulnerability will include details, including severity levels (high, medium, low), and remediation suggestions.

**6. Perform Additional Tests (Optional)**

* **Forced Browsing:** ZAP can attempt to discover hidden or unlinked resources by brute-forcing URLs.

* **Fuzzer:** Use the built-in fuzzer to test specific parameters by sending multiple variations of input to identify edge cases and unexpected behavior.

* **Scripting:** Write custom scripts for more advanced scenarios using ZAP's scripting interface.

**7. Generate Reports**

* Once the scan is complete, generate reports in various formats (HTML, XML, JSON, etc.).

* Go to _Reports -> Generate Report_ and choose the format and information you'd like to include.

**8. Integration into CI/CD**

* ZAP can be integrated into CI/CD pipelines for continuous security testing.

* Using the **ZAP Docker container**, ZAP can be run in headless mode and scripted for automated scans during build processes.

* Example command to start a Docker scan:
     
   ```
     docker run -t owasp/zap2docker-stable zap-baseline.py -t https://example.com
   ```

**9. Automated Scanning with ZAP API**

* ZAP offers a REST API for interacting programmatically.

* Enable the API from ZAP’s interface and use Python or another language to control ZAP for automated scans and testing.

**10. Monitor & Update ZAP**

* Periodically update ZAP to get the latest security rules, plugins, and fixes.

* To update, go to _Help -> Check for Updates_.





# Usage

Below are the usage steps to effectively use ZAP for web application security testing:

**1. Install ZAP**

* **Download:** Visit the OWASP ZAP official website and download the version compatible with your operating system (Windows, macOS, or Linux).

* **Install:** Follow the installation instructions for your specific OS.

* **Launch ZAP:** Open the ZAP application after installation.

**2. Set Up ZAP for Proxy**

* **Configure Browser:** ZAP works as a proxy between your browser and the web application. Set your browser to use ZAP as a proxy:

  * Open your browser’s proxy settings.

  * Set the proxy to **localhost** and port **8080** (ZAP’s default port).

  * Alternatively, use ZAP’s browser plugin if available.

* **SSL Certificates:** If testing HTTPS, download and install ZAP's root certificate in your browser to avoid SSL certificate warnings.

**3. Explore Your Target Application**

* **Manual Exploration:** Use ZAP's integrated browser (or your configured browser) to manually navigate the target web application. ZAP will record the traffic as you interact with the application.

* Automated Spidering: Use ZAP’s "Spider" tool to automatically crawl the website and discover its pages and forms.

  * **Start Spidering:** Right-click on the target domain in the "Sites" tree in ZAP and select "_Attack" -> "Spider_."

**4. Active Scanning**

* Active Scan: After exploring the web application, ZAP can actively scan for vulnerabilities. This process will send additional requests to the server to test for common vulnerabilities like SQL Injection, XSS, and more.

  * Select the target domain in the "Sites" tree, right-click, and choose "Attack" -> "Active Scan."

  * Configure scan settings as needed and begin the scan.

  * **Important:** Active scanning may be intrusive, so ensure you have permission to test the application.

**5. Review Scan Results**

* **Alerts Tab:** Once the scan completes, check the "Alerts" tab for identified vulnerabilities.

   * Each alert will have a severity level (Low, Medium, High) and a description of the issue.

   * ZAP will also provide remediation advice for each vulnerability.

**6. Perform Passive Scanning**

* **Passive Scan:** ZAP also passively scans traffic passing through it for vulnerabilities without sending extra requests to the server.

   * Passive scan results are automatically updated in the "Alerts" tab as you browse the application.

**7. **Use Additional Tools****

* **Forced Browsing:** ZAP can try to access hidden or non-linked resources using a wordlist. Right-click the target site and select "Attack" -> "Forced Browse" to run this.
![Screenshot (10)](https://github.com/user-attachments/assets/07b4fc9a-b1b1-4792-89b0-09ccce05c1ec)
![image](https://github.com/user-attachments/assets/f1206813-eac7-4660-9a40-91c77e0ec7ab)

* **Fuzzer:** Use the "Fuzzer" tool to perform parameter fuzzing on GET/POST parameters or headers. This is helpful in finding input validation vulnerabilities.

* **Break Points:** Set breakpoints to intercept and modify requests before they are sent to the server, allowing deeper analysis or manipulation.

**8. Generate Reports**

* Export Report: After testing, ZAP allows you to generate and export reports in HTML, XML, or JSON formats.

  * Go to "_Report" -> "Generate Report_" and choose the format.
![image](https://github.com/user-attachments/assets/f273d500-a2f2-4a75-b63f-3e583d4539e5)
![image](https://github.com/user-attachments/assets/1c7f2bc6-8b29-4a5a-a4d7-4078ebcae472)
  * Review the detailed findings and use them for further remediation efforts.

**9. Continuous Integration (Optional)**

* Automate with Scripts: ZAP can be integrated into CI/CD pipelines. Use the ZAP Docker container or ZAP API to automate security testing during the build process.

* Automation Framework: Leverage ZAP's Automation Framework to run predefined sets of tasks, including scans, using YAML configuration files.

**10. Review & Remediate Vulnerabilities**

* After the testing, analyze the vulnerabilities detected and take steps to fix them based on the remediation advice provided by ZAP or security best practices.






# Troubleshooting

Troubleshooting issues with Zed Attack Proxy (ZAP) involves understanding common problems related to the tool's functionality, configuration, and environment. Here are some steps to troubleshoot ZAP:

**1. Verify ZAP Installation**

* Ensure that ZAP is installed correctly and that you're using the latest version. You can download it from the official OWASP ZAP site.

* Run ZAP with administrator privileges if necessary to ensure full access to network configurations.

**2. verify java version**

* [Java Runtime Environment](https://support.bluelab.com/hc/en-us/articles/360000820255-the-install4j-wizard-could-not-find-a-java-tm-runtime-environment-on-your-system-)

* Note: We use the 32-bit Java Runtime for Windows, since it allows one installer for both 32-bit and 64-bit Windows installations

* check your browser version and install java accordingly

**2. Check Proxy Settings**

* **Proxy not working:** Make sure that ZAP is configured to intercept web traffic properly.

   * _Go to Tools > Options > Local Proxy_ and check if the proxy is set to a port (e.g., 8080 or 8081).

   * Ensure that the browser is configured to use ZAP's proxy (IP: 127.0.0.1 or localhost and the port ZAP is using).

**3. Check SSL/TLS Settings**

* **SSL certificate not trusted:** ZAP acts as a man-in-the-middle, and it needs its SSL certificate installed in the browser for HTTPS traffic.

   * Install ZAP’s certificate in your browser (usually located in Tools > Options > Dynamic SSL Certificates).

   * Ensure that the SSL certificate is configured correctly in your browser’s settings.

**4. Ensure Java is Installed**

* **ZAP does not start or crashes:** ZAP is built on Java, so ensure that you have a compatible Java version installed.

  * Run java -version to check if Java is installed and its version. ZAP typically requires Java 8 or higher.

  * Reinstall or update Java if it's outdated or missing.

**5. Performance Issues**

* **Slow performance:** ZAP may consume a significant amount of system resources when scanning large applications.

   * Increase memory allocation by editing the ZAP.sh (Linux) or ZAP.bat (Windows) file and adjusting the -Xmx option (for example, -Xmx2G to allocate 2 GB of RAM).

   * Disable unnecessary plugins that may slow down ZAP.

**6. Check the Logs**

* **Error logs:** If ZAP is not working as expected, check the logs for more information.

   * Go to Help > View > Show Debugging Output to see the logs.

   * Look for any errors or warnings related to your issue.

**7. Update Add-ons and Plugins**

* **Issues with specific features:** ZAP supports many add-ons, and issues may arise due to outdated or incompatible plugins.

  * Go to Manage Add-ons and update any available extensions.

  * Disable any suspicious or unused add-ons and test ZAP functionality.

**8. Inspect Scan Policies**

* **Scan not detecting vulnerabilities:** Ensure that the correct scan policies are in place.

  * Under Scan Policy, verify that you have enabled the appropriate rules and tests for your scan.

  * Customize the scan to target specific vulnerabilities (e.g., XSS, SQL Injection).

**9. Firewall or Network Issues**

* Cannot capture traffic: Ensure no firewall or network security policy is blocking ZAP from intercepting traffic.

   * Temporarily disable firewalls or configure exceptions to allow ZAP to function.

   * Verify that you’re using the right network interface in ZAP (under Options > Network Settings).

**10. Check for Conflicting Tools**

* **Other tools conflict:** If you are running other proxy tools (e.g., Burp Suite) or VPNs, they might conflict with ZAP.

  * Ensure only ZAP is using the designated proxy port.

  * Check for conflicts with other tools that might capture or interfere with network traffic.

**11. Reinstall ZAP**

* **Corrupted installation:** If ZAP behaves abnormally, try reinstalling the tool.

  * Uninstall the current version, clear configuration files, and reinstall the latest version of ZAP.

**12. Ask for Help in the Community**

* If you're still experiencing issues, refer to ZAP's official documentation or ask questions in the OWASP ZAP User Group.












