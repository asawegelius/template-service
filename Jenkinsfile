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
        stage('Publicér til Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-ci-publisher',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        set --
                        for jar in build/libs/*.jar; do
                            [ -f "$jar" ] || continue
                            case "$jar" in *-plain.jar) continue ;; esac
                            set -- "$@" "$jar"
                        done

                        if [ "$#" -ne 1 ]; then
                            echo "Forventede præcis én kørbar JAR, fandt $#." >&2
                            exit 1
                        fi

                        jar=$1
                        commit=$(git rev-parse HEAD)
                        url="http://nexus:8081/repository/ci-builds/template-service/$commit/$BUILD_NUMBER/$(basename "$jar")"

                        curl --fail --silent --show-error \
                            --user "$NEXUS_USER:$NEXUS_PASSWORD" \
                            --upload-file "$jar" "$url"

                        downloaded=$(mktemp)
                        trap 'rm -f "$downloaded"' EXIT
                        curl --fail --silent --show-error \
                            --user "$NEXUS_USER:$NEXUS_PASSWORD" \
                            --output "$downloaded" "$url"
                        cmp "$jar" "$downloaded"
                        echo "Publiceret og verificeret: $url"
                    '''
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
