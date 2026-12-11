
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/yv16819-pixel/practical14-jenkins-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t practical14-nginx:latest .'
            }
        }

        stage('Deploy with Nginx') {
            steps {
                sh '''
                    docker rm -f practical14-nginx || true

                    docker run -d \
                      --name practical14-nginx \
                      --restart unless-stopped \
                      -p 80:80 \
                      practical14-nginx:latest
                '''
            }
        }
    }
}
