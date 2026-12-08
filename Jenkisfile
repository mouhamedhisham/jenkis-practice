pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Run script') {
            steps {
                sh '''
                chmod +x hello.sh
                ./hello.sh
                '''
            }
        }
        stage('Build image') {
            steps {
                sh 'docker build -t hello-flask:${BUILD_NUMBER} .'
            }
        }
        stage('Run container') {
            steps {
                sh '''
                docker run -d --name hello-flask -p 5000:5000 hello-flask:${BUILD_NUMBER}
                '''
            }
        }
    }
}