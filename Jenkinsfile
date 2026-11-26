
pipeline {
    agent any // Runs on any available agent

    stages {
        stage('Build') {
            steps {
                echo "Building the project..."
                bat 'dir' // Windows command
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
            }
        }
    }
}
