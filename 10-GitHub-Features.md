[Introduction](#introduction)<br/>

GitHub is a web-based platform that provides tools for version control and collaborative software development. It allows developers to host their projects, track changes, collaborate with others, and manage code efficiently.<br/>

GitHub is built around Git, a distributed version control system created by Linus Torvalds, the founder of Linux.<br/>

```bash
https://github.com/
```

[Features](#features)<br/>
1. [Codespace](#Codespace)<br/>
1.1. [Installation](#installation)
1.2. [Configuration](#configuration)
1.3. [Usage](#usage)
1.4. [Troubleshooting](#troubleshooting)
1.5. [Resources](#resources)
1. [Pages](#Pages)<br/>
2.1. [Installation](#installation)
2.2. [Configuration](#configuration)
2.3. [Usage](#usage)
2.4. [Troubleshooting](#troubleshooting)
2.5. [Resources](#resources)
1. [Wiki](#Wiki)<br/>
3.1. [Installation](#installation)
3.2. [Configuration](#configuration)
3.3. [Usage](#usage)
3.4. [Troubleshooting](#troubleshooting)
3.5. [Resources](#resources)
1. [Copilot chat](#Copilot-chat)<br/>
4.1. [Installation](#installation)
4.2. [Configuration](#configuration)
4.3. [Usage](#usage)
4.4. [Troubleshooting](#troubleshooting)
4.5. [Resources](#resources)
1. [Copilot X](#Copilot-X)<br/>
5.1. [Installation](#installation)
5.2. [Configuration](#configuration)
5.3. [Usage](#usage)
5.4. [Troubleshooting](#troubleshooting)
5.5. [Resources](#resources)
1. [Actions](#Actions)<br/>
6.1. [Installation](#installation)
6.2. [Configuration](#configuration)
6.3. [Usage](#usage)
6.4. [Troubleshooting](#troubleshooting)
6.5. [Resources](#resources)
1. [Projects](#Projects)<br/>
7.1. [Installation](#installation)
7.2. [Configuration](#configuration)
7.3. [Usage](#usage)
7.4. [Troubleshooting](#troubleshooting)
7.5. [Resources](#resources)
1. [Discussions](#Discussions)<br/>
8.1. [Installation](#installation)
8.2. [Configuration](#configuration)
8.3. [Usage](#usage)
8.4. [Troubleshooting](#troubleshooting)
8.5. [Resources](#resources)
1. [Issue tracking](#Issue-tracking)<br/>
9.1. [Installation](#installation)
9.2. [Configuration](#configuration)
9.3. [Usage](#usage)
9.4. [Troubleshooting](#troubleshooting)
9.5. [Resources](#resources)
1. [Pull requests](#Pull-requests)<br/>
10.1. [Installation](#installation)
10.2. [Configuration](#configuration)
10.3. [Usage](#usage)
10.4. [Troubleshooting](#troubleshooting)
10.5. [Resources](#resources)


## Features
## Codespace

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Usage](#usage)
4. [Troubleshooting](#troubleshooting)
5. [Resources](#resources)

Role: Cloud-based development environment

Details:
- GitHub Codespaces provide a fully-configured development environment directly in your browser, eliminating the need to set up your local environment
- It supports Visual Studio Code extensions and includes a terminal, allowing you to clone repositories, code, debug, and push changes
- Ideal for onboarding new team members quickly or for working from any device

Setting up Codespace:

- Click on the “Code” button (the green button near the top of your repository’s file view)
- In the dropdown menu, select the Codespaces tab
- You will see an option to "Create codespace on main" (or the default branch). If you want to create a Codespace for a specific branch, select the appropriate branch from the dropdown
- Click “Create codespace on [branch]” to start creating your Codespace
- GitHub will then spin up the cloud development environment. This may take a few seconds or minutes depending on your environment configuration

![image](https://github.com/user-attachments/assets/73b3bed8-14f6-4dc6-b820-79fe9b95f187)

Once your Codespace is created, you will be taken to a browser-based VS Code editor. From here, you can:

- Write and edit code.
- Open terminal windows.
- Install dependencies.
- Run tests and applications.
- Use all features you normally get in a local VS Code environment.
- The Codespace environment will come with your repository cloned and ready to work on.


![image](https://github.com/user-attachments/assets/fbe07eba-da41-4b9b-a56c-638278074851)


## Pages
Role: Host project website

Details:
- GitHub Pages allows you to create websites for your projects directly from the repository
- You can use Markdown files or static site generators like Jekyll to build and deploy the site
- This is typically used for documentation, blogs, or even fully-featured project landing pages, and it’s hosted for free by GitHub

Steps:
- Create a new GitHub repository
- Clone it locally (optional) and add your website files (e.g., index.html)
- Commit and push your changes
- Enable GitHub Pages in the repository settings
- Access your site at https://username.github.io/repository-name/

Here is a screenshot of pages created 

![image](https://github.com/user-attachments/assets/eb5f5615-f1a7-4d58-88b4-b8de8618a4df)



## Wiki
Role: Project documentation (SRS, overall architecture design, low-fidelity prototype)

Details:
- The GitHub Wiki is a space within the repository for writing comprehensive documentation
- It's ideal for sharing information like Software Requirements Specifications (SRS), design documents, and architecture overviews
- Teams use it for capturing the project’s evolving documentation (e.g., technical decisions, guides, how-tos)

```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/wiki
```
steps:
- Navigate to the Repository
- Open GitHub in your browser
- Go to the repository where you want to create or view a Wiki

![image](https://github.com/user-attachments/assets/140348a0-595a-45f5-988b-a6779ed29904)

- In the Wiki tab, you will see an option to create your first page if you haven’t created any yet. Click on "Create the first page"

- Enter a title for your Wiki page in the title field. The title will be the page's URL, so name it appropriately (e.g., "Getting-Started" for a tutorial page)

- Write your content in the body section. The GitHub Wiki supports Markdown formatting, which allows you to use headers, lists, links, images, tables, code blocks, etc

![image](https://github.com/user-attachments/assets/bed6cbb6-5fa1-41bc-88ba-c258cccf180f)


## Copilot chat

Role: Real-time coding assistance

Details:
- GitHub Copilot Chat is an AI-powered tool that integrates directly into your IDE (such as VS Code)
- It helps you in real-time by suggesting code snippets, providing explanations for existing code, and assisting with debugging
- Think of it as a collaborative coding partner that can answer specific coding questions, generate code based on descriptions, and streamline your workflow

Steps
- Sign up for GitHub Copilot on GitHub
- Install the GitHub Copilot extension in your IDE (e.g., Visual Studio Code)
- Authenticate your GitHub account in the IDE
- Start a new project or open an existing one
- Use GitHub Copilot by typing code and accepting suggestions
- Write comments for context-aware suggestions
- Explore GitHub Copilot Labs for additional features (if available)
- Configure settings as needed

![image](https://github.com/user-attachments/assets/f5b59d38-1c26-475b-91e5-0bcc064ddc23)



## Copilot-X
Role: Code completion

Details:
- GitHub Copilot X is a more advanced version of GitHub Copilot, offering AI-powered code completions as you type
- It understands context from your comments and code, suggesting entire functions or blocks of code
- This feature helps improve productivity by reducing the amount of repetitive code you need to write and ensuring that the code is contextually accurate

Steps
- Sign up for GitHub Copilot X on GitHub
- Install the GitHub Copilot X extension in your IDE (e.g., Visual Studio Code)
- Authenticate your GitHub account in the IDE
- Open a project or file in your IDE
- Use the GitHub Copilot X chat interface to ask questions and get code suggestions
- Receive inline suggestions while coding
- Use contextual understanding by writing comments
- Explore advanced features like test generation and documentation
- Provide feedback for improvements
- Configure settings as needed

## Actions
Role: Workflow automation

Details:
- GitHub Actions allow you to automate tasks like testing, building, and deploying your code
- You define custom workflows using YAML files that trigger based on events like pushing code, making pull requests, or releasing software
- Common use cases include CI/CD pipelines, automatic testing, deployment to cloud services, and running scheduled maintenance scripts

Steps:
- Go to the repository and click the "Actions" tab.
![image](https://github.com/user-attachments/assets/e55ed3f6-123b-4b10-8f4d-bc9473bacecb)

- Choose a workflow template or create a custom workflow file
- Define the workflow in a YAML file (.github/workflows)
- Commit the workflow file to activate the workflow

![image](https://github.com/user-attachments/assets/c135eb7d-d5e9-453d-ad41-fc944878597d)

- Trigger and monitor the workflow automatically on events like push or pull requests
- Use prebuilt actions and secrets for automating tasks securely

Here the workflow in actions

![image](https://github.com/user-attachments/assets/6111bd29-3ccb-4aff-be87-79bdbf570614)

## Projects
Role: Task organization

Details:
- GitHub Projects offers Kanban-style boards for tracking tasks and managing project work
- It allows teams to create, organize, and prioritize tasks, making it easier to manage workflows
- You can link issues and pull requests to specific tasks to track progress, assign team members, and view overall project timelines

Steps:
- Go to the repository and click the "Projects" tab
- Click "New Project" and choose a template
- Name the project and create columns.
- Add issues, pull requests, or notes as cards to the project
- Track progress by moving cards across columns
- Use automation, collaborate, and filter tasks to manage the project effectively

![image](https://github.com/user-attachments/assets/0293f89d-e094-4cb1-a8c8-464d999c0479)


## Discussions
Role: Use for 5 tabs (General, Q&A, announcements, ideas, and polls)

Details:
- GitHub Discussions is a space for open-ended conversations within a repository
- It provides five tabs:
  - General for ongoing conversations
  - Q&A for questions and answers
  - Announcements for project updates
  - Ideas for brainstorming and suggesting new features
  - Polls to gather feedback from the community
- It helps facilitate collaboration and communication within the team and the broader community of contributors

Steps
- Go to the Repository and click the "Discussions" tab
- Click "New Discussion" to start a conversation
- Choose a Category (e.g., Q&A, Ideas, General)
- Add a Title and Description for your discussion
- Submit the Discussion by clicking "Start Discussion"
- Engage by replying, reacting, and marking answers if needed


```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/discussions
```

![image](https://github.com/user-attachments/assets/2ffc9645-37f6-4f1e-b815-42635ccd9349)


## Issue tracking
Role: Assign tasks, track progress, and communicate

Details:

- GitHub Issues allow teams to track bugs, enhancements, and other tasks
- You can assign tasks to team members, set labels, milestones, and priorities
- Each issue has its own comment thread, which is ideal for discussing progress, providing updates, and closing out tasks when completed

Steps
- Go to the repository
- Click on the "Issues" tab
- Click "New Issue"
- Add a title and description, and fill out the issue template if there’s one
- Add labels, assign team members, or milestones
- Submit the issue
- Participate in discussions and track the issue’s progress

```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/issues
```

![image](https://github.com/user-attachments/assets/40ead5e6-f10a-42ee-ad38-9f2259b439c0)


## Pull requests
Role: Review and merge changes

Details:
- Pull requests (PRs) are a critical part of the GitHub workflow for team-based development
- It has 5 stages which includes:
  - Create branch
  - Create a pull request
  - Discuss changes
  - Merge changes

- They allow developers to propose changes, request reviews, and discuss the code before merging it into the main branch
- PRs support code reviews, inline comments, and approval processes, ensuring that only thoroughly-reviewed code gets merged
- GitHub also provides CI/CD integration within pull requests to automatically run tests and checks on the proposed changes

```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team4/pulls
```

![image](https://github.com/user-attachments/assets/b819ec4c-2ef7-4e92-ada6-35ef21ff7359)
