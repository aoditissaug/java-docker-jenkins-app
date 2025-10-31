pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t my-java-app:1.0 .' 
                    sh 'docker images'
                }
            }
        }
        
        stage('Run Docker Container') {
            steps {
                script {
                    sh 'docker rm -f my-java-container || true'
                    
                    sh 'docker run -d --name my-java-container my-java-app:1.0'
                    sh 'docker logs my-java-container'
                }
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished.'
        }
    }
}
