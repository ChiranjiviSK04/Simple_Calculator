
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_REPO = 'chiranjivisk04/simple-calculator'
        DOCKER_PATH = '/Users/chiranjivis/.docker/bin'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project layout rules...'
                sh 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and running automated tests...'
                sh 'mvn clean package'
            }
            post {
                always {
                    echo 'Publishing Unit Test results...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Verification') {
            steps {
                withEnv(["PATH+DOCKER=${env.DOCKER_PATH}"]) {
                    echo 'Checking Docker installation...'
                    sh 'which docker'
                    sh 'docker --version'
                    sh 'docker info'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                withEnv(["PATH+DOCKER=${env.DOCKER_PATH}"]) {
                    echo 'Building Docker Image...'
                    sh 'docker build -t $DOCKER_REPO:$BUILD_NUMBER .'
                }
            }
        }

        stage('Docker Image Tag') {
            steps {
                withEnv(["PATH+DOCKER=${env.DOCKER_PATH}"]) {
                    echo 'Tagging Docker Image...'
                    sh 'docker tag $DOCKER_REPO:$BUILD_NUMBER $DOCKER_REPO:latest'
                }
            }
        }

        stage('Docker Hub Credential Verification') {
            steps {
                withEnv(["PATH+DOCKER=${env.DOCKER_PATH}"]) {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-credentials',
                            usernameVariable: 'DOCKER_USERNAME',
                            passwordVariable: 'DOCKER_PASSWORD'
                        )
                    ]) {
                        sh '''
                            set +x
                            echo "Checking Docker Hub credentials..."
                            echo "$DOCKER_PASSWORD" | docker login \
                                --username "$DOCKER_USERNAME" \
                                --password-stdin
                            echo "Docker authentication successful!"
                            docker logout
                        '''
                    }
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withEnv(["PATH+DOCKER=${env.DOCKER_PATH}"]) {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-credentials',
                            usernameVariable: 'DOCKER_USERNAME',
                            passwordVariable: 'DOCKER_PASSWORD'
                        )
                    ]) {
                        sh '''
                            set +x

                            echo "Logging in to Docker Hub..."

                            echo "$DOCKER_PASSWORD" | docker login \
                                --username "$DOCKER_USERNAME" \
                                --password-stdin

                            echo "Pushing build-number image..."
                            docker push "$DOCKER_REPO:$BUILD_NUMBER"

                            echo "Pushing latest image..."
                            docker push "$DOCKER_REPO:latest"

                            echo "Both images pushed successfully!"

                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build, testing and Docker Hub publishing completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
