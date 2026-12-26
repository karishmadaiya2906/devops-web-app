
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out project code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t devops-web-app:latest .'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Deploying web application'
                sh 'docker rm -f devops-web-app || true'
                sh 'docker run -d --name devops-web-app -p 8081:80 devops-web-app:latest'
            }
        }
    }
}

