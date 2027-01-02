
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    environment {
        SONAR_HOST = 'http://65.0.133.115:9000'
        SONAR_PROJECT_KEY = 'my-project'
        AWS_REGION = 'ap-south-1'
    }

    stages {

        stage('Source') {
            steps {
                echo 'Downloading source code from Git...'

                git branch: 'main',
                    url: 'https://github.com/Rushi5309/devops-education.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'

                sh 'mvn clean install'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211:sonar \
                        -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                        -Dsonar.host.url=$SONAR_HOST \
                        -Dsonar.token=$SONAR_TOKEN \
                        -Dsonar.java.binaries=target/classes
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
