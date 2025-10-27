pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {
        stage('Checkout') {
            git branch: 'main',
                url:'https://github.com/Janani-J/java-standalone-application.git'
        }
        stage('Build') {
            // write your logic here
        }
        stage('Run Application') {
            // write your logic here
        }
        stage('Test') {
            // write your logic here
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
    post {
                failure {
                    mail to: 'jananinathan.ee@gmail.com',
                        subject:"FAILED:${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body:"""Job '${env.JOB_NAME}' build #${env.BUILD_NUMBER} failed.
                        Check console output at ${env.BUILD_URL}console"""
                }
         failure {
                    mail to: 'jananinathan.ee@gmail.com',
                        subject:"SUCESS:${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body:"Job '${env.JOB_NAME}' build #${env.BUILD_NUMBER}"
                }
    }
}
