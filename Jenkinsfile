pipeline {
  agent { label "${Agent_label}"}
  stages {
    stage{'github code'} {
      steps {
        git url:"https://github.com/tkasrarul12/ansible-pipeline-deploy-testing.git", branch:"main"
      }
    }
    stage('ansible playbook') {
      steps {
                ansiblePlaybook(
                  playbook: 'ansible/deploy.yml',
                  inventory: 'ansible/hosts.ini',
                  credentialsId: '${SSH_KEY}'
                )
      }
    }
  }
}
