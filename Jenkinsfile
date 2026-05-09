pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/meghana-chamallamudi/devops-microservices-project.git'
            }
        }

        stage('Build User Service') {
            steps {
                bat 'docker build -t user-service ./user-service'
            }
        }

        stage('Build Product Service') {
            steps {
                bat 'docker build -t product-service ./product-service'
            }
        }

        stage('Verify') {
            steps {
                bat 'docker images'
            }
        }
    }
}