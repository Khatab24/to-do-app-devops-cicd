pipeline {
    agent any

    environment {
        REGISTRY   = 'localhost:8082'
        IMAGE_NAME = 'todo-app'
        IMAGE_TAG  = "1.0.${env.BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout Source Code') {
            steps {
                checkout scm
                echo "Image tag: ${env.IMAGE_TAG}"
            }
        }

        stage('2. Build Docker Image') {
            steps {
                sh 'docker build -t $REGISTRY/$IMAGE_NAME:$IMAGE_TAG app'
            }
        }

        stage('3. Push Image to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-credentials', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASSWORD')]) {
                    sh '''
                        echo "$NEXUS_PASSWORD" | docker login "$REGISTRY" -u "$NEXUS_USER" --password-stdin
                        docker push "$REGISTRY/$IMAGE_NAME:$IMAGE_TAG"
                    '''
                }
            }
        }

        stage('4. Deploy using Docker Compose') {
            steps {
                sh '''
                    IMAGE_TAG="$IMAGE_TAG" docker compose pull app
                    IMAGE_TAG="$IMAGE_TAG" docker compose up -d app
                '''
            }
        }

        stage('5. Verify Deployment') {
            steps {
                sh '''
                    for i in 1 2 3 4 5 6 7 8 9 10; do
                        if docker exec app node -e 'fetch("http://localhost:3000").then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))'; then
                            echo "Deployment verified"
                            exit 0
                        fi
                        sleep 3
                    done
                    echo "Deployment verification failed"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout "$REGISTRY" || true'
        }
    }
}
