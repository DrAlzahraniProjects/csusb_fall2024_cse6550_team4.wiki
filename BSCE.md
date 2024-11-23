

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)


## Installation

Follow these steps to install Burp Suite Community Edition for web security testing:

### Download burp suite:

1. Visit the [Burp Suite Downloads page](https://portswigger.net/burp/communitydownload) and select the appropriate version for your operating system (Windows, macOS, or Linux).

![image](https://github.com/user-attachments/assets/8304f82e-3763-4885-a8c9-e71e643c9ddc)

- For Windows: Download the .exe installer.

![image](https://github.com/user-attachments/assets/0da1da01-9011-410b-bde8-a92c11af0161)

![image](https://github.com/user-attachments/assets/a5297c49-0664-47d3-a4fe-346d89591085)


- For macOS: Download the .dmg file.
- For Linux: Download the appropriate .tar or .deb file.

2. Install burp suite:
- Follow the standard installation prompts based on your OS.

![image](https://github.com/user-attachments/assets/06b52352-10fe-43da-979d-5662d4326092)


![image](https://github.com/user-attachments/assets/aef5f4e2-7d0a-4542-9e99-f45aff2f3ffa)


- Windows: Double-click the .exe installer and follow the on-screen instructions.
- macOS: Open the .dmg file and drag the Burp Suite icon into your Applications folder.
- Linux: Extract the .tar file or use the package manager for .deb files
```bash
sudo dpkg -i burpsuite_community_version.deb
```



## Configuration

After installation, you need to configure Burp Suite to effectively use its features




1. Set up the Proxy: In order to intercept traffic, you need to configure the proxy settings in Burp Suite

Go to the “Proxy” tab, then click on the sub-tab “Options/Proxy Setting”

![image](https://github.com/user-attachments/assets/b9d1db10-56cf-43e5-93e6-84b4254fe351)


2. You should see an entry in the table with a ticked Checkbox in the Running column, and “127.0.0.1:8080” showing in the Interface column

![image](https://github.com/user-attachments/assets/f0452d7a-d519-4d20-b09e-f04e334ceb62)

`By default Burp Suite runs on port 8080`

3. You can modify this setting for it to listen to other ports by just clicking on the “Edit”, button and changing the port number of the listener to a different number

![image](https://github.com/user-attachments/assets/38d3d5e6-c29d-48a7-890c-17309b0cc7ba)

### Setting up Proxy Configuration
- Launch Burp Suite.
- Go to the Proxy tab and select Options.
- Ensure the proxy listener is enabled on the default port (usually 8080).
- Configure your browser to use Burp as a proxy:

   - In your browser's network settings, 

set the HTTP proxy to 127.0.0.1 and port 8080.
```bash
Interface: 127.0.0.1:8080 (Running)
```


4. Go to the Proxy > Intercept tab and Click the Intercept is off button, so it toggles to Intercept is on. This toggle allows you to intercept any request or response, and modify it before forwarding it.

![image](https://github.com/user-attachments/assets/01002ad8-974d-429f-86c7-85c1cd9271eb)


## Configuring browser

To use Burp Suite as a proxy, you need to configure your browser. The process varies depending on the browser you’re using; in this example, I’ll use Firefox. However, you can refer to the Burp Suite documentation [here](https://portswigger.net/burp/documentation/desktop/external-browser-config) on how to configure other browsers.

1. Open Firefox in the top right corner and go to Settings and then search for the word proxy. Click on the icon to open proxy settings
- Select Manual proxy configuration.
- Set the HTTP Proxy to 127.0.0.1 and the Port to 8080 (or the port you configured).
- Enable the option to Use this proxy server for all protocols.
- Other Browsers: Follow similar steps for Chrome, Edge, or Safari, referring to the Burp Suite documentation for specific configurations

![image](https://github.com/user-attachments/assets/428d7ba8-3f4e-4e53-9c50-8d47c982f7a3)

![image](https://github.com/user-attachments/assets/0a0dbd29-e7b8-42ff-9158-3eeb42a7cbb3)
`Setting up a proxy server for Firefox`

### SSL Certificate Installation

- To intercept HTTPS traffic, you need to install the Burp SSL certificate:

- Open your browser and navigate to http://burpsuite.

- Click on the CA Certificate link to download the Burp CA certificate.

- Install the certificate in your browser’s trusted root authorities.

- Firefox: Go to Settings → Privacy & Security → View Certificates → Authorities → Import.
Chrome: Go to Settings → Privacy and Security → Security → Manage Certificates → Import.

- Once installed, your browser will trust SSL connections made by Burp Suite without showing security warnings.


To configure your host computer, open the relevant configuration options and select ‘Manual proxy configuration.’ Enter the same HTTP Proxy and Port number as entered on Burp Suite, and then click ‘OK’ to save the settings.

Now the browser is already setup to use Burp Suite as a proxy which is listening at port 8080. Now you need to install Burp’s CA cert.

Go to [burp](http://burp/)/ or 127.0.0.1:8080 in Firefox.
Click on ‘CA Certificate’ in the top menu bar to download it.

![image](https://github.com/user-attachments/assets/d944007d-bc25-431e-bdf9-d3cb58d85d58)
`Download Burp’s CA cert`

![image](https://github.com/user-attachments/assets/c60533fa-2b1b-48a0-887f-311245b2d472)
`Downloaded Burp Certificate`

The CA cert must be installed in your browser as a trusted root so that the browser will trust the SSL connections made to Burp Suite.
Go to Firefox > Click on Options from the side menu > Write Certificates in the search field and then Click on “View Certificates” > Authorities > Import.

![image](https://github.com/user-attachments/assets/ea3b31a9-373b-4352-8443-91306c060255)

![image](https://github.com/user-attachments/assets/1fd7c37c-d40c-4262-9fb1-1835ae06196e)


Once the Burp’s CA cert is installed you should have no problem using Burp Suite as an interceptor. At Firefox, try to browse to https://google.com/ and you will not see any security warning.

At Burp Suite, when the interceptor is turned on, you will see all the requests made by the browser. You can analyze the requests and make any modifications. When you’re satisfied, click on the Forward button to send the message.

![image](https://github.com/user-attachments/assets/0000d70f-85db-4791-bf5f-1623cea2ec39)

You can also click on the HTTP History tab to view the list of request history.

![image](https://github.com/user-attachments/assets/c473bab1-f07a-443c-801a-13b582e79171)


## Implementation

- Burp Suite provides various features for web application testing. Here are some essential functionalities:

 #### Intercepting Requests:

![image](https://github.com/user-attachments/assets/bc161bc9-1762-4f65-ab7a-94f49d3e00cc)


1. Ensure the Proxy is active and your browser is configured.
2. Use the browser to navigate to a web application.

![image](https://github.com/user-attachments/assets/d0d25acd-d867-464e-854f-6a7c6dea18b9)


3. Burp will intercept the requests, allowing you to analyze and modify them before they reach the server.

 #### Spidering a Website:

![image](https://github.com/user-attachments/assets/f4ee0a79-4316-4052-84f7-d557b2122197)


1. Navigate to the Target tab.
2. Right-click on the target site and select Spider this host.
3. Burp will start crawling the website to discover additional endpoints.

#### Scanning for Vulnerabilities:

1. Go to the Scanner tab.

![image](https://github.com/user-attachments/assets/dadab83c-562f-441e-a8f0-d516b6c940b4)

2. Right-click on the target and select Scan.
3. Review the findings for potential vulnerabilities.


![image](https://github.com/user-attachments/assets/14a6025d-15e3-42d2-8538-1aef9ddcd22a)

## Usage

Once Burp Suite is configured, use the tools to generate useful reports and test your web application.

### Generating reports

- In Burp Suite, after scanning or intercepting traffic, navigate to the Target tab.
- Right-click the relevant scan results or intercepted requests.
- Select Save Item or Generate Report to export findings in various formats like HTML, XML, or CSV.

### Example project test case

![image](https://github.com/user-attachments/assets/9e7d596d-5c95-4a2a-ae15-ed1d3cdc33fa)

1.Test Objective: Test for SQL Injection vulnerabilities in the login form of a sample web application.

2.Steps
  - Open Burp Suite and configure the proxy as mentioned earlier.

![image](https://github.com/user-attachments/assets/8377f02c-e027-4484-a298-7fafac47b0e4)

  - Navigate to the login page of the target web application in the browser.

![image](https://github.com/user-attachments/assets/0f485f74-53ac-4365-8f00-cd9d28cb616d)

  - Intercept the login request and modify the input fields to test for SQL injection (e.g., entering ' OR '1'='1 in the username field).

![image](https://github.com/user-attachments/assets/6cbadeb5-7a7c-4a4c-a6de-b843e6d04885)

  - Forward the request.

![image](https://github.com/user-attachments/assets/8daa9b5b-1e10-4b58-a5ba-2dcc8bdf248b)


3.Expected Results: The web application should return an error message or log in without proper credentials if vulnerable to SQL injection.


## Troubleshooting

Here are solutions for common problems:

### Installation Issues
- Error: Missing dependencies on Linux.
    Solution: Run:
```bash
sudo apt --fix-broken install
```

1. Proxy Issues:
- Solution:
Ensure proxy settings in your browser match Burp Suite (127.0.0.1:8080).

![image](https://github.com/user-attachments/assets/70dd45d1-72c1-4687-92fa-6adc83a11530)

![image](https://github.com/user-attachments/assets/96e80370-01f6-46c3-9c20-82310f7decf6)

![image](https://github.com/user-attachments/assets/83fe9432-b0d2-41bb-ac07-ce6ce5a12ccc)

Verify Burp’s proxy listener is active in Proxy > Options.

Check if a firewall is blocking the connection

2. SSL Errors:
- Solution:
Confirm that the Burp CA certificate is installed in your browser.
Re-download and re-install the certificate if necessary.

![image](https://github.com/user-attachments/assets/daa4fb64-18e3-441f-8bbd-e6aca3cf7f3e)

3. Performance Issue:
- Solution:
    - Increase JVM heap size in the Burp startup configuration
```bash
-Xmx2G
```
    - Close unnecessary applications to free up resources.

4. Intercepting Issues:
- Ensure that Burp Suite’s Intercept is set to on.

![image](https://github.com/user-attachments/assets/76231ee8-66ab-4acb-a3f6-4f153815c0ac)

- Confirm your browser is configured to use Burp as the proxy.
- Check for firewall or network issues that might block proxy communication.

## Resources

- Official Burp Suite Documentation:

(https://portswigger.net/burp/documentation)

- Burp Suite Community Forum:

(https://community.portswigger.net/)

- Burp Suite Tutorials:

 (https://portswigger.net/web-security)
```