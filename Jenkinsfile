
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"

        DOCKER = "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"

        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" --version'

                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }

        stage('5. Verify Docker Images') {
            steps {
                bat '"%DOCKER%" images'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Latest: ${REGISTRY}/${IMAGE_NAME}:latest"
        }

        failure {
            echo "Pipeline failed. Please check the Jenkins console output."
        }
    }
}
