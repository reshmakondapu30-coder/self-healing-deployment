
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking GitHub Repository'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }
    }
}
