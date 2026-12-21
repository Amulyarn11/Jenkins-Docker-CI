pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "amulya-demo-app"
        PYTHON_PATH = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
        DOCKER_PATH = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat "\"${PYTHON_PATH}\" --version"
                bat "\"${PYTHON_PATH}\" app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "\"${DOCKER_PATH}\" --version"
                bat "\"${DOCKER_PATH}\" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "\"${DOCKER_PATH}\" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "\"${DOCKER_PATH}\" push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Amulya Docker Pipeline succeeded!"
        }

        failure {
            echo "Pipeline failed! Check Console Output."
        }
    }
}
