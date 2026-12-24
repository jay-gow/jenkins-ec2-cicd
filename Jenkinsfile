pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t helloworld .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop helloworld || true
                docker rm helloworld || true
                docker run -d -p 8080:80 --name helloworld helloworld
                '''
            }
        }
    }
}
