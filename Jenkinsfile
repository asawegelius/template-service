pipeline {
    agent { label 'linux' }

    stages {
        stage('Build og test') {
            steps {
                sh './gradlew --no-daemon build'
            }
        }
    }
}
