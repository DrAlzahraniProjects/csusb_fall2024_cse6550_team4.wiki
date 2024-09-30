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