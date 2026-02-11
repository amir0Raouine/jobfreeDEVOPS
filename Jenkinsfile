pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Test commands') {
      steps {
        script {
          if (isUnix()) {
            sh 'echo "Hello from Jenkins - $(date)"'
            sh 'mvn -version'
          } else {
            bat 'echo Hello from Jenkins %DATE% %TIME%'
            bat 'mvn -version'
          }
        }
      }
    }
  }
}
