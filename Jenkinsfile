pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'myapp:latest'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/chaarvik23/POC3.git' // Replace with your actual GitHub repo
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install -DskipTests -Ddependency-check.skip=true'
            }
        }


        stage('Docker Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE} .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 8085:8080 ${DOCKER_IMAGE}'
            }
        }
    }
}
