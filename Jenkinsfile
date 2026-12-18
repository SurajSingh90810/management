pipeline {
    agent any

    environment {
        IMAGE_NAME = "nodejs-image"
        CONTAINER_NAME = "nodejs-container"
        EMAIL = "singhsuraj90810@gmail.com"
        PORT = "3000"
    }

    stages {
        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/SurajSingh90810/management.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Run Docker Container') {
            steps {
                sh """
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p ${PORT}:${PORT} ${IMAGE_NAME}
                """
            }
        }

        stage('Send Email Notification') {
    steps {
        emailext(
            subject: "Nodejs App Deployed Successfully on EC2!",
            body: "Your Nodejs app is deployed!\nhttp://65.0.96.22:${PORT}/",
            to: "${EMAIL}"
        )
    }
}
    }

    
}