pipeline {

    agent any

    environment {
        IMAGE_NAME = "helloworld"
        CONTAINER_NAME = "helloworld"
        APP_SERVER = "ubuntu@172.31.9.15"
        SSH_KEY = "/var/lib/jenkins/.ssh/app-deploy-key"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t helloworld:latest .
                '''
            }
        }

        stage('Save Docker Image') {
            steps {
                sh '''
                    docker save helloworld:latest -o helloworld.tar
                '''
            }
        }

        stage('Transfer Image') {
            steps {
                sh '''
                    scp -i ${SSH_KEY} helloworld.tar ${APP_SERVER}:/home/ubuntu/
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    ssh -i ${SSH_KEY} ${APP_SERVER} "
                        sudo docker load -i /home/ubuntu/helloworld.tar &&
                        sudo docker rm -f helloworld || true
                    "

                    ssh -i ${SSH_KEY} ${APP_SERVER} "
                        sudo docker run -d \
                        --name helloworld \
                        -p 8081:80 \
                        --restart unless-stopped \
                        helloworld:latest
                    "
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    ssh -i ${SSH_KEY} ${APP_SERVER} \
                    "curl -f http://localhost:8081"
                '''
            }
        }
    }
}
