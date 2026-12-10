pipeline {
    agent { label 'linux' }

    options {
        skipDefaultCheckout()
        skipStagesAfterUnstable()
    }

    parameters {
        string(name: 'SONAR_PROJECT_KEY', defaultValue: '', trim: true,
               description: 'SonarQube project key. Leave blank for build and test only.')
        string(name: 'NEXUS_ARTIFACT_PATH', defaultValue: '', trim: true,
               description: 'Service slug for Nexus publishing. Leave blank to skip publishing.')
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
            }
        }

        stage('Build og test') {
            steps {
                sh './gradlew --no-daemon build jacocoTestReport'
            }
            post {
                always {
                    junit testResults: 'build/test-results/test/*.xml',
                          allowEmptyResults: currentBuild.currentResult != 'SUCCESS'
                }
            }
        }

        stage('SonarQube-analyse') {
            when { expression { params.SONAR_PROJECT_KEY || params.NEXUS_ARTIFACT_PATH } }
            steps {
                script {
                    if (!(params.SONAR_PROJECT_KEY ==~ /[A-Za-z0-9_.:-]*[A-Za-z_.:-][A-Za-z0-9_.:-]*/)) {
                        error('Set a valid SONAR_PROJECT_KEY to run analysis or publish to Nexus.')
                    }
                    if (!env.SONAR_HOST_URL?.trim()) {
                        error('Configure SONAR_HOST_URL in Jenkins.')
                    }
                }
                withCredentials([string(credentialsId: "sonarqube-${params.SONAR_PROJECT_KEY}",
                                        variable: 'SONAR_TOKEN')]) {
                    sh '''
                        ./gradlew --no-daemon --info sonar \
                            "-Dsonar.projectKey=$SONAR_PROJECT_KEY" \
                            -Dsonar.qualitygate.wait=true
                    '''
                }
            }
        }

        stage('Publicér til Nexus') {
            when { expression { params.NEXUS_ARTIFACT_PATH } }
            steps {
                script {
                    if (!(params.NEXUS_ARTIFACT_PATH ==~ /[a-z0-9]+(-[a-z0-9]+)*/)) {
                        error('NEXUS_ARTIFACT_PATH must be a lowercase service slug, for example orders-api.')
                    }
                    if (!env.NEXUS_CI_REPOSITORY_URL?.trim()) {
                        error('Configure NEXUS_CI_REPOSITORY_URL in Jenkins.')
                    }
                }
                withCredentials([usernamePassword(credentialsId: 'nexus-ci-publisher',
                                                  usernameVariable: 'NEXUS_USER',
                                                  passwordVariable: 'NEXUS_PASSWORD')]) {
                    sh '''
                        set +x
                        set --
                        for jar in build/libs/*.jar; do
                            [ -f "$jar" ] || continue
                            case "$jar" in *-plain.jar) continue ;; esac
                            set -- "$@" "$jar"
                        done

                        if [ "$#" -ne 1 ]; then
                            echo "Expected exactly one executable JAR, found $# instead." >&2
                            exit 1
                        fi

                        jar=$1
                        commit=$(git rev-parse HEAD)
                        url="${NEXUS_CI_REPOSITORY_URL%/}/$NEXUS_ARTIFACT_PATH/$commit/$BUILD_NUMBER/$(basename "$jar")"

                        curl --fail --silent --show-error --connect-timeout 10 --max-time 300 \
                            --user "$NEXUS_USER:$NEXUS_PASSWORD" --upload-file "$jar" "$url"

                        downloaded=$(mktemp)
                        trap 'rm -f "$downloaded"' EXIT
                        curl --fail --silent --show-error --connect-timeout 10 --max-time 300 \
                            --user "$NEXUS_USER:$NEXUS_PASSWORD" --output "$downloaded" "$url"
                        cmp "$jar" "$downloaded"
                        echo "Published and verified: $url"
                    '''
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'build/libs/*.jar',
                             excludes: 'build/libs/*-plain.jar',
                             fingerprint: true
        }
    }
}
