pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/teeshakhattar/technova-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t technova-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker stop technova-container || true'
                sh 'docker rm technova-container || true'
                sh 'docker run -d -p 3000:3000 --name technova-container technova-app'
            }
        }
    }
}
