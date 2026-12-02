## 1. What is Jenkins?

Jenkins is an open-source automation server used to automate software build, testing and deployment processes.

It is commonly used for Continuous Integration (CI) and Continuous Delivery/Deployment (CD).

**Benefits:**
- Automates repetitive tasks.
- Reduces manual effort.
- Saves time.
- Improves consistency and reliability.
- Helps identify errors early.

## 2. What is a Jenkins Pipeline?

A Jenkins Pipeline is a sequence of automated steps used to build, test and deploy an application.

**Typical pipeline stages:**

1. Checkout – Get source code from GitHub.
2. Build – Build the application.
3. Test – Run tests.
4. Deploy – Deploy the application to a server.

## 3. What is a Jenkinsfile?

A Jenkinsfile is a text file that defines the Jenkins Pipeline.

It contains:
- Pipeline structure.
- Agent requirements.
- Stages.
- Steps and commands.

**Example Jenkinsfile:**

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }
    }
}
```

Jenkins reads the Jenkinsfile and executes the defined instructions.

## 4. Jenkins Controller and Agent

**Controller:**
- Manages Jenkins.
- Schedules pipeline jobs.
- Assigns work to agents.
- Manages Jenkins configuration.

**Agent:**
- Executes pipeline tasks.
- Runs shell commands.
- Performs builds and tests.

The controller manages the work, while agents execute it.

## 5. Declarative vs Scripted Pipeline

Jenkins supports two main Pipeline syntax styles.

| Declarative Pipeline | Scripted Pipeline |
|---|---|
| Structured syntax | Based on Groovy scripting |
| Easier for beginners | More flexible |
| Uses predefined structure | Allows more programming logic |

## 6. Jenkins Webhook

A webhook is a notification sent from GitHub to Jenkins when an event occurs, such as a code push.

**Workflow:**

1. Developer pushes code to GitHub.
2. GitHub sends a webhook notification.
3. Jenkins receives the notification.
4. Jenkins triggers the configured pipeline.

## 7. Jenkins Polling

Polling means Jenkins periodically checks the Git repository for new changes.

**Example:**

- Jenkins checks GitHub every five minutes.
- A developer pushes code at 10:02.
- Jenkins checks at 10:05.
- Jenkins detects the changes and triggers the pipeline.

**Webhook vs Polling:**
- Webhook: GitHub notifies Jenkins.
- Polling: Jenkins periodically checks GitHub.

## 8. Jenkins Plugins

Plugins extend Jenkins functionality and integrate it with other tools.

Examples:
- Git plugin – Git repository integration.
- GitHub plugin – GitHub integration.
- Docker Pipeline plugin – Docker-related pipeline functionality.
- SSH Agent plugin – SSH credential support.

## 9. How to Monitor a Jenkins Pipeline

To investigate a failed pipeline:

1. Open the Jenkins dashboard.
2. Select the relevant job or pipeline.
3. Open the failed build number.
4. Check the stage results.
5. Open Console Output.
6. Identify the failed command or error.
7. Fix the issue and run the pipeline again.

## 10. React Application Deployment Using Jenkins

A typical deployment workflow:

1. Developer pushes code to GitHub.
2. Jenkins pipeline is triggered.
3. Jenkins checks out the source code.
4. `npm install` installs project dependencies.
5. `npm run build` generates production files.
6. `rsync` transfers the files to the server over SSH.
7. Nginx serves the website.

**Commands:**

```bash
npm install
npm run build
```

- `npm install` installs project dependencies defined in `package.json`.
- `npm run build` executes the project's build script.

**Rsync example:**

```bash
rsync -avz -e ssh dist/ ubuntu@SERVER_IP:/var/www/html/
```

This synchronizes the contents of the `dist` directory to the remote server over SSH.

The output directory may be `build/` or `dist/`, depending on the project configuration.

## 11. Why Use Jenkins Instead of Running Commands Manually?

Jenkins automates repetitive build, testing and deployment tasks. It reduces manual effort, saves time and improves consistency and reliability.

