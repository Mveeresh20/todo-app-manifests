pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_NAME = "veeresh20/todo-app"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker') {
            steps {
                dir('python-jenkins-argocd-k8s') {
                    sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                }
            }
        }

        stage('Push the artifacts') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                    echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                    docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    docker logout
                    '''
                }
            }
        }

        stage('Checkout K8S manifest SCM') {
            steps {
                dir('manifests') {
                    git credentialsId: 'github-creds',
                        url: 'https://github.com/Mveeresh20/todo-app-manifests.git',
                        branch: 'main'
                }
            }
        }

        stage('Update K8S manifest & Push') {
            steps {
                dir('manifests') {
                    withCredentials([gitUsernamePassword(
                        credentialsId: 'github-creds',
                        gitToolName: 'Default'
                    )]) {
                        sh '''
                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"

                        sed -i "s|image: veeresh20/todo-app:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|" deploy.yaml

                        cat deploy.yaml

                        git add deploy.yaml

                        if ! git diff --cached --quiet; then
                            git commit -m "Update image to ${IMAGE_TAG}"
                            git push origin main
                        fi
                        '''
                    }
                }
            }
        }
    }
}
