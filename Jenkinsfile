pipeline {
    agent any

    stages {
        stage('Clone Github Repository') {
            steps {
                deleteDir()

                git branch: 'main',
                    changelog: false,
                    poll: false,
                    url: 'https://github.com/darshdec96/ProjectDemo'
            }
        }

        stage('Create Dockerfile') {
            steps {
                sh '''
                    cat > Dockerfile <<'EOF'
FROM alpine:latest
WORKDIR /app
CMD ["echo", "Jenkins CI/CD Pipeline Successful"]
EOF
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh 'docker build -t java-jenkins-docker:latest .'
            }
        }

        stage('Docker Run') {
            steps {
                sh 'docker run --rm java-jenkins-docker:latest'
            }
        }

        stage('Docker Tag Image') {
            steps {
                sh 'docker tag java-jenkins-docker:latest darsheedarshan/java-app:v1'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Docker Image Push') {
            steps {
                sh 'docker push darsheedarshan/java-app:v1'
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
