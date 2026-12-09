# Jenkins

https://github.com/addamstj/simple-java-maven-app

## Setup

https://github.com/jenkinsci/docker

`docker run -p 8080:8080 -p 50000:50000 --restart=on-failure -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk21`


- Jenkins image was downloaded successfully
- The container is running
- Jenkins is listening on port 8080
- The web interface is ready

![alt text](image-4.png)

![alt text](image-6.png)

## Login to jenkins

## Find the Jenkins container

In a bash window, run:

`docker ps`

![alt text](image-2.png)

In this case, the CONTAINER_ID is:

`71049dee3055`

The name of the container is:

`sweet_dijkstra`

The Container name and ID is created randomly.
## Obtain the container's password 

```
docker exec -it 71049dee3055 sh -c "cat /var/jenkins_home/secrets/initialAdminPassword"
```
or 

```
docker exec -it sweet_dijkstra sh -c "cat /var/jenkins_home/secrets/initialAdminPassword"
```
![alt text](image-3.png)



### Login
Open in web browser ur and enter the pasword that was obtained:

`http://localhost:8080/`

![alt text](image-1.png)

## Install suggested plugins

Select `Install suggested plugins` and follow the installation instructions.

![alt text](image-5.png)

# Create a pipeline

On the homepage, click on `create a job` and then select `pipeline`, give it the name: `My Pipeline`

![alt text](image-7.png)

## Build triggers

Build triggers - say when to run a job.

Build periodically - you can set an interval when to build/clear (periodically). 

Poll Source Code Management (Poll SCM) - Jenkins periodically checks the source code repository (GitHub, GitLab, Bitbucket, etc.) for changes.

![alt text](image-8.png)

## Install maven on container

Maven's purpose: to automate building and managing Java projects.

Login to container:

```
docker exec -it -u root sweet_dijkstra bash
```


![alt text](image-9.png)

```
apt-get update
```

![alt text](image-10.png)

```
apt-get install maven
```

![alt text](image-11.png)

## Create Jenkins file

In VS Code, create a new folder called:

`udemy-jenkins`

Create a file called:

`Jenkins`

Add the code below in the `Jenkins file` in VS Code:

```
pipeline {
    // Run the pipeline on any available Jenkins agent
    agent any

    stages {

        // Clean the Jenkins workspace before starting the build
        stage("Clean Up") {
            steps {
                deleteDir()
            }
        }

        // Clone the application source code from GitHub
        stage("Clone Repo") {
            steps {
                sh "git clone https://github.com/addamstj/simple-java-maven-app.git"
            }
        }

        // Build the application and create the Maven package
        stage("Build") {
            steps {
                // Change into the cloned repository directory
                dir("simple-java-maven-app") {
                    sh "mvn clean install"
                }
            }
        }

        // Run the application's test suite
        stage("Test") {
            steps {
                // Change into the cloned repository directory
                dir("simple-java-maven-app") {
                    sh "mvn test"
                }
            }
        }
    }
}

```

Also, add the code above into `script` section in jenkins pipeline and then click on `save`:

![alt text](image-12.png)

## Install Stage View plugin

- Open the Jenkins dashboard
- Go to Manage Jenkins
- Select Plugins
- Open the Available plugins tab
- Search for Pipeline: `Stage View`
- Tick the plugin



Click Install (or Install without restart).

## Build the pipeline

Click on save and then `Build Now`

![alt text](image-15.png)

## Console and Replay

Replay in Jenkins lets you rerun a Pipeline build with temporary changes to the Pipeline script without editing the Jenkinsfile in the source repository.

Purpose: Quickly test and debug Pipeline changes before committing them to Git.

![alt text](image-13.png)


## Activity 1

Fork this repo:

https://github.com/addamstj/simple-java-maven-app

On Jenkins, create new item called:

`GitHub Pipeline`

and select item type:

`Pipeline`

![alt text](image-14.png)

## GitHub Pipeline Settings 

On next page, in the `pipeline` section, 

Add the settings below:

![alt text](image-23.png)
![alt text](image-19.png)

## Setup Jenkins job to check for latest change and pull it in

Open the `GitHub Pipeline`, in the `general` tab, go to the `Triggers` section and type in the `schedule`:

```
H/2 * * * *
```

This is a cron schedule that tells Jenkins when to automatically run the pipeline.

```text
H/2   = every 2 minutes
*     = every hour
*     = every day of month
*     = every month
*     = every day of week
```

`*` means "every possible value"

Click on `save`, now the job runs every 2 minutes, starting at a Jenkins-chosen minute offset. It checks the Git repository for changes every 2 minutes. If changes are found, a build is triggered.

![alt text](image-18.png)



## Save and build

In Jenkins, save the settings, and then click on `Build Now`.


## Update jenkins file

Open forked folder in GitHub, navigate to `Jenkinsfile` and update the echo message on line 26.

![alt text](image-22.png)

## View the changes

![alt text](image-21.png)

# Multi-branch Pipelines

A Multibranch Pipeline in Jenkins automatically discovers and creates pipelines for each branch in a Git repository.

Instead of creating a separate Jenkins job for every branch, Jenkins:

- Detects new branches automatically
- Runs the branch's own Jenkinsfile
- Builds and tests each branch independently

## Create multi-branch pipeline

![alt text](image-16.png)

In branch sources section, add in the HTTPS link from the forked GitHub repo for the simple-javen-maven-app in the `Project Repository` section. 


![alt text](image-17.png)

## Change the Script Path

![alt text](image-24.png)

## Scan multibranch pipeline triggers  

In the `Scan multibranch pipeline triggers` option, select `Periodically if not otherwise run` and select the interval to `2 minutes`.

This setting tells Jenkins to scan the Git repository every 2 minutes for changes.

When the scan runs, Jenkins checks for:

New branches
Deleted branches
Changes to existing branches
New pull requests (if configured)

If Jenkins finds a new branch with a Jenkinsfile, it automatically creates a pipeline for it.

Important: This does not build the code every 2 minutes. It only checks for branch changes. Actual builds are triggered by branch updates, webhooks, or other build triggers.

![alt text](image-25.png)

Finally, click on `save`.

## Create new branch called newpipeline on repo

![alt text](image-26.png)

## New branch will appear in Jenkins Multi Branch

![alt text](image-27.png)

## Remove code

In `newpipeline` branch on GitHub, remove highlighted lines shown in the screenshot below.

Commit the change on GitHub.

![alt text](image-28.png)

## View change 

Once change has been commited, jenkins will identify this change.

![alt text](image-29.png)

## Replay feature in Jenkins  

It lets you rerun a pipeline build with temporary changes to the Jenkinsfile, without committing those changes to Git.

Common use case:

- A build fails
- You click Replay
- Edit the pipeline script directly in Jenkins
- Click Run
- Jenkins runs the modified pipeline
  
Important:

- Changes are not saved back to your GitHub repository
- Only affects that replayed build
- Useful for testing pipeline changes quickly

If you make a temporary change of your code in the replay feature and want to add this change permanently, you must go to GitHub or VS Code, add in the updated code and commit the changes. 

![alt text](image-30.png)

# Parameterised Pipelines 

A **parameterised pipeline** in Jenkins is a pipeline that asks for **user input values (parameters)** before it runs. These parameters can then be used inside the pipeline script.

**Common parameters:**

- **String**: text input
- **Choice**: dropdown list
- **Boolean**: true/false checkbox
- **Password**: hidden text input

**Simple purpose:** Run the same pipeline with different inputs without changing the Jenkinsfile.

For example:

- Build different Git branches
- Deploy to DEV/TEST/PROD
- Enable or disable certain stages with checkboxes

## Create new Jenkinsfile

Create a new directory:

`params\boolean`

In the new directory, add in the `Jenkinsfile` below:

```
// Define the Jenkins pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define input parameters for the pipeline
    parameters {
        // Create a Boolean (checkbox) parameter
        booleanParam(name: 'myBoolean', defaultValue: false, description: 'Enable the service.')
    }

    // Define the stages of the pipeline
    stages {

        // Create a stage named "Demo"
        stage("Demo") {

            // Steps to execute in this stage
            steps {
                // Print the value selected for the Boolean parameter
                echo "booleanParam is set to: ${params.myBoolean}"
            }
        }
    }
}
```
What the code above does?
- Jenkins displays a checkbox called myBoolean when you click `Build with Parameters`
- The checkbox is checked by default (false)
- When the pipeline runs, it enters the Demo stage
- It prints the value of the checkbox to the console log

## Create boolPipeline in Jenkins

Name it: `boolPipeline`

Item type: `Pipeline`

![alt text](image-31.png)

In the `Pipeline` section, paste the Jenkinsfile code that was added into `params\boolean` into `Script`:

![alt text](image-34.png)

Then click on `save`.

## Build the boolPipeline

In jenkins, click on `Build Now`, once the boolPipeline has been built, refresh the page, and now a new option shall appear, which is `Build with Parameters`.

![alt text](image-32.png)

Tick the checkbox next to `myBoolean` and then click on `build`:

![alt text](image-33.png)

Once built, hover your mouse over the second build, and click on `Logs`, you will then see that `booleanParam is set to: True`.

![alt text](image-35.png)

If you build it again with checkbox next to `myBoolean` being unticked, then you will then see that `booleanParam is set to: False`.

![alt text](image-36.png)

## String Parameter pipeline

How to get text as user input.

Create a new directory called `input` in `params`. 

In the new directory, add in the `Jenkinsfile` below:

```
// Define the Jenkins pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define input parameters for the pipeline
    parameters {
        // Create a String parameter
        string(name: 'deployEnv', defaultValue: "TEST", description: 'Which environment to deploy in?')
    }

    // Define the stages of the pipeline
    stages {

        // Create a stage named "Demo"
        stage("Demo") {

            // Steps to execute in this stage
            steps {
                // Print the value selected for the String parameter
                echo "string is set to: ${params.deployEnv}"
            }
        }
    }
}
```

## Create the stringPipeline in Jenkins

Name it: `stringPipeline`

Item type: `Pipeline`


![alt text](image-37.png)


In the `Pipeline` section, paste the Jenkinsfile code that was added into `params\input` into `Script`:

![alt text](image-38.png)

Then click on `save`.


## Build the stringPipeline

In jenkins, click on `Build Now`, once the boolPipeline has been built, refresh the page, and now a new option shall appear, which is `Build with Parameters`.


![alt text](image-40.png)

Change the environment to `PROD`:

![alt text](image-39.png)

Then click on `Build`.

Once the stringPipeline been built, you will now see that:

`string is set to: PROD`

This is great for setting a custom variable, or something we need to type in such as a build number or Git commit, or even a branch that we want to use.


![alt text](image-41.png)

## Check which parameters were used

To check which parameters were used for a specific build. Click on the build, and then `parameters`.

![alt text](image-42.png)

## Dropdown selection parameters

Create a new directory called choice in `params`.

In the new directory, add in the Jenkinsfile below:

```
// Define the Jenkins pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define input parameters for the pipeline
    parameters {
        // Create a choice parameter
        choice(name: 'deployEnv', choices: ["TEST", "DEV", "QA", "PRE-PROD", "PROD"], description: 'Which environment to deploy in?')
    }

    // Define the stages of the pipeline
    stages {

        // Create a stage named "Demo"
        stage("Demo") {

            // Steps to execute in this stage
            steps {
                // Print the value selected for the choice parameter
                echo "Choice is set to: ${params.deployEnv}"
            }
        }
    }
}
```

## Create choicePipeline

![alt text](image-43.png)

## Add in Jenkinsfile

![alt text](image-44.png)

Click on `save`.

## Build the choicePipeline

In jenkins, click on `Build Now`, once the boolPipeline has been built, refresh the page, and now a new option shall appear, which is `Build with Parameters`.

A dropdown list now appears, select `PROD` and then click on `Build`.

![alt text](image-45.png)

## Check outcome of build

In the latest build, the log now says `Choice is set to: PROD`.

In the first build, the log states `Choice is set to: TEST`, this is because the deault value is the first item in the array in the Jenkinsfile.

![alt text](image-46.png)

# New pipeline - challenge 3

This pipeline demonstrates parameterized builds in Jenkins. Before the build starts, the user enters a deployment name, selects an Availability Zone from a dropdown, and chooses whether to confirm the deployment. Jenkins stores these values as parameters.

The pipeline then runs a single Deploy stage, where it reads the parameter values and prints them to the console using echo. In a real pipeline, these parameter values would typically be used to control deployment behaviour rather than just being displayed.

## Create a new pipeline called challenge3

Create a Jenkinsfile in a new directory called `challenge3`. 

In the new directory, add in the `Jenkinsfile` below:

```
pipeline {
    // Run on any available Jenkins agent
    agent any

    parameters {
        // Text input field
        string(defaultValue: "", description: "Deployment Name?", name: "deploymentName")

        // Dropdown menu with availability zone options
        choice(choices: ["EU-WEST-2A", "EU-WEST-2B", "EU-WEST-2C"], description: "Which AZ to deploy in?", name: "azDeploy")

        // Checkbox to confirm deployment
        booleanParam(defaultValue: false, description: "CONFIRM DEPLOYMENT?", name: "confirmDeploy")
    }

    stages {
        stage("Deploy"){
            steps {
                // Display entered deployment name
                echo "String set to ${deploymentName} \n"

                // Display selected availability zone
                echo "Choice set to ${azDeploy} \n"

                // Display deployment confirmation status
                echo "Boolean set to ${confirmDeploy} \n"
            }
        }
    }
}
```
## Create new pipeline

Name it: `challenge3`

Item type: `Pipeline`


![alt text](image-47.png)


In the `Pipeline` section, paste the Jenkinsfile code that was added into the new `challenge3` directory into `Script`:

![alt text](image-50.png)


Click on `Save` and then `Build Now`

## Run the challenge3 pipeline

When you first click on `Build Now`, an error shall most likely appear, this is because due to the empty string. 

![alt text](image-48.png)

Refresh the screen, then click on `Build with Parameters`, add in the options below:

Deployment name: `challenge3`

azDeply: `EU-WEST-2B`

confirmDeploy = `selected`

![alt text](image-49.png)

Click on `Build`.

## View challenge3 pipeline build result

Hover over the latest build and click on `Logs`. 

![alt text](image-51.png)

## The three logs below will appear

### String set to challenge3

![alt text](image-52.png)
---
### Choice set to EU-WEST-2B

![alt text](image-53.png)
---

### Boolean set to true
![alt text](image-54.png)
---

# Variables

This Jenkinsfile creates three environment variables (myString, myNumber, and myBool) and runs a stage called Demo that prints their values to the Jenkins build console.

Variables let you store values and reuse them later instead of hardcoding them multiple times.

Create a Jenkinsfile in a new directory called `variables`. 

In the new directory, add in the `Jenkinsfile` below:

```
// Define the Jenkins Declarative Pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent/node
    agent any

    // Define environment variables available throughout the pipeline
    environment {

        // String variable
        myString = "Hello World"

        // Number stored as a string in environment variables
        myNumber = "10"

        // Boolean value stored as a string in environment variables
        myBool = "true"
    }

    stages {

        // Demo stage to display variable values
        stage("Demo") {

            steps {

                // Print the value of myString
                echo "myString: ${myString}"

                // Print the value of myNumber
                echo "myNumber: ${myNumber}"

                // Print the value of myBool
                echo "myBool: ${myBool}"
            }
        }
    }
}
```

# Create variablesPipeline

Name it: `variablePipeline`

Item type: `Pipeline`


![alt text](image-55.png)


In the `Pipeline` section, paste the Jenkinsfile code that was added into the new `variables` directory into `Script`:

![alt text](image-56.png)


Click on `Save` and then `Build Now`

## View variablePipeline build result

Hover over the latest build and click on `Logs`. 



## The three logs below will appear

### myString set to Hello World
![alt text](image-57.png)
---

### myNumber set to 10
![alt text](image-58.png)
---

### myBool set to true
![alt text](image-59.png)
---

# Jenkins specific environment variables

Instead of us defining a variable, it's automatically available. 

https://www.jenkins.io/doc/book/pipeline/jenkinsfile/

## Create envPipeline

Name it: `envPipeline`

Item type: `Pipeline`


![alt text](image-60.png)

In the `Pipeline` section, paste the Jenkinsfile code below:

```
// Define the Jenkins pipeline
pipeline {

    // Run on any available Jenkins agent/node
    agent any

    stages {

        // Stage that demonstrates using a Jenkins environment variable
        stage('Example') {

            steps {

                // Print the current Jenkins build number to the console
                // BUILD_NUMBER is automatically provided by Jenkins
                echo "Build number: ${env.BUILD_NUMBER}"
            }
        }
    }
}
```

This pipeline runs a stage called Example and prints the current Jenkins build number to the console.

env.BUILD_NUMBER is a built-in Jenkins environment variable that automatically contains the number of the current build.

Purpose: Identify which build is running, useful for logging, debugging, versioning, and naming build artifacts.

![alt text](image-61.png)

Click on `Save`.


## Build the envPipeline

Click on `Build Now` a few times, then check the log for each build, you will see an auto increment in the build number.



![alt text](image-62.png)

### Log 1, 2 and 7 outputs

![alt text](image-63.png)
![alt text](image-64.png)
![alt text](image-65.png)

# Groovy

https://groovy-lang.org/syntax.html

The link above covers the syntax of the Groovy programming language, this is used in a Jenkinsfile. Groovy helps with complex pipeline requirements. 

# Jenkins Credentials

https://www.jenkins.io/doc/book/using/using-credentials/

## Jenkins Credentials

Credentials are secure secrets stored in Jenkins and used by pipelines to authenticate with external systems.

Examples:
- GitHub Personal Access Token
- Username and Password
- SSH Keys
- Certificates
- API Tokens

Why use credentials?
- Avoid hardcoding secrets in Jenkinsfiles
- Improve security
- Centralise secret management

Credentials are referenced in pipelines using a credential ID.

# Multiple Jenkinsfile

## Run a specific Jenkinsfile in a GitHub repo that has multiple Jenkinsfiles

## Create test jenkinsfile

Name it: `test jenkinsfile`

Item type: `Pipeline`

![alt text](image-66.png)

## Configure the test jenkinsfile

Definition: `Pipeline script from SCM`

SCM: `Git`

Repo URL: `Copy HTTPS from forked simple-java-maven-app github repo`

Branch: `/*master`

Script Path: `test.jenkinsfile`

![alt text](image-67.png)
![alt text](image-68.png)

Click `Save` and then `Build Now`.

![alt text](image-69.png)

The Jenkinsfile has been built successfully. 

# If Statement Pipeline

Create a new directory called `launch` in `params`.

In the new directory, add in the Jenkinsfile below:



```
// Define the Jenkins pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define input parameters for the pipeline
    parameters {
        // Create a Boolean (checkbox) parameter
        booleanParam(name: 'myBoolean', defaultValue: false, description: 'Enable the service.')
    }

    // Define the stages of the pipeline
    stages {

        // Create a stage named "Demo"
        stage("Demo") {

            // Steps to execute in this stage
            steps {
                // Use Groovy scripting logic
                script{

                    // Check if the checkbox is NOT selected
                    if(params.myBoolean == false){

                        // Mark the build as successful
                        currentBuild.result = "SUCCESS"

                        // Stop the pipeline and exit the stage
                        return
                    }
                    else {
                       
                        // If the checkbox is selected
                        // print a message to the Jenkins console  
                        echo "booleanParam is set to: TRUE"
                    }
                }           
            }
        }
    }
}
```

### What this Jenkinsfile does

- Creates a checkbox parameter called `myBoolean`
- Uses an `if` statement to check whether the checkbox is selected
- If `false` (unchecked), the pipeline stops successfully
- If `true` (checked), it prints: `booleanParam is set to: TRUE`

## Create If Statement Pipeline


Name it: `If Statement`

Item type: `Pipeline`

![alt text](image-70.png)

## Add in script

In the Pipeline section, paste the Jenkinsfile code that was added into the new `launch` directory into Script:


![alt text](image-71.png)

Click `Save` and then `Build Now`. Once the boolPipeline has been built, refresh the page, and now a new option shall appear, which is `Build with Parameters`.

![alt text](image-72.png)

A tick box next to `myBoolean` appears. Run the Build twice, once with the tick box checked and once with it unchecked.

Once you have run the builds, check the `Logs`, you will see that `booleanParam is set to: True` when the tick box was checked, nothing will appear in the log if the tick box was unchecked.

![alt text](image-74.png)

![alt text](image-73.png)


# Functions


Create new directory called `func` and add in it the Jenkinsfile below.


```
// Define the Jenkins pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define the stages of the pipeline
    stages {

        // Create a stage named "Demo"
        stage("Demo") {

            // Steps to execute in this stage
            steps {

                // Call the custom function and pass a string argument
                myFunc("Hello from the demo stage!")
            }
        }
    }
}

// Define a custom Groovy function
def myFunc(String myText) {

    // Print the value of the parameter to the Jenkins console
    echo "myText is set to: ${myText}"
}
```
### What this Jenkinsfile does

- Creates a pipeline with one stage called **Demo**
- Calls a custom function named `myFunc()`
- Passes a text string to the function
- The function prints the text to the Jenkins console output


## Create myFunc Pipeline

Name it: `myFunc`

Item type: `Pipeline`

![alt text](image-75.png)

In the `Pipeline` section, paste the Jenkinsfile code that was added into `func` into `Script`:

![alt text](image-76.png)

Click on save and then `Build Now`

Once built, open `Logs` to view the output of the function.

![alt text](image-77.png)


# Building a job from a job

### Why trigger one Jenkins job from another?

- **Reuse pipelines** instead of duplicating code
- **Split responsibilities** (e.g., one job builds, another deploys)
- **Create pipeline chains** where one job runs after another
- **Keep Jenkinsfiles smaller and easier to maintain**
- Build Job - Test Job - Deploy Job 

In Jenkins, update `My Pipeline` with the code below:

```
// Create stage called Build Remote
        stage("Build Remote") {
            steps {
                // Run another Jenkins job named boolPipeline
                build 'boolPipeline'
            }
        }
    }
```

![alt text](image-78.png)

### What this stage does

- Creates a stage called **Build Remote**.
- Uses the `build` command to run another Jenkins job named `boolPipeline`.
- This allows one pipeline to trigger and execute another pipeline/job.

## Check the Build Remote log

![alt text](image-79.png)

Click on `boolPipeline #4` in the Stage Log, then click on `Console Output`.

You will see that: `booleanParam is set to: false`.

![alt text](image-80.png)

## Set booleanParam to: true

## Pass parameters between jobs

Update `My Pipeline` with the code below:

```
build job: 'boolPipeline', parameters: [[$class: 'BooleanParameterValue', name: 'myBoolean', value: true]]
```
### What this code does

- Triggers and runs the Jenkins job **`boolPipeline`**.
- Passes a Boolean parameter called **`myBoolean`** to that job.
- Sets **`myBoolean`** to **`true`** before the job starts.
- Allows the parent pipeline to control the behaviour of the triggered job.


![alt text](image-82.png)

Click `Save` and then `Build Now`.

Click on `Logs` in the `Build Remote` section.

Click on `boolPipeline #5` in the Stage Log, then click on `Console Output`.

![alt text](image-81.png)

You will now see below that: `booleanParam is set to: true `

![alt text](image-83.png)

We have now successfully passed a paramater to another job.