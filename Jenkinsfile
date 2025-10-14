pipeline {
    // Use a generic agent; avoid declarative 'docker' agent which isn't supported in this Jenkins instance
    agent any

    environment {
        MAVEN_OPTS = '-DskipTests=false'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // prefer local mvn, fall back to running Maven inside Docker via the CLI if mvn isn't installed on the agent
                sh '''
                if command -v mvn >/dev/null 2>&1; then
                  mvn -B clean package
                else
                  docker run --rm -v "$PWD":/workspace -w /workspace maven:3.8.6-jdk-11 mvn -B clean package
                fi
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                // prefer local mvn, fall back to Docker-run; tests run explicitly to capture reports
                sh '''
                if command -v mvn >/dev/null 2>&1; then
                  mvn test
                else
                  docker run --rm -v "$PWD":/workspace -w /workspace maven:3.8.6-jdk-11 mvn test
                fi
                '''
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Build succeeded.'
        }
        failure {
            echo 'Build failed.'
        }
    }
}
