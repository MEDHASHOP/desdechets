pipeline {
    agent any
    stages {
        stage('Vérification dépôt') {
            steps {
                bat 'dir'
            }
        }
        stage('Analyse & Test') {
            steps {
                bat 'flutter --version'
            }
        }
    }
}