pipeline {
    agent any

    environment {
        PATH = "C:/Users/Jayalakshmi/AppData/Local/Programs/DockerDesktop/resources/bin"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Docker Check') {
            steps {
                bat 'which docker'
                bat 'docker --version'
                bat 'docker ps'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t student-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f student-demo || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5001:5000 --name student-demo student-app'
            }
        }

        stage('Success') {
            steps {
                echo 'Application deployed successfully!'
            }
        }
    }
}