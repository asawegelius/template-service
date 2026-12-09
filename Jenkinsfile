pipeline {
    agent { label 'linux' }

    stages {
        stage('Build og test') {
            steps {
                sh './gradlew --no-daemon clean build jacocoTestReport'
            }
        }
        stage('SonarQube-analyse') {
            steps {
                withCredentials([string(
                    credentialsId: 'sonarqube-template-service-ci-test',
                    variable: 'SONAR_TOKEN'
                )]) {
                    withEnv(['SONAR_HOST_URL=http://sonarqube:9000']) {
                        sh '''
                            ./gradlew --no-daemon --info sonar \
                                -Dsonar.projectKey=template-service-ci-test \
                                -Dsonar.qualitygate.wait=true
                        '''
                    }
                }
            }
        }
    }
    post {
        always {
            junit 'build/test-results/test/*.xml'
        }
        success {
            archiveArtifacts artifacts: 'build/libs/*.jar',
                             excludes: 'build/libs/*-plain.jar',
                             fingerprint: true
        }
    }
}
