
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'echo "Building application"'
                sh 'mkdir -p dist'
                sh 'git rev-parse --short HEAD > dist/version.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'test -s dist/version.txt'
                sh 'cat dist/version.txt'
            }
        }

        stage('Release') {
            steps {
                archiveArtifacts artifacts: 'dist/version.txt'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed; inspect console output'
        }
    }
}
