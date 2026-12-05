
pipeline {

    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.8.4'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code is available in workspace'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar',
                             fingerprint: true
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed. Check the console output.'
        }
    }
}

