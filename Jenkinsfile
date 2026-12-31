pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'arunsankarr/slt-kanban'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
        DOCKER_NETWORK = 'slt-kanban-network'
        PROXY_CONTAINER = 'slt-kanban-proxy'
        PROXY_CONFIG = '/home/ubuntu/kanban-dashboard/nginx-proxy/default.conf'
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

        stage('Blue-Green Deployment') {
            steps {
                sh '''
                    set -eu

                    IMAGE="${DOCKER_IMAGE}:${BUILD_NUMBER}"

                    CURRENT=$(grep -o 'proxy_pass http://[^:]*' "$PROXY_CONFIG" | head -1)

                    if [ "$CURRENT" = "proxy_pass http://slt-kanban-green" ]; then
                        TARGET="blue"
                        OLD="green"
                    elif [ "$CURRENT" = "proxy_pass http://slt-kanban-blue" ]; then
                        TARGET="green"
                        OLD="blue"
                    else
                        echo "ERROR: Unknown active environment"
                        exit 1
                    fi

                    TARGET_CONTAINER="slt-kanban-${TARGET}"
                    OLD_CONTAINER="slt-kanban-${OLD}"

                    echo "Active: $OLD"
                    echo "Deploying new version to: $TARGET"

                    docker pull "$IMAGE"

                    docker rm -f "$TARGET_CONTAINER" 2>/dev/null || true

                    docker run -d \
                        --name "$TARGET_CONTAINER" \
                        --network "$DOCKER_NETWORK" \
                        --restart unless-stopped \
                        --memory=512m \
                        --cpus=1 \
                        "$IMAGE"

                    echo "Waiting for health check..."

                    STATUS=""

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$TARGET_CONTAINER" 2>/dev/null || true)

                        if [ "$STATUS" = "healthy" ]; then
                            break
                        fi

                        sleep 2
                    done

                    if [ "$STATUS" != "healthy" ]; then
                        echo "New container health check failed!"
                        docker logs "$TARGET_CONTAINER" || true
                        docker rm -f "$TARGET_CONTAINER" || true
                        exit 1
                    fi

                    echo "New container is healthy!"

                    cp "$PROXY_CONFIG" "${PROXY_CONFIG}.backup"

                    sed -i \
                        "s/slt-kanban-${OLD}:8080/slt-kanban-${TARGET}:8080/" \
                        "$PROXY_CONFIG"

                    if ! docker exec "$PROXY_CONTAINER" nginx -t; then
                        echo "Nginx configuration invalid. Rolling back..."
                        cp "${PROXY_CONFIG}.backup" "$PROXY_CONFIG"
                        exit 1
                    fi

                    if ! docker exec "$PROXY_CONTAINER" nginx -s reload; then
                        echo "Nginx reload failed. Rolling back..."
                        cp "${PROXY_CONFIG}.backup" "$PROXY_CONFIG"
                        docker exec "$PROXY_CONTAINER" nginx -s reload
                        exit 1
                    fi

                    echo "Traffic switched to $TARGET"

                    sleep 3

                    if ! curl -fsS http://localhost/ >/dev/null; then
                        echo "Application validation failed. Rolling back..."
                        cp "${PROXY_CONFIG}.backup" "$PROXY_CONFIG"
                        docker exec "$PROXY_CONTAINER" nginx -t
                        docker exec "$PROXY_CONTAINER" nginx -s reload
                        exit 1
                    fi

                    rm -f "${PROXY_CONFIG}.backup"

                    echo "Blue-Green deployment successful!"
                    echo "Active environment: $TARGET"
                    echo "Previous environment retained for rollback."
                '''
            }
        }
    }
}
