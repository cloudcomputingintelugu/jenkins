pipeline {
    agent any
    tools{
        maven 'ccit-mvn'
    }
    stages {
        stage('Git Clone') {
            steps {
                git 'https://github.com/cloudcomputingintelugu/MathematicalCalculations.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
