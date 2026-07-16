pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'my_nat:v1'
        CONTAINER_NAME = 'nat_web'
        PORT = '8081'
    }
    stages {
        stage ("Checkout Source") {
            steps {
                // Pulls your index.html and Dockerfile from Git
                checkout scm
            }
        }

        stage ("Build Docker Image") {
            steps {
                script {
                    sh "docker build -t ${IMAGE_NAME} ."
                }
            }
        }
        
        stage ("Deploy Container") {
            steps {
                script {
                    // 1. Stop and remove the old containers, if it exists
                    sh "docker stop ${CONTAINER_NAME} || true"
                    sh "docker rm ${CONTAINER_NAME} || true"

                    // 2. Start the new container   
                    sh "docker run -d --name ${CONTAINER_NAME} -p ${PORT}:80 ${IMAGE_NAME}"
                 }
             }
         }
    }
    
    post {
        success {
            echo "The container is running with the custom image"
        }
        failure {
            echo "This container is failed"
        }
    }
}    
