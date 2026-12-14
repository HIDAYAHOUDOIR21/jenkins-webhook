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
}
