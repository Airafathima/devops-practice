
pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t aira-devops-web:1.0 .'
            }
        }

        stage('Test Image') {
            steps {
                sh 'docker image inspect aira-devops-web:1.0'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f devops-web || true
                    docker run -d --name devops-web -p 8081:80 aira-devops-web:1.0
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh 'curl --fail http://localhost:8081'
            }
        }
    }
}

