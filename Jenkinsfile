pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Bonjour DevOps, pipeline lancé par le webhook !'
            }
        }
        stage('Info') {
            steps {
                echo "Branche : ${env.BRANCH_NAME}"
            }
        }
    }

    post {
        success {
            slackSend channel: '#jenkins-notifs',
                      color: 'good',
                      botUser: true,
                      tokenCredentialId: 'slack-token',
                      message: "Build #${env.BUILD_NUMBER} réussi sur ${env.BRANCH_NAME} ✅"
        }
        failure {
            slackSend channel: '#jenkins-notifs',
                      color: 'danger',
                      botUser: true,
                      tokenCredentialId: 'slack-token',
                      message: "Build #${env.BUILD_NUMBER} échoué sur ${env.BRANCH_NAME} ❌"
        }
    }
}
