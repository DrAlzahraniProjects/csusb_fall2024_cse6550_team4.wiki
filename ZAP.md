1. [Installation](Installation)
2. [Configuration](Configuration)
3. [Implementation](Implementation)
4. [Usage](Usage)
5. [Troubleshooting](troubleshooting)

# Security Testing Basics
Software security testing is the process of assessing and testing a system to discover security risks and vulnerabilities of the system and its data.
Security testing is often broken out, somewhat arbitrarily, according to either the type of vulnerability being tested or the type of testing being done. A common breakout is:

* **Vulnerability Assessment** – The system is scanned and analyzed for security issues.
* **Penetration Testing** – The system undergoes analysis and attack from simulated malicious attackers.
* **Runtime Testing** – The system undergoes analysis and security testing from an end-user.
* **Code Review**– The system code undergoes a detailed review and analysis looking specifically for security vulnerabilities.

# The Pentesting Process
Both manual and automated pentesting are used, often in conjunction, to test everything from servers, to networks, to devices, to endpoints. This document focuses on web application or web site pentesting.
Pentesting usually follows these stages:

* **Explore** – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
* **Attack** – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
* **Report** – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

## Pentesting Goals
The ultimate goal of pentesting is to search for vulnerabilities so that these vulnerabilities can be addressed. It can also verify that a system is not vulnerable to a known class or specific defect; or, in the case of vulnerabilities that have been reported as fixed, verify that the system is no longer vulnerable to that defect.

# Introducing ZAP
Zed Attack Proxy (ZAP) by Checkmarx is a free, open-source penetration testing tool. ZAP is designed specifically for testing web applications and is both flexible and extensible.
At its core, ZAP is what is known as a “manipulator-in-the-middle proxy.” It stands between the tester’s browser and the web application so that it can intercept and inspect messages sent between browser and web application, modify the contents if needed, and then forward those packets on to the destination. It can be used as a stand-alone application, and as a daemon process.

![](https://www.zaproxy.org/getting-started/images/browser-no-proxy.png)

If there is another network proxy already in use, as in many corporate environments, ZAP can be configured to connect to that proxy.

![](https://www.zaproxy.org/getting-started/images/browser-network-proxy.png)

ZAP provides functionality for a range of skill levels – from developers, to testers new to security testing, to security testing specialists. ZAP has versions for each major OS and Docker, so you are not tied to a single OS. Additional functionality is freely available from a variety of add-ons in the ZAP Marketplace, accessible from within the ZAP client.

Because ZAP is open-source, the source code can be examined to see exactly how the functionality is implemented. Anyone can volunteer to work on ZAP, fix bugs, add features, create pull requests to pull fixes into the project, and author add-ons to support specialized situations.






# Installation
Download the appropriate installer from the [Download](https://www.zaproxy.org/download/) page. Note that ZAP requires Java 11+ in order to run. The macOS installer includes an appropriate version of Java but you must install Java 11+ separately for Windows, Linux, and Cross-Platform versions. The Docker versions do not require you to install Java.
## 1. Windows Installation
**Steps:**

**1. Download ZAP:**

* Visit the official ZAP download page: https://www.zaproxy.org/download/
* Download the installer for Windows (.exe file).

**2. Run the Installer:**

* Double-click the downloaded .exe file.
* Follow the prompts of the setup wizard:
* Select the installation location.
* Optionally, choose to create a desktop shortcut.

**3. Launch ZAP:**

* Once the installation is complete, launch ZAP either from the desktop shortcut or from the Start menu.

**Optional Steps:**
* You may need to install Java if it is not already installed on your machine, as ZAP requires a Java Runtime Environment (JRE). You can download Java from https://www.java.com/download/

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
* ZAP will also ask if you want to start in **Safe Mode,** ****Protected Mode,**** or **Standard Mode**. For beginners, it's recommended to use **Standard Mode**.

**3. Set Up ZAP as a Proxy**

ZAP works as a "man-in-the-middle" proxy. You'll need to configure your browser to route traffic through ZAP.

* Open ZAP.
* Navigate to _Tools > Options > Local Proxy_.

* Take note of the proxy address (**usually 127.0.0.1**) and port (**default is 8080**).
* Open your web browser settings, and configure the proxy settings:
   * Set HTTP proxy to **127.0.0.1** and the port to **8080**.
   * Make sure to apply the settings.

****4. Install ZAP Root CA Certificate in Your Browser****

Since ZAP intercepts HTTPS traffic, it acts as a certificate authority (CA). You need to install ZAP's root certificate in your browser to avoid HTTPS warnings.

* In ZAP, navigate to _Tools > Options > Dynamic SSL Certificates_.
* Click **Save **to download the certificate.
* Open your browser, and import the downloaded certificate as a trusted root certificate.

**5. Spider the Application**

ZAP's Spider tool is used to discover all available resources on a website.

* In ZAP, type the target URL into the _URL to Attack_ box.
* Click on the **Spider** tab, and start the scan to crawl the website and map out its structure.
* ZAP will automatically find and list all the links and resources it can access.

**6. Active Scanning**

Once the Spider has mapped out the application, you can run an **Active Scan **to find vulnerabilities.

* Right-click on the site tree (the list of all pages/resources that were discovered).

* Choose _Attack > Active Scan_.

* ZAP will now actively probe the site for vulnerabilities like SQL injection, XSS, and more.

**7. Intercepting and Modifying Requests**

You can manually intercept and modify HTTP requests using ZAP’s **Breakpoints** feature.

* Go to _Break_ on the ZAP toolbar.

* Set the breakpoint by right-clicking on the request.

* When the browser sends a request, ZAP will intercept it, allowing you to inspect and modify the request before forwarding it.

****8. Reviewing Alerts and Vulnerabilities****

ZAP lists the vulnerabilities and security alerts it finds in the Alerts tab.

* Each alert will have a description, risk level (e.g., low, medium, high), and potential impact.

* Review these findings and take steps to address the issues in your application.

**9. Session Management**

ZAP can be used to handle authentication and session management testing:

* You can configure the application’s authentication mechanisms in_ Session Properties > Authentication_.

* Define login/logout URLs and the session token name, which helps ZAP maintain session state during scans.

**10. Generate Reports**

Once the scan is complete, you can export the results:

* Navigate to _Reports > Generate Report_.

* Choose the desired format (HTML, XML, etc.) and save the report.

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

* **Fuzzer:** Use the "Fuzzer" tool to perform parameter fuzzing on GET/POST parameters or headers. This is helpful in finding input validation vulnerabilities.

* **Break Points:** Set breakpoints to intercept and modify requests before they are sent to the server, allowing deeper analysis or manipulation.

**8. Generate Reports**

* Export Report: After testing, ZAP allows you to generate and export reports in HTML, XML, or JSON formats.

  * Go to "_Report" -> "Generate Report_" and choose the format.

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












