# Google App Engine Installation and Configuration Guide

## Overview

This practical demonstrates the installation and configuration process of Google App Engine using a simple Python project. The guide covers Google Cloud setup, enabling APIs, GitHub repository creation, Cloud Shell usage, and execution of a Python test file.

---

# What is Google App Engine?

Google App Engine (GAE) is a Platform as a Service (PaaS) provided by Google Cloud Platform (GCP). It allows developers to deploy and run web applications without managing servers.

### Features of Google App Engine

* Automatic scaling
* Fully managed infrastructure
* Supports multiple programming languages
* Built-in security
* Easy deployment
* Cloud monitoring integration

---

# Prerequisites

Before starting, ensure you have:

* Google Account
* Internet Connection
* Git installed
* GitHub account
* Basic knowledge of Python and terminal commands

---

# Step 1: Create Google Cloud Account

## Procedure

1. Open Google Cloud Console:
   [https://console.cloud.google.com](https://console.cloud.google.com)

2. Sign in using your Google account.

3. Accept all terms and conditions.

4. Activate free trial if required.

5. Complete billing setup if asked.

---

# Step 2: Create a New Project

## Procedure

1. Open Google Cloud Console.

2. Click on the Project Selector from the top navigation bar.

3. Click on:

   New Project

4. Enter the following details:

* Project Name
* Organization (Optional)

5. Click:

   Create

6. Wait for project creation to complete.

---

# Step 3: Enable Google App Engine Admin API

## Procedure

1. In Google Cloud Console, locate the search box at the top.

2. Type:

   Google App Engine Admin API

3. Open:

   App Engine Admin API

4. Click:

   Enable

5. Wait for the API to activate.

## Purpose

This API is required for deploying and managing applications in Google App Engine.

---

# Step 4: Create GitHub Repository for Test Project

## Procedure

1. Open GitHub:

   [https://github.com](https://github.com)

2. Sign in to your GitHub account.

3. Click:

   New Repository

4. Enter repository name:

   google-app-engine

5. Select:

* Public Repository
* Add README (Optional)

6. Click:

   Create Repository

---

# Step 5: Create Simple Python Test File

## Create a Python File

Create a file named:

```python
test.py
```

## Add the Following Code

```python
print("Hello, world!")
print("This is a simple Python output example.")
```

---

# Step 6: Initialize Git Repository Locally

## Open Git Bash or Terminal

Navigate to your project folder.

## Execute the Following Commands

### Initialize Git

```bash
git init
```

### Add Files

```bash
git add .
```

### Commit Files

```bash
git commit -m "first commit"
```

### Rename Branch

```bash
git branch -M main
```

### Add Remote Repository

```bash
git remote add origin https://github.com/Krushnaapatil/google-app-engine.git
```

### Push Code to GitHub

```bash
git push -u origin main
```

---

# Step 7: Open Google Cloud Shell

## Procedure

1. Open Google Cloud Console.

2. Click the Terminal Icon from the upper-right corner.

3. Google Cloud Shell will open.

4. Wait until initialization completes.

---

# Step 8: Clone GitHub Repository in Cloud Shell

## Execute the Following Commands

### Check Existing Files

```bash
ls
```

### Clone Repository

```bash
git clone https://github.com/Krushnaapatil/google-app-engine.git
```

### Verify Cloned Repository

```bash
ls
```

### Move into Repository

```bash
cd google-app-engine/
```

### Check Files

```bash
ls
```

---

# Step 9: Run Python File

## Execute Python Program

```bash
python test.py
```

## Expected Output

```text
Hello, world!
This is a simple Python output example.
```

---

# Example Terminal Output

```bash
Welcome to Cloud Shell! Type "help" to get started, or type "gemini" to try prompting with Gemini CLI.
Your Cloud Platform project in this session is set to te-pratical.
Use `gcloud config set project [PROJECT_ID]` to change to a different project.

patilkrushna222004@cloudshell:~ (te-pratical)$ ls
README-cloudshell.txt

patilkrushna222004@cloudshell:~ (te-pratical)$ git clone https://github.com/Krushnaapatil/google-app-engine.git
Cloning into 'google-app-engine'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

patilkrushna222004@cloudshell:~ (te-pratical)$ ls
google-app-engine  README-cloudshell.txt

patilkrushna222004@cloudshell:~/google-app-engine (te-pratical)$ ls
test.py

patilkrushna222004@cloudshell:~/google-app-engine (te-pratical)$ python test.py
Hello, world!
This is a simple Python output example.
```

---

# Important Git Commands

| Command                 | Description               |
| ----------------------- | ------------------------- |
| git init                | Initialize Git repository |
| git add .               | Add all files             |
| git commit -m           | Save changes locally      |
| git branch -M main      | Rename branch to main     |
| git remote add origin   | Connect GitHub repository |
| git push -u origin main | Push project to GitHub    |

---

# Important Cloud Commands

| Command                   | Description            |
| ------------------------- | ---------------------- |
| ls                        | List files and folders |
| cd                        | Change directory       |
| python test.py            | Execute Python file    |
| gcloud config set project | Change current project |

---

# Advantages of Google App Engine

* Serverless deployment
* Automatic resource management
* Fast application deployment
* Built-in scalability
* Easy cloud integration
* Reliable infrastructure

---

# Disadvantages of Google App Engine

* Billing account required
* Limited low-level control
* Vendor dependency
* Resource limits in free tier

---

# Conclusion

Google App Engine simplifies application deployment and cloud configuration by managing infrastructure automatically. Using GitHub integration and Cloud Shell, developers can quickly upload, manage, and execute applications directly from the cloud environment.
