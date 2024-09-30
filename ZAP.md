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

[Introduction](Introduction)











