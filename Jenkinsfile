pipeline {
    agent any

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/70173915-cmd/Jenkins-.git'
            }
        }

        stage('2. SonarQube Code Quality Scan') {
            steps {
                withSonarQubeEnv('Sonar-Server') {
                    sh '''
                        ${SCANNER_HOME}/bin/sonar-scanner \
                        -Dsonar.projectKey=my-website \
                        -Dsonar.projectName=my-website \
                        -Dsonar.sources=.
                    '''
                }
            }
        }

        stage('3. Deploy to Docker Server') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'docker-server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '**/*',
                                    remoteDirectory: 'website',
                                    execCommand: '''
                                        cd /home/ubuntu/website
                                        docker stop my-site || true
                                        docker rm my-site || true
                                        docker build -t my-website-image .
                                        docker run -d -p 80:80 --name my-site my-website-image
                                    '''
                                )
                            ]
                        )
                    ]
                )
            }
        }
    }
}