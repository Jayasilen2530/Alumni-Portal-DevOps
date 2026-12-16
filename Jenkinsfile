
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'alumni-portal'
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        DEPLOY_DIR = '/home/ubuntu/Alumni-Portal-DevOps'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python validation') {
            steps {
                sh '''
                    python3 -m compileall -q accounts jobs alumni_portal_config
                    docker run --rm -v "$PWD:/app" -w /app python:3.12-slim \
                      sh -c "pip install -q -r requirements.txt && python manage.py check"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS}",
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin

                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} "$DOCKERHUB_USER/${IMAGE_NAME}:${BUILD_NUMBER}"
                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} "$DOCKERHUB_USER/${IMAGE_NAME}:latest"

                        docker push "$DOCKERHUB_USER/${IMAGE_NAME}:${BUILD_NUMBER}"
                        docker push "$DOCKERHUB_USER/${IMAGE_NAME}:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy using Docker Compose') {
            steps {
                sh '''
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:local

                    docker compose \
                      --project-directory "$DEPLOY_DIR" \
                      --env-file "$DEPLOY_DIR/.env" \
                      -f "$DEPLOY_DIR/docker-compose.yml" \
                      up -d --no-deps --no-build web

                    echo "Waiting for Django application to become ready..."

                    for attempt in $(seq 1 30); do
                        if curl -4 -fsS --max-time 5 http://localhost:8000/ -o /dev/null; then
                            echo "Django application is healthy!"
                            exit 0
                        fi

                        echo "Attempt $attempt: application not ready. Waiting 5 seconds..."
                        sleep 5
                    done

                    echo "Application failed to become healthy."
                    docker logs --tail 50 alumni-web
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
    }
}

