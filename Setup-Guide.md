## Setup Guide

This setup guide covers how to set up a project on the SonarQube dashboard and scan your project source code.

### 1. Start SonarQube

To start SonarQube dashboard, you can execute the **up** command. Alternatively, you can use the **start** alias 
command.

```bash
# Start SonarQube Docker containers.
$ sonarqube up

# Or use alias command
$ sonarqube start
```

The Docker containers will run in the background ("detached" mode).

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-00.png" alt="Step 00" width="100%">
  </p>
</details>

### 2. Log into SonarQube dashboard

Once the SonarQube containers are up and running, you will access SonarQube dashboard in your web browser at: 
http://localhost:9000 or use the **dashboard** command to open SonarQube dashboard in your default browser.

```bash
# Open SonarQube dashboard in the browser.
$ sonarqube dashboard
```

The first time you log in to the SonarQube dashboard, you will use the default System Administrator credentials:

- login: **admin**
- password: **admin**

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-01.png" alt="Step 01" width="100%">
  </p>
</details>

### 3. Change default credentials

SonarQube will request you to **change your password** once you are logged in with the default System Administrator 
credentials.

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-02.png" alt="Step 02" width="100%">
  </p>
</details>

### 4. Select a project type

SonarQube dashboard will present you with the *"How do you want to create your project?"* prompt. You will select the 
**"Manually"** option.

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-03.png" alt="Step 03" width="100%">
  </p>
</details>

### 5. Create a new project

You will need to provide a **Project Display Name**, **Project Key** and click the **Set Up** button. SonarQube 
automatically pre-populates the **Project Key** when you enter the **Project Display Name**.

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-04.png" alt="Step 04" width="100%">
  </p>
</details>

### 6. Select analyse method

SonarQube dashboard will present you with the *"How do you want to analyze your repository?"* prompt. You will select 
the **"Locally"** option.

<details>
<summary><b>Preview</b></summary>
<p align="center">
  <img src="./images/step-05.png" alt="Step 05" width="100%">
</p>
</details>

### 7. Generate a token

You will need to generate a **Project Token**. This token is the authorisation token used by SonarScanner to submit 
your project source code analysis report to the SonarQube dashboard. Provide a **Token name** and click the 
**Generate** button.

<details>
<summary><b>Preview</b></summary>
<p align="center">
  <img src="./images/step-06.png" alt="Step 06" width="100%">
</p>
</details>

### 8. Store new token

Once you clicked on the **Generate** button, SonarQube will provide you with your new generated token. In our example 
the **Project Token** is:

```
sqp_0517ed8654e801cbe43264bd7121b3cdd223f02e
```

<details>
<summary><b>Preview</b></summary>
<p align="center">
  <img src="./images/step-07.png" alt="Step 07" width="100%">
</p>
</details>

### 9. Configure SonarScanner properties

SonarQube dashboard will provide options on how to analyse your project source code. ***Localhost SonarQube*** 
simplifies this process. Before you scan your project source code, you must configure SonarScanner 
`sonar-project.properties` file that is most appropriate for your needs. 

In our example, we will use the default `sonar-project.properties` that ***Localhost SonarQube*** provides. You can use 
the **publish** command to copy the default `sonar-project.properties` file to your project root directory.

```bash
$ sonarqube publish
```

You will need to modify the `sonar-project.properties` file to include the **Project Key** and **Project Token**.

```ini
# Must be unique in a given SonarQube instance.
sonar.projectKey=example

# The authentication token or login of a SonarQube user with
# Execute Analysis permission on the project.
sonar.login=sqp_0517ed8654e801cbe43264bd7121b3cdd223f02e
```

Please visit [SonarScanner Analysis Parameters Documentation](https://docs.sonarqube.org/latest/analysis/analysis-parameters/) 
for additional instructions to configure project analysis settings.

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-08.png" alt="Step 08" width="100%">
  </p>
</details>


### 10. Scan your project source code

Once you have configured SonarScanner `sonar-project.properties` file for your project. You can run the **scan** 
command in your project root directory to analyse your project source code. Alternatively, you can use the **analyse** 
alias command.

```bash
# Scan project source code with SonarScanner.
$ sonarqube scan

# Or use alias command
$ sonarqube analyse
```

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-09.png" alt="Step 09" width="100%">
  </p>
</details>

### 11. View analysis report

Once SonarScanner has completed analysing your project source code, the SonarQube dashboard will automatically be 
updated with the analysis report.

<details>
<summary><b>Preview</b></summary>
  <p align="center">
    <img src="./images/step-10.png" alt="Step 10" width="100%">
  </p>
</details>
