pipeline {
    agent any

    tools {
        maven 'Maven' // ensure a Maven tool named 'Maven' is configured in Jenkins global tools
        jdk 'Default'  // ensure a JDK tool named 'Default' is configured in Jenkins global tools
    }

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
                sh 'mvn -B clean package'
            }
        }

        stage('Unit Tests') {
            steps {
                // running tests is covered by package above, but explicitly run to capture reports
                sh 'mvn test'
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
