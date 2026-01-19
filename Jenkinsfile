pipeline {
    agent any

    environment {
        TF_DIR = "terraform"
        ANSIBLE_DIR = "ansible"
        DOCKER_IMAGE = "devops-demo:latest"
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

        stage('Terraform Init') {
            steps {
                sh "wsl terraform -chdir=${TF_DIR} init"
            }
        }

        stage('Terraform Validate') {
            steps {
                sh "wsl terraform -chdir=${TF_DIR} validate"
            }
        }

        stage('Terraform Plan') {
            steps {
                sh "wsl terraform -chdir=${TF_DIR} plan"
            }
        }

        stage('Terraform Apply') {
            when {
                branch 'main'
            }
            steps {
                sh "wsl terraform -chdir=${TF_DIR} apply -auto-approve"
            }
        }

        stage('Ansible Syntax Check') {
            steps {
                sh "wsl ansible-playbook ${ANSIBLE_DIR}/playbook.yml --syntax-check"
            }
        }

        stage('Ansible Run') {
            when {
                branch 'main'
            }
            steps {
                sh "wsl ansible-playbook -i ${ANSIBLE_DIR}/inventory ${ANSIBLE_DIR}/playbook.yml"
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }

        stage('Docker Run') {
            steps {
                sh """
                   docker stop devops-demo || true
                   docker rm devops-demo || true
                   docker run -d --name devops-demo -p 8081:80 ${DOCKER_IMAGE}
                """
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully ✅'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
        always {
            cleanWs()
        }
    }
}
