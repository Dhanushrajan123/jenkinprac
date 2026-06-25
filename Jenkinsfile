pipeline {
    agent any

    environment {
        DEPLOY_DIR = "/home/ubuntu/dhanushdeployment"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Dhanushrajan123/jenkinprac.git'
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    mkdir -p ${DEPLOY_DIR}
                    cp -r * ${DEPLOY_DIR}/
                """
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Deployment Failed'
        }
    }
}
