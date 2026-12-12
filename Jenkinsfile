pipeline {
    agent any

    environment {
        IMAGE_NAME = "puneetb364/nginx-cicd-demo"
        EC2_HOST   = "<YOUR_ELASTIC_IP>"
    }

    stages {
        stage('Checkout Main') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ec2-deploy-ssh']) {
                    sh 'ssh -o StrictHostKeyChecking=no deploy@${EC2_HOST} "/home/deploy/deploy.sh"'
                }
            }
        }
    }
}
