pipeline {
agent any

stages {
stage('Build Docker Image') {
steps {
bat 'docker build -t nehapmca/demobook:v1 .'
}
}

stage('Push Docker Image') {
steps {
withCredentials([usernamePassword(credentialsId: 'dockerhub_credentials',
usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
bat 'docker login -u %USERNAME% -p %PASSWORD%'
bat 'docker push nehapmca/demobook:v1'
}
}
}

stage('Run Container') {
steps {
bat 'docker run -d -p 7070:80 nehapmca/demobook:v1'
}
}
}
}
