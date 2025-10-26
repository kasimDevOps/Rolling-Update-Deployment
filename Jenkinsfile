pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        GITHUB_CREDENTIALS = credentials('github-creds')
        APP_NAME = "myapp"
        DOCKER_REPO = "myrepo"
        GIT_REPO = "https://github.com/kasimDevOps/rolling-update-deployment.git"
        BRANCH = "main"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${BRANCH}", credentialsId: 'github-creds', url: "${GIT_REPO}"
            }
        }

        stage('Build Docker Images') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    sh """
                        docker build -t ${DOCKER_REPO}/frontend:latest ./frontend
                        docker build -t ${DOCKER_REPO}/backend:latest ./backend
                    """
                }
            }
        }

        stage('Push Docker Images') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    sh """
                        echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin
                        docker push ${DOCKER_REPO}/frontend:latest
                        docker push ${DOCKER_REPO}/backend:latest
                    """
                }
            }
        }

        stage('Deploy Rolling Update') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    sh """
                        kubectl apply -f k8s/deployment.yaml
                        kubectl apply -f k8s/service.yaml
                        kubectl rollout status deployment/${APP_NAME}
                    """
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -f http://<your-loadbalancer-dns>/ || exit 1'
            }
        }
    }

    post {
        failure {
            echo "Rolling update deployment failed!"
        }
    }
}
