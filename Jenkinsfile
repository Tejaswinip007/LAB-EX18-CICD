pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat 'python -m pytest'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t lab-ex18-app .'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker stop lab-ex18-deployed || exit 0'
                bat 'docker rm lab-ex18-deployed || exit 0'
                bat 'docker run -d -p 5000:5000 --name lab-ex18-deployed lab-ex18-app'
            }
        }
    }
}