pipeline {
    agent any

    stages {
        stage('Récupération du code') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/fakherhamdi/4ssa1_fakher.git'
            }
        }
        stage('Nettoyage') {
            steps { dir('backend') { sh 'mvn clean' } }
        }
        stage('Compilation') {
            steps { dir('backend') { sh 'mvn compile' } }
        }
        stage('Tests unitaires') {
            steps { dir('backend') { sh 'mvn test' } }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Génération du JAR') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
    }
}