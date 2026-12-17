pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Build mn GitHub'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                sh 'test -f Jenkinsfile'
            }
        }
        stage('Docker') {
            steps {
                sh 'docker version'
                sh 'docker run --rm hello-world'
            }
        }
    }
}
