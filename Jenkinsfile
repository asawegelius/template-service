pipeline {
    agent { label 'linux' }

    stages {
        stage('Build og test') {
            steps {
                sh './gradlew --no-daemon clean build'
            }
        }
    }
    post {
        always {
            junit 'build/test-results/test/*.xml'
        }
    }
}
