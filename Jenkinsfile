pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Login Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
            }
        }

        stage('Pull images') {
            steps {
                sh 'docker compose pull'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --remove-orphans'
                sh 'docker compose ps'
            }
        }
    }

    post {
        always { cleanWs() }
        success {
            slackSend(
                channel: '#jenkins-builds',
                color: 'good',
                failOnError: false,
                message: "🚀 Infra déployée\n- Frontend : http://localhost:8081\n- Backend  : http://localhost:8082\n- DB       : postgres:15 (interne)"
            )
        }
        failure {
            slackSend(
                channel: '#jenkins-builds',
                color: 'danger',
                failOnError: false,
                message: "❌ Déploiement infra échoué : ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }
    }
}