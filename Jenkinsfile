pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Maven Build and Test') {
            steps {
                sh 'mvn clean verify'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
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
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }

                sh '''
                    docker build \
                    -t jeevancloud/habitapp:${IMAGE_TAG} \
                    -t jeevancloud/habitapp:latest .
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                        -u "$DOCKERHUB_USER" --password-stdin

                        docker push jeevancloud/habitapp:${IMAGE_TAG}
                        docker push jeevancloud/habitapp:latest

                        docker logout
                    '''
                }
            }
        }
		
		stage('Kubernetes Deployment') {
			steps {
				withCredentials([
					string(
						credentialsId: 'k8s-jenkins-token',
						variable: 'K8S_TOKEN'
					)
				]) {
					sh '''
						kubectl \
						  --server=https://192.168.49.2:8443 \
						  --insecure-skip-tls-verify=true \
						  --token="$K8S_TOKEN" \
						  apply -f k8s/

						kubectl \
						  --server=https://192.168.49.2:8443 \
						  --insecure-skip-tls-verify=true \
						  --token="$K8S_TOKEN" \
						  set image deployment/habitapp-deployment \
						  habitapp=jeevancloud/habitapp:${IMAGE_TAG}

						kubectl \
						  --server=https://192.168.49.2:8443 \
						  --insecure-skip-tls-verify=true \
						  --token="$K8S_TOKEN" \
						  rollout status deployment/habitapp-deployment
					'''
				}
			}
		}
    }
}
