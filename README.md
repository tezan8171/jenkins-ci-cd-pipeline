# Jenkins CI/CD Pipeline

## **Ask**
Create a simple Jenkins pipeline for CI/CD.

---

## **Objective**
Setup a basic Jenkins pipeline to automate the process of building and deploying an application.

---

## **Tools Used**
- **Jenkins** – For automation and pipeline orchestration.
- **Docker** – To build and run the application container.

---

## **Deliverables**
A Jenkins Pipeline file (`Jenkinsfile`) to build and deploy the application.

---

## **Project Structure**

├── app.js # Node.js or Python application file
├── Dockerfile # Docker image build file
├── README.md # Documentation
└── Jenkinsfile # Jenkins Pipeline


---

## **Steps to Run Locally**

1. **Clone the Repository**
   ```bash
   git clone <your-repo-url>
   cd jenkins-ci-cd-demo

Build Docker Image
docker build -t my-app .

Run the Container
docker run -d -p 3000:3000 my-app

Access the App
http://localhost:3000


Jenkins Pipeline
This pipeline will:

Pull the source code from GitHub.

Build a Docker image.

Run the container.


Author
Created for CI/CD automation using Jenkins and Docker.


---

## **Jenkinsfile**
```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: '<your-repo-url>'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t my-app .'
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    sh '''
                        docker stop my-app || true
                        docker rm my-app || true
                        docker run -d --name my-app -p 3000:3000 my-app
                    '''
                }
            }
        }
    }
}
