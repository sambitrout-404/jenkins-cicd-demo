def validationStatus

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

     environment {
        APP_NAME = 'jenkins-demo'
        VERSION = '1.0'
    }

    stages {
        stage('Cleanup') {
            steps {
                deleteDir()
                echo "Workspace cleaned successfully"
            }
        }


        stage('checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sambitrout-404/jenkins-cicd-demo.git'
            }
        }

        stage('Build') {
            steps {
                script {
                    echo "Application build started"
                    sh '''
                        mkdir -p build
                        cd build
                        echo "Application package generated successfully" > app-package.txt
                    '''    
                
                }
            }
        }

        stage('Test') {
            steps {
                script {

                    validationStatus = sh(script: 'test -f build/app-package.txt', returnStatus:true)
                if (validationStatus == 0) {
                    echo "Package validation successful"
                } else {
                    echo "Package validation unsuccessful"
                    error('Pipeline failed')
                }

                }
            }
        }

        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo "Running unit tests"
                    }
                }

                stage('Integration Tests') {
                    steps {
                        echo "Running integration tests"
                    }
                }

                stage('Security Tests') {
                    steps {
                        echo "Running security tests"
                    }
                }
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build/app-package.txt', fingerprint: true
            }
        }

        stage('Deploy') {
            environment {
                DEPLOY_ENV = 'Production'
            }
            steps {
                script {
                    echo "Application deployment started"
                    sh '''
                        mkdir -p deployment
                        cd deployment
                        cp ../build/app1-package.txt .
                    '''
                    if (fileExists('deployment/app-package.txt')) {
                        echo "Deployment verification successful"
                    } else {
                        error('Deployment verification failed: package not found')
                    }
                    
                    echo "Application deployed successfully"
                    echo "Application: ${APP_NAME}"
                    echo "Version: ${VERSION}"
                    echo "Deployment Environment: ${DEPLOY_ENV}"
                    withCredentials ([usernamePassword(
                        credentialsId: 'demo-app-credentials',
                        usernameVariable: 'APP_USER',
                        passwordVariable: 'APP_PASSWORD'
                    )]) {
                        echo "Application user: ${APP_USER}"
                        echo "Credentials loaded successfully"
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully"
        }
        failure {
            echo "Pipeline failed. Please check the logs"
        }
        always {
            echo "Pipeline execution completed"
        }
    }
}
