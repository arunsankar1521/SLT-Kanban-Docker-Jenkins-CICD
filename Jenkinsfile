pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'arunsankarr/slt-kanban'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
        CONTAINER_NAME = 'slt-kanban-container'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/arunsankar1521/SLT-Kanban-Docker-Jenkins-CICD.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                    -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set -e
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                sh '''
                    set -e

                    IMAGE="${DOCKER_IMAGE}:${BUILD_NUMBER}"
                    BACKUP="${CONTAINER_NAME}-backup-${BUILD_NUMBER}"

                    echo "Pulling new Docker image..."
                    docker pull "$IMAGE"

                    echo "Backing up existing container..."

                    if docker inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker stop "$CONTAINER_NAME"
                        docker rename "$CONTAINER_NAME" "$BACKUP"
                    fi

                    echo "Starting new container..."

                    if ! docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        --memory=512m \
                        --cpus=1 \
                        -p 80:8080 \
                        "$IMAGE"; then

                        echo "Deployment failed. Restoring old container..."

                        if docker inspect "$BACKUP" >/dev/null 2>&1; then
                            docker rename "$BACKUP" "$CONTAINER_NAME"
                            docker start "$CONTAINER_NAME"
                        fi

                        exit 1
                    fi

                    echo "Checking application health..."

                    STATUS=""

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$CONTAINER_NAME" 2>/dev/null || true)

                        if [ "$STATUS" = "healthy" ]; then
                            break
                        fi

                        sleep 2
                    done

                    if [ "$STATUS" != "healthy" ]; then

                        echo "Health check failed!"
                        docker logs "$CONTAINER_NAME" || true
                        docker rm -f "$CONTAINER_NAME" || true

                        echo "Rolling back..."

                        if docker inspect "$BACKUP" >/dev/null 2>&1; then
                            docker rename "$BACKUP" "$CONTAINER_NAME"
                            docker start "$CONTAINER_NAME"
                        fi

                        exit 1
                    fi

                    echo "New application is healthy!"

                    if docker inspect "$BACKUP" >/dev/null 2>&1; then
                        docker rm -f "$BACKUP"
                    fi

                    echo "Deployment completed successfully!"
                '''
            }
        }
    }
}
