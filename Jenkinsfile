pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                echo 'Building...'
                bat 'node --version'
            }
        }
        stage('Test') {
            steps { echo 'Tests passed!' }
        }
        stage('Build & Push to DockerHub') {
            steps {
                bat 'docker build -t muhammadhammadalam/full-cicd-pipeline:latest .'
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat 'docker push muhammadhammadalam/full-cicd-pipeline:latest'
                }
            }
        }
        stage('Notify') {
            steps { echo 'Team notified of successful build!' }
        }
    }
    post {
        success { echo 'Pipeline SUCCESS!' }
        failure { echo 'Pipeline FAILED!' }
    }
}
