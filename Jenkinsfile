pipeline {
  agent {
    docker {
      image 'maven:3.9.5-amazoncorretto-17'
    }

  }
  stages {
    stage('build') {
      steps {
        sh '''mvn clean
'''
        sh 'mvn compile'
      }
    }

    stage('test') {
      steps {
        sh 'mvn test'
      }
    }

  }
}