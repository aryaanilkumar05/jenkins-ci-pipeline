pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/aryaanilkumar05/jenkins-ci-pipeline.git'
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
        emailext(
            subject: "BUILD SUCCESS: ${JOB_NAME}",
            body: "Build number: ${BUILD_NUMBER}\nDocker image built successfully!",
            to: 'aryaaws05@gmail.com'
        )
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
