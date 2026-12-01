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

![alt text](image-16.png)
![alt text](image-19.png)

## Build the GitHub Pipeline

Click on `Build Now`

![alt text](image-17.png)

## Setup Jenkins job to check for latest change and pull it in

Open the `GitHub Pipeline`, in the `general` tab, go to the `Triggers` section and type in the `schedule`:

```
H/2 * * * *
```

This is a cron schedule that tells Jenkins when to automatically run the pipeline.

![alt text](image-18.png)

