pipeline {
    agent any

    environment {
        DOCKER_HUB_CREDENTIALS = credentials('dockerhub-credentials')
        IMAGE_NAME = 'ndongis/deployment_cd'
        IMAGE_TAG = 'latest'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📥 Clonage du code source...'
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo '🔍 Analyse SonarQube...'
                withSonarQubeEnv('sonarqube') {
                    sh """
                    sonar-scanner \
                    -Dsonar.projectKey=deployment_cd \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=http://host.docker.internal:9000 \
                    -Dsonar.login=$SONAR_AUTH_TOKEN
                    """
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🐳 Construction de l’image Docker...'
                sh """
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo '📤 Envoi de l’image vers Docker Hub...'
                sh """
                echo ${DOCKER_HUB_CREDENTIALS_PSW} | docker login -u ${DOCKER_HUB_CREDENTIALS_USR} --password-stdin
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                docker logout
                """
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                echo '🚀 Déploiement avec Docker Compose...'
                sh """
                docker pull ${IMAGE_NAME}:${IMAGE_TAG}
                docker compose down || true
                docker compose up -d
                """
            }
        }
    }

    post {
        success {
            echo '✅ Déploiement réussi'
        }
        failure {
            echo '❌ Le pipeline a échoué'
        }
    }
}
