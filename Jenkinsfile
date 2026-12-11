pipeline {
    agent any
    options { skipDefaultCheckout() }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                sh '''
                    echo "Building..."
                    mkdir -p build
                    echo "Build #${BUILD_NUMBER} at $(date)" > build/output.txt
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                    test -f build/output.txt
                    grep -q "Build #" build/output.txt
                    echo "All tests passed"
                '''
            }
        }
        stage('Notify') {
            steps {
                echo "SUCCESS: Pipeline ${JOB_NAME} #${BUILD_NUMBER} completed!"
            }
        }
    }
    post {
        failure { echo 'Pipeline FAILED' }
    }
}
