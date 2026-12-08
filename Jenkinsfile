
pipeline {
    agent { label 'built-in' }

    stages {
        stage('Check Out code') {
            steps {
                sh 'echo "Check out stage"'
            }
        }

        stage('Compile') {
            steps {
                sh 'echo "Compile the code"'
            }
        }

        stage('Review') {
            steps {
                sh 'echo "Review stage"'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Test application"'
            }
        }

        stage('Package') {
            steps {
                sh 'echo "Package the app"'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Deploy the app"'
            }
        }
    }
}

