
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'tanmay0409/kanban-dashboard'
        CONTAINER_NAME = 'kanban-app'
        APP_PORT = '8080'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = "build-${env.BUILD_NUMBER}"
                    sh '''
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                        docker push "${IMAGE_NAME}:${IMAGE_TAG}"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy and Health Check') {
            steps {
                sh '''
                    set -eu

                    NEW_IMAGE="${IMAGE_NAME}:${IMAGE_TAG}"
                    OLD_IMAGE=$(docker inspect \
                        --format='{{.Config.Image}}' \
                        "${CONTAINER_NAME}" 2>/dev/null || true)

                    docker pull "$NEW_IMAGE"

                    # Start candidate on a temporary local port
                    docker rm -f kanban-app-test 2>/dev/null || true
                    docker run -d \
                        --name kanban-app-test \
                        -p 127.0.0.1:18080:8080 \
                        "$NEW_IMAGE"

                    # Validate candidate before replacing production
                    HEALTHY=0
                    for i in $(seq 1 30); do
                        if curl -fsS http://127.0.0.1:18080/ >/dev/null; then
                            HEALTHY=1
                            break
                        fi
                        sleep 2
                    done

                    if [ "$HEALTHY" -ne 1 ]; then
                        docker logs kanban-app-test
                        docker rm -f kanban-app-test
                        echo "Candidate health check failed"
                        exit 1
                    fi

                    docker rm -f kanban-app-test

                    # Replace the existing application
                    docker rm -f "${CONTAINER_NAME}" 2>/dev/null || true
                    docker run -d \
                        --name "${CONTAINER_NAME}" \
                        --memory=512m \
                        --cpus=1 \
                        -p "${APP_PORT}:8080" \
                        --restart unless-stopped \
                        "$NEW_IMAGE"

                    # Verify production deployment
                    HEALTHY=0
                    for i in $(seq 1 30); do
                        if curl -fsS http://127.0.0.1:${APP_PORT}/ >/dev/null; then
                            HEALTHY=1
                            break
                        fi
                        sleep 2
                    done

                    if [ "$HEALTHY" -ne 1 ]; then
                        docker logs "${CONTAINER_NAME}" || true
                        docker rm -f "${CONTAINER_NAME}" || true

                        # Restore the previous version
                        if [ -n "$OLD_IMAGE" ]; then
                            docker run -d \
                                --name "${CONTAINER_NAME}" \
                                --memory=512m \
                                --cpus=1 \
                                -p "${APP_PORT}:8080" \
                                --restart unless-stopped \
                                "$OLD_IMAGE"
                        fi

                        echo "Deployment failed; rollback attempted"
                        exit 1
                    fi

                    echo "Application deployed and healthy"
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check console logs and deployment status.'
        }
    }
}
