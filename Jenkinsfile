pipeline {

    agent any{
    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Pallavi2518/devt12.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React App') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t r1 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d --name react-app -p 3000:3000 r1 || true'
            }
          }

    }
}

