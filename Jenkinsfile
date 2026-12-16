pipeline {
    agent any

    environment {
        IMAGE_NAME = 'alumni-portal'
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        KUBECONFIG_CREDENTIALS = 'alumni-kubeconfig'
        DJANGO_SECRET_CREDENTIAL = 'alumni-django-secret-key'
        POSTGRES_PASSWORD_CREDENTIAL = 'alumni-postgres-password'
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
                    docker run --rm -v "$PWD:/app" -w /app python:3.12-slim                       sh -c "pip install -q -r requirements.txt && python manage.py check"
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

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(credentialsId: "${KUBECONFIG_CREDENTIALS}", variable: 'KUBECONFIG'),
                    string(credentialsId: "${DJANGO_SECRET_CREDENTIAL}", variable: 'DJANGO_SECRET_KEY'),
                    string(credentialsId: "${POSTGRES_PASSWORD_CREDENTIAL}", variable: 'POSTGRES_PASSWORD')
                ]) {
                    withCredentials([usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIALS}",
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )]) {
                        sh '''
                            export KUBECONFIG="$KUBECONFIG"
                            kubectl apply -f k8s/namespace.yaml
                            kubectl apply -f k8s/configmap.yaml

                            kubectl create secret generic alumni-secrets -n alumni \
                                --from-literal=DJANGO_SECRET_KEY="$DJANGO_SECRET_KEY" \
                                --from-literal=POSTGRES_PASSWORD="$POSTGRES_PASSWORD" \
                                --dry-run=client -o yaml | kubectl apply -f -

                            kubectl apply -f k8s/postgres-pvc.yaml
                            kubectl apply -f k8s/postgres-deployment.yaml
                            kubectl apply -f k8s/postgres-service.yaml
                            kubectl rollout status deployment/postgres -n alumni --timeout=180s

                            sed -e "s|DOCKERHUB_USERNAME|$DOCKERHUB_USER|g" \
                                -e "s|:latest|:${BUILD_NUMBER}|g" \
                                k8s/deployment.yaml | kubectl apply -f -
                            kubectl apply -f k8s/service.yaml
                            kubectl rollout status deployment/alumni-web -n alumni --timeout=180s
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
    }
}
