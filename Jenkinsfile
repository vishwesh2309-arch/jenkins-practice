pipeline {
    agent any
    stages {
        stage('Show files') {
            steps { sh 'ls -la' }
        }
        stage('Run app') {
            steps { sh 'bash app.sh' }
        }
    }
}
