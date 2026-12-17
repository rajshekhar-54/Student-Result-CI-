

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/rajshekhar-54/Student-Result-CI-.git'
            }
        }

        stage('Create Virtual Environment') {
            steps {
                bat '''
                "C:\\Users\\rajus\\.local\\bin\\python3.15.exe" -m venv .venv
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '''
                .venv\\Scripts\\python.exe -m pip install --upgrade pip
                .venv\\Scripts\\python.exe -m pip install pytest
                '''
            }
        }

        stage('Unit Testing') {
            steps {
                bat '''
                .venv\\Scripts\\python.exe -m pytest -v
                '''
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

