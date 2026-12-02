pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t vikasshaiva/demoobook:v1 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub_credentials',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    powershell 'Write-Output $env:PASSWORD | docker login -u $env:USERNAME --password-stdin'
                    bat 'docker push vikasshaiva/demoobook:v1'
                }
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f vikasapp || exit 0'
                bat 'docker run -d --name vikasapp -p 9090:80 vikasshaiva/demoobook:v1'
            }
        }
    }
}
