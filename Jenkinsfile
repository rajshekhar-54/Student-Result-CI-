

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/rajshekhar-54/Student-Result-CI-.git'
            }
        }

        stage('Check Python') {
            steps {
                bat '"C:\\Users\\rajus\\.local\\bin\\python3.15.exe" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\rajus\\.local\\bin\\python3.15.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\rajus\\.local\\bin\\python3.15.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
