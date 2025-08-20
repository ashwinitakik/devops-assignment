pipeline {
  agent any

  environment {
    APP_DIR = "${WORKSPACE}/app"
    DEPLOY_SCRIPT = "scripts/deploy.sh"
    NODE_MAJOR = "18"
  }

  options {
    timestamps()
    ansiColor('xterm')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Setup Node.js') {
      steps {
        sh '''
          if ! command -v node >/dev/null 2>&1; then
            curl -fsSL https://deb.nodesource.com/setup_${NODE_MAJOR}.x | sudo -E bash -
            sudo apt-get install -y nodejs
          fi
          node -v
          npm -v
        '''
      }
    }

    stage('Install deps') {
      steps {
        dir('app') {
          sh 'npm ci || npm install'
        }
      }
    }

    stage('Test') {
      steps {
        dir('app') {
          sh 'npm test'
        }
      }
    }

    stage('Build') {
      when { expression { return fileExists('app/package.json') } }
      steps {
        dir('app') {
          sh 'npm run build || echo "no build step"'
        }
      }
    }

    stage('Deploy') {
      steps {
        sh 'chmod +x ${DEPLOY_SCRIPT}'
        sh 'sudo ${DEPLOY_SCRIPT}'
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'app/**/*.log', allowEmptyArchive: true
    }
  }
}
