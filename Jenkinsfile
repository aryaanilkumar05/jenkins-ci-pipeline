pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/aryaanilkumar05 '
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-ci-app:latest .'
            }
        }
    }

    post {
        success {
            echo 'Docker image built successfully!'
        }

        failure {
            emailext(
                subject: "BUILD FAILED: ${JOB_NAME}",
                body: "Build number: ${BUILD_NUMBER}\nCheck Jenkins console output.",
                to: 'aryaaws05@gmail.com'
            )
        }
    }
}
https://github.com/aryaanilkumar05
