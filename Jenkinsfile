pipeline {
  agent any

  environment {
    IMAGE = "pranavadmin/devsecops-web"
  }

  stages {

    stage('Checkout') {
      steps {
        git 'https://github.com/pranav-admin/devsecops-web.git'
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t $IMAGE:latest .'
      }
    }

    stage('Security Scan') {
      steps {
        sh 'docker scan $IMAGE:latest || true'
      }
    }

stage('Push Image') {
  steps {
    withCredentials([usernamePassword(
      credentialsId: 'dockerhub-creds',
      usernameVariable: 'DOCKER_USER',
      passwordVariable: 'DOCKER_PASS'
    )]) {
      sh '''
        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
        docker push pranavadmin/devsecops-web:latest
      '''
    }
  }
}

    stage('Deploy to Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/'
      }
    }
  }
}


