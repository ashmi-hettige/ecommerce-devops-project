// Jenkinsfile: CI/CD pipeline for the Scalable E-Commerce Inventory API
// Declarative pipeline (Groovy). Runs on Jenkins for Windows, so commands use `bat`.
// Stages: check tools -> test the 3 backend services -> build 4 Docker images -> push to Docker Hub

// Groovy list of the backend services (used by several stages)
def SERVICES = ['auth-service', 'inventory-service', 'order-service']

pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'ashmihettige'
        IMAGE_PREFIX   = 'ecommerce'
        TAG            = "${env.BUILD_NUMBER}"
    }

    triggers {
        // Jenkins runs on localhost, so GitHub cannot call it (no webhook).
        // Instead Jenkins checks GitHub for new commits about every 5 minutes.
        pollSCM('H/5 * * * *')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))   // keep only the last 10 builds
    }

    stages {
        stage('Check tools') {
            steps {
                bat 'git --version'
                bat 'docker version'
            }
        }

        stage('Test backend') {
            steps {
                script {
                    // Run each service's pytest suite inside a clean Python container,
                    // so the Jenkins machine needs only Docker, not Python.
                    for (svc in SERVICES) {
                        echo "Running tests for ${svc}"
                        bat "docker run --rm -v \"${WORKSPACE}\\backend\\${svc}:/app\" -w /app python:3.12-slim sh -c \"pip install -q -r requirements-dev.txt && pytest -q\""
                    }
                }
            }
        }

        stage('Build images') {
            steps {
                script {
                    for (svc in SERVICES) {
                        def image = "${DOCKERHUB_USER}/${IMAGE_PREFIX}-${svc}"
                        bat "docker build -t ${image}:${TAG} -t ${image}:latest backend\\${svc}"
                    }
                    def frontend = "${DOCKERHUB_USER}/${IMAGE_PREFIX}-frontend"
                    bat "docker build -t ${frontend}:${TAG} -t ${frontend}:latest frontend"
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // 'dockerhub' is the ID of the credential saved in Jenkins (username + access token)
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    // no space before | so the token is sent exactly
                    bat 'echo %DH_PASS%| docker login -u %DH_USER% --password-stdin'
                }
                script {
                    for (name in SERVICES + ['frontend']) {
                        def image = "${DOCKERHUB_USER}/${IMAGE_PREFIX}-${name}"
                        bat "docker push ${image}:${TAG}"
                        bat "docker push ${image}:latest"
                    }
                }
            }
        }
    }

    post {
        always {
            bat 'docker logout'
            bat 'docker image prune -f'   // remove dangling images to save disk space
        }
        success {
            echo "Build ${TAG} passed: images pushed to Docker Hub."
        }
        failure {
            echo 'Pipeline failed: open the red stage to see why. Nothing broken was pushed.'
        }
    }
}
