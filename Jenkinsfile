
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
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
