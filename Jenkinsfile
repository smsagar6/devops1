pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/username/hello-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t hello-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker service create --name hello-service hello-app || true'
            }
        }
    }
}
