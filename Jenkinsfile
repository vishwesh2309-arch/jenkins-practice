pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    parameters {
        string(name: 'GREETING', defaultValue: 'Hello', description: 'Greeting text')
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run the test stage?')
    }

    stages {
        stage('Greet') {
            steps {
                echo "${params.GREETING} from ${params.ENV}"
                sh 'bash app.sh'
            }
        }
        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps {
                echo 'Running tests'
            }
        }
    }
}
