pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'jeevancloud/habitapp'
        GITOPS_PATH = 'helm/habitapp/values.yaml'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.SKIP_BUILD = sh(
                        script: '''
                            CHANGED_FILES=$(git diff-tree \
                                --no-commit-id --name-only -r HEAD)

                            if [ -n "$CHANGED_FILES" ] && \
                               ! echo "$CHANGED_FILES" | grep -qv '^helm/habitapp/'; then
                                echo true
                            else
                                echo false
                            fi
                        ''',
                        returnStdout: true
                    ).trim()
                }

                echo "Skip application build: ${env.SKIP_BUILD}"
            }
        }

        stage('Maven Build and Test') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                sh 'mvn clean verify'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.projectKey=habit-tracker \
                        -Dsonar.host.url=$SONAR_HOST_URL \
                        -Dsonar.login=$SONAR_AUTH_TOKEN
                    '''
                }
            }
        }

        stage('Quality Gate') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }

                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                    -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Docker Hub Push') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "$DOCKERHUB_TOKEN" | docker login \
                        -u "$DOCKERHUB_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Update Helm Image Tag') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'github-habitapp-ssh',
                        keyFileVariable: 'SSH_KEY'
                    )
                ]) {
                    sh '''
                        set -eu

                        export GIT_SSH_COMMAND="ssh -i $SSH_KEY -o StrictHostKeyChecking=accept-new"

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        sed -i "s/^  tag: .*/  tag: ${IMAGE_TAG}/" \
                        "$GITOPS_PATH"

                        git add "$GITOPS_PATH"

                        if git diff --cached --quiet; then
                            echo "No Helm changes to commit."
                        else
                            git commit -m "Update HabitApp image to ${IMAGE_TAG}"
                            git push origin HEAD:main
                        fi
                    '''
                }
            }
        }
    }
}
