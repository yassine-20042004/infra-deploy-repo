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

        stage('Download docker-compose') {
            steps {
                sh '''
                    if [ ! -x ./docker-compose ]; then
                        curl -SL https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-linux-x86_64 -o docker-compose
                        chmod +x docker-compose
                    fi
                    ./docker-compose version
                '''
            }
        }

        stage('Pull images') {
            steps {
                sh './docker-compose -f docker-compose.yml pull'
            }
        }

        stage('Deploy') {
            steps {
                sh './docker-compose -f docker-compose.yml up -d --remove-orphans'
                sh './docker-compose -f docker-compose.yml ps'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            slackSend(
                channel: '#jenkins-builds',
                color: 'good',
                failOnError: false,
                message: "🚀 Infra déployée\n- Frontend : http://localhost:8081\n- Backend  : http://localhost:8082\n- DB       : postgres:15"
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
