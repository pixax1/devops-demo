pipeline {
  agent any
  options {
    skipDefaultCheckout()
    disableConcurrentBuilds()
  }
  triggers { pollSCM('H/2 * * * *') }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps {
        sh 'python3 -m venv .venv'
        sh '.venv/bin/pip install -r requirements.txt'
        sh '.venv/bin/python -m pytest -q'
      }
    }
    stage('Build') {
      steps {
        sh 'docker build -t devops-demo:local .'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f devops-demo || true'
        sh('docker run -d -p 5000:5000 ' +
           '--name devops-demo devops-demo:local')
      }
    }
    stage('Smoke Test') {
      steps {
        sh('curl -fsS --retry 9 --retry-delay 2 --retry-all-errors --retry-connrefused ' +
           'http://localhost:5000/health')
      }
    }
  }
}
