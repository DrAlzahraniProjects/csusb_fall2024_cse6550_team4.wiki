This wiki provides a guide to setting up and the usage of the github copilot

![github copilot](https://github.com/user-attachments/assets/230774c6-d34b-48f4-8c67-151e94877296)

# Table of contents
1. [Installation](#Installation)
2. [Configuration](#Configuration)
3. [Implementation](#Implementation)
4. [Usage](#Usage)
5. [Troubleshooting](#Troubleshooting)
## 1. GitHub Copilot

Role: Real-time coding assistance

GitHub Copilot is an AI-powered coding assistant that integrates directly into development environments like Visual Studio Code (VS Code), Neovim, and more. It leverages OpenAI’s Codex model to help developers by suggesting code completions, generating entire lines or blocks of code, and even creating functions based on the context of what you’re writing.

Here’s a clearer breakdown of how GitHub Copilot works:

**Real-time Code Suggestions:** While you’re typing, GitHub Copilot analyzes your code and offers real-time suggestions. These suggestions can be anything from a small line of code to an entire function or algorithm, depending on the context.

**Context Awareness:** Copilot uses the context of your current file, the comments you’ve written, and your coding style to tailor its suggestions. For example, if you write a comment saying, "function to fetch user data," Copilot might suggest a function outline or even the complete function code based on the programming language.

**Code Completion:** It can complete code blocks or auto-fill function arguments. It works similarly to an autocomplete feature but goes much further by suggesting code in various languages and frameworks.

**Multi-Language Support:** GitHub Copilot supports multiple languages like Python, JavaScript, TypeScript, Ruby, Go, and many more. It is particularly effective in popular languages but is still learning and improving in others.

**Learning from Data:** GitHub Copilot is trained on a large dataset of public code repositories, allowing it to offer suggestions based on common patterns and best practices. However, it doesn’t just copy code directly from repositories; it uses the data to create generalized suggestions.

In essence, GitHub Copilot acts like an intelligent coding partner, enhancing productivity by reducing repetitive coding tasks, helping discover best practices, and offering helpful suggestions to improve code quality. 

# Installation

### Setup for github copilot

1. Prerequisites

* A GitHub account.
* A supported IDE (like Visual Studio Code, Neovim, or JetBrains).
* Basic knowledge of installing extensions or plugins in your IDE.

These essentials ensure you can effectively set up and use GitHub Copilot within your development workflow.

Installing gitHub copilot

* Open Visual Studio Code.
* Press Ctrl + Shift + X to open Extensions.
* Search for “GitHub Copilot”.
* Click “Install” to add it to your IDE.

**Steps to Activate**
* Install the GitHub Copilot extension in Visual Studio Code.

![Screenshot (44)](https://github.com/user-attachments/assets/956bd899-fb31-479f-b01e-8572ed4de1c7)

"First step of downloading GitHub Copilot in Visual Studio Code: opening the VS Code editor and navigating the welcome page."

![Screenshot (45)](https://github.com/user-attachments/assets/3b2923c3-3dd8-4060-b3c3-9c7eac68d523)
  *  Visual Studio Extensions Manager showing GitHub Copilot and Copilot Chat installation options

![Screenshot (25)](https://github.com/user-attachments/assets/36d28850-435d-47ef-9e3b-8e4134758498)

* Enable Copilot Chat from the extension’s settings

![Screenshot (26)](https://github.com/user-attachments/assets/939df187-8e38-4685-b39b-20990939f315)

* Ask coding questions, get suggestions, or debug code using the chat window.

![Screenshot (27)](https://github.com/user-attachments/assets/92faae2b-a618-4e7d-9758-04116e3f7457)


# Configuration

### Configuring GitHub Copilot in Visual Studio Code

You can access GitHub Copilot’s settings by navigating to File > Preferences > Settings (or use the shortcut Ctrl+, on Windows/Linux or Cmd+, on Mac). In the Settings panel, type "GitHub Copilot" in the search bar to filter for settings specific to the extension.

Key Configuration Options:
Enable or Disable Copilot

Setting: github.copilot.enable
Default: true
Description: Toggle this setting to enable or disable Copilot suggestions entirely.
Inline Suggestions

Setting: github.copilot.showInEditor
Default: true
Description: Controls whether Copilot’s suggestions appear inline with your code. Set to false to disable inline suggestions and keep them in a separate UI instead.
Suggestion Delay

Setting: github.copilot.suggestionDelay
Default: 50 ms
Description: Adjust the delay before Copilot starts suggesting code after you start typing. Increase the delay if suggestions appear too quickly.
Method Signatures

Setting: github.copilot.showMethodSignatures
Default: true
Description: Toggle to display or hide method signatures in Copilot’s suggestions.
Experimental Version

Setting: github.copilot.experimental.enableV2
Default: false
Description: Enable the experimental V2 version for improved suggestions. Recommended for advanced users.
Maximum Completions

Setting: github.copilot.maxCompletions
Default: 5
Description: Specify the maximum number of completions Copilot will provide for each input.

![vs-toolbar-options](https://github.com/user-attachments/assets/1715a2b2-69cf-4b19-8ddc-c7a2fba05779)
 * configuration of  github copilot

![con](https://github.com/user-attachments/assets/a3bbbf5a-a4db-4678-89b9-a6dd7dda9158)

* Configuring GitHub Copilot in your environment

![vsc-sign-in](https://github.com/user-attachments/assets/1301b0a4-bfc4-429e-bf78-7e1fdb2e5666)

 * this is the other step for the setup of github copilot

![copilot-chat-context-hash-reference](https://github.com/user-attachments/assets/3f806563-651a-4325-8f14-c07cb9faba11)
  * Tips& Tricks of github copilot

![command-center-open-chat](https://github.com/user-attachments/assets/56d7a244-6bf9-46b8-8a31-38d01cb32523)
 
* its the set up of the configuration of the github copilot

**These are the other way of steps we can setup the configuration**

* Enable/Disable Copilot: Toggle this to turn Copilot on or off.   
* Inline Suggestions: Choose whether suggestions appear directly in your code editor or in a separate panel.
* Suggestion Delay: Adjust the time delay before suggestions appear.
* Method Signatures: Toggle the display of method signatures in suggestions.
* Experimental Version: Enable the experimental version for potentially improved suggestions.
* Maximum Completions: Set a limit on the number of suggestions provided for each prompt.

Refine Prompts: Provide more specific prompts to guide Copilot's suggestions.   
Experiment with Settings: Adjust settings to find your preferred configuration.
Leverage Copilot Chat: Use Copilot Chat for more complex queries and discussions.

**And these are the tips for the configuration of github copilot**
* Inline Suggestions: Toggle on/off
* Suggestion Delay: Adjust time
* Completions: Increase limit
* Method Signatures: Enable/disable
* Experimental Version: Enable V2
* Comments/Names: Be specific
* Language Filters: Set language
* Copilot Chat: Use for complex queries
* IDE Settings: Customize per IDE
* Project Settings: Align with standards

# Implementation

* Using Copilot for Code Completions
Objective: Demonstrate how Copilot's code suggestions can be integrated into various stages of coding.
Example: "You can use Copilot to autocomplete functions. Start by writing the beginning of a function, and Copilot will suggest the rest. For instance, typing def calculate_sum( will prompt Copilot to suggest parameter and body completions."
<img width="1512" alt="Screenshot 2024-11-22 at 10 22 17 PM" src="https://github.com/user-attachments/assets/aaa5b074-36d4-4969-9caa-0dac61d612d5">

* "Copilot identifies the mistral key in the `.env` file and shows its references in the code."

* Generating Functions from Prompts
Objective: Show how to prompt Copilot to generate entire functions based on descriptions.
Example: "Write a prompt like, Generate a function to fetch and display API data and Copilot will suggest a complete function definition. This approach saves time for repetitive or straightforward tasks, allowing you to focus on complex logic."

* Comment-Driven Development
Objective: Explain the use of comments to guide Copilot in creating code that matches requirements.
Example: "Add a comment explaining the function's purpose, e.g., # This function checks if a number is prime and Copilot will offer a code suggestion based on this comment. This is useful for developers who prefer to outline their functions before implementation."

* Improving Code Quality and Readability
Objective: Describe how Copilot can suggest best practices for code structure and readability.
Example: "Copilot can help format code by suggesting optimizations and refactoring. For instance, if you write inefficient or repetitive code, it may suggest a cleaner approach automatically."

* Refining Suggestions with Context
Objective: Show how providing detailed context improves suggestion accuracy.
Example: "If you’re working with specific libraries, adding imports at the start of your file signals Copilot to suggest functions compatible with those libraries. For instance, importing pandas as pd will prompt Copilot to suggest pandas-related functions."
Session Management

![WhatsApp Image 2024-11-22 at 9 56 07 PM](https://github.com/user-attachments/assets/b2be2414-e32d-45a0-94ef-6aa859de1f3e)
  * "GitHub Copilot suggests refactoring `handle_feedback` with reusable helper functions for better readability"

**The chatbot initializes a session state to store:** 

* chat_history for tracking the conversation.feedback for storing user-provided feedback on bot responses.
The initialize_milvus() function sets up a vector_store for conversational data.

![WhatsApp Image 2024-11-22 at 9 56 07 PM](https://github.com/user-attachments/assets/0ac82572-0af3-43ea-869d-819841dfd25c)
 * "GitHub Copilot offers quick fixes and explanations to enhance code functionality and clarity."

* Message Rendering:

**The code differentiates between:**

* User Messages: Styled with the user-message class.
* Bot Responses: Styled with the bot-message class and include a feedback widget.
* Feedback System:
Feedback options (e.g., thumbs up/down, stars) are dynamically added for bot responses.
Feedback is stored in session_state for future analysis and chatbot improvement.

![7259f6f1-b74c-4c81-9569-ae48f96f15da](https://github.com/user-attachments/assets/81576d0d-f934-4df1-9980-bd94f69c14be)
    * Below is a screenshot of the relevant code handling session management, message rendering, and the feedback system

![WhatsApp Image 2024-11-22 at 9 56 07 PM](https://github.com/user-attachments/assets/89df94b7-5008-4ac2-8c50-ff3c5a0a83bc)
* GitHub Copilot suggests generating documentation, tests, or refactoring the `display_performance_metrics()` function
  
  

# Usage

### Usage Section in GitHub Copilot

- **Getting Started:** Instructions for installation and setup in your IDE.
- **Basic Commands:** Key commands for accepting (Tab) and navigating (arrow keys) suggestions.
- **Contextual Coding:** Tips for writing comments or function names to prompt relevant suggestions.
- **Feedback:** Guidance on accepting, rejecting, or modifying suggestions to improve accuracy.
- **Integration:** Suggestions for incorporating Copilot into various coding workflows.
- **Advanced Features:** Information on multi-line code suggestions and automatic documentation generation.
![WhatsApp Image 2024-11-22 at 9 56 07 PM](https://github.com/user-attachments/assets/009d9017-46ae-43d6-af49-0eb6ee79154c)

  * We are receiving suggestions by using `@` in the code editor

![WhatsApp Image 2024-11-22 at 9 56 07 PM (1)](https://github.com/user-attachments/assets/afc39dfe-d3c7-43a5-9ea7-c4ed7eb8bd44)

  * We are receiving suggestions by using `/` in the code editor

###  Enabling gitHub copilot in your IDE

After installing, sign in to your GitHub account through the IDE when prompted.

* Install GitHub Copilot and sign in to your GitHub account.
* Authorize Copilot to access your account and repositories.
* Follow the setup prompts to enable Copilot in your IDE.

### Using gitHub copilot

* GitHub Copilot gives real-time code suggestions. Press **Tab** to accept or edit them as needed.
* Type comments or function names, and Copilot will suggest matching code.

For example:

- **Type a comment** like `// function to calculate sum`, and GitHub Copilot might suggest the code for a sum function.
- **Start a function name** like `getUserData`, and Copilot can suggest the rest of the function based on context.

Here’s a simple explanation:

1. **Go to Your Repository’s Wiki**:
   - Open your GitHub repository and click on the **Wiki** tab.

2. **Edit or Create a Page**:
   - Click **New Page** to start a new one or **Edit** on an existing page.

3. **Add the Link**:
   - Type this in the editor:
     ```
     [Click here for Streamlit App Info](https://streamlit.io/)
     ```
   - Replace the link and text with whatever you want.

4. **Save**:
   - Click **Save Page** to save your changes.

![dcf5e2ce-cf96-4c0c-9538-fb43f754fcd0](https://github.com/user-attachments/assets/4ffdb967-d4a1-46bc-9093-30b299d24acd)
           Done! Now everyone can see and use the link in your Wiki.


### Overview of GitHub Copilot Features

- **Contextual Understanding:** Uses code context, including variables and frameworks, for accurate suggestions.
- **Multi-Line Suggestions:** Generates multi-line code for complex functions as you type.
- **Feedback Mechanism:** Accept, reject, or modify suggestions to improve accuracy.
- **IDE Integration:** Operates seamlessly within your IDE as a coding assistant.
- **Inline Snippet Suggestions:** Offers inline code snippets while you type.
- **Navigation of Suggestions:** Cycle through suggestions with arrow keys; accept with Tab.
- **Automatic Documentation:** Generates documentation comments based on code context.

![Screenshot (21)](https://github.com/user-attachments/assets/33c8430a-1b8f-4b11-be77-2635910cd566)

                     Usage process for the github copilot.
<img width="1512" alt="Screenshot 2024-11-22 at 9 49 32 PM" src="https://github.com/user-attachments/assets/c2112417-a9e1-4259-8546-205929940858">
 * Copilot summarizes the repository's purpose and language composition

*Here are some quick ways to use GitHub Copilot:*

* Basic Completion
Start writing a function or line, and Copilot will complete it.
```
javascript
Copy code
function add(a, b) { return 
// Suggests: return a + b;
```
* Use Comments
Describe code in a comment, and Copilot will generate it.
```
python
Copy code
# Calculate factorial
def factorial(n):
# Suggests recursive factorial code
```
* Boilerplate Code
Write a common pattern, like setting up a server.
```
javascript
Copy code
// Create Express server
const express = require('express');
// Suggests basic server setup
```
* API Calls
Automatically suggest API request patterns.
```
python
Copy code
def fetch_data(url):
# Suggests requests.get with error handling
```
* Data Manipulation
Quickly create data-processing functions.

python
Copy code
```
# Filter list for age > 18
def filter_adults(data):
# Suggests list comprehension
```

### 5. **Troubleshooting**

Common issues with GitHub Copilot and solutions:

- **Issue: Delay in Suggestions**
  - **Solution**: Ensure stable internet and adjust suggestionDelay in settings to reduce lag.
![error](https://github.com/user-attachments/assets/dad1e35a-898d-4fc6-bcaf-ac568f1cbf29)
   * "GitHub Copilot prompts users to agree to additional telemetry terms for the technical preview."

- **Issue: Irrelevant Suggestions**
  - **Solution**: Add detailed comments in your code to clarify intent, update VS Code and Copilot, and set a specific languageFilter.
![download](https://github.com/user-attachments/assets/3f0421bf-3f98-4b29-af10-c85eced70baf)
     
   * "The GitHub Copilot menu provides troubleshooting and learning options."

- **Issue: No Suggestions for Existing Code**
  - **Solution**: Modify or add new code to trigger suggestions.

![WhatsApp Image 2024-11-22 at 9 56 07 PM (1)](https://github.com/user-attachments/assets/820fb9ff-4f4a-47b9-815f-baddf11c2888)
  * i have not found any suggestion by the github copilot

- **Issue: GitHub Copilot Crashing or Unresponsive**
  - **Solutions**:
    1. **Identify Extension Conflicts**: Open Command Palette > disable each extension individually to isolate conflicts.
    2. **Clear Cache**:
       - Windows: %APPDATA%\Code\User\globalStorage\github.copilot
       - Mac/Linux: ~/.config/Code/User/globalStorage/github.copilot
    3. **Reinstall GitHub Copilot** if issues persist.

![WhatsApp Image 2024-11-22 at 9 56 07 PM](https://github.com/user-attachments/assets/8530402f-3d0e-41b5-a7be-feaa27451508)
 * "I'm facing an issue with GitHub Copilot's suggestions not meeting my expectations

![WhatsApp Image 2024-11-22 at 9 56 07 PM (1)](https://github.com/user-attachments/assets/acacec30-1709-4830-9a23-31c05ff2533c)
 * facing error that no access for github copilot

---

### Additional Diagnostics

1. **Network Diagnostics**:
   - Check for network-related issues by going to **Help > Toggle Developer Tools** in VS Code and viewing the **Network** tab to detect any latency or failed connections.

2. **Quick-Reference Settings Table**:
   | Setting                  | Description                                | Example Value       |
   |--------------------------|--------------------------------------------|---------------------|
   | suggestionDelay        | Adjust delay for suggestions               | 300               |
   | languageFilter         | Filter for language suggestions            | "javascript"      |
   | enableAutoCompletion   | Enables or disables auto-completion        | true or false   |

---

By following these guidelines and examples, you can improve GitHub Copilot’s performance and efficiency in various project environments.

---


