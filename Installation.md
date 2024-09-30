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





















