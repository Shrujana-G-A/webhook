
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\HARISH KUMAR\\AppData\\Local\\Programs\\Python\\Python311\\python.exe'
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat '"%PYTHON%" first.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Checking Python code...'
                bat '"%PYTHON%" -m py_compile first.py'
                echo 'Code is stable!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
