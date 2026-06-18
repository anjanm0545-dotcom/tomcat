pipeline {
    agent any

    tools {
        maven "maven"
    }

    stages {

        stage("Checkout") {
            steps {
                git branch: "main",
                    url: "https://github.com/anjanm0545-dotcom/tomcat.git"
            }
        }

        stage("Build") {
            steps {
                sh "mvn clean package"
            }
        }

        stage("Test") {
            steps {
                sh "mvn test"
            }
        }

        stage("Deploy to Tomcat") {
            steps {
                sh "ansible-playbook deploy.yml"
            }
        }
    }

    post {
        success {
            echo "Build and deployment successful"
        }

        failure {
            echo "Build Failed"
        }
    }
}
