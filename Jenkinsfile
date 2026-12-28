@Library("Shared") _
pipeline {
    agent { label "vinod" }

    stages {
        stage("Hello") {
            steps {
                script {
                    hello()
                }
            }
        }
        stage("Code") {
            steps {
                script {
                    clone("https://github.com/LondheShubham153/django-notes-app.git", "main")
                }
            }
        }
        stage("Build") {
            steps {
                script {
                    docker_build(imageName: "rashiir/notes-app", imageTag: "latest")
                }
            }
        }
        stage("Push to dockerhub") {
            steps {
                script {
                    docker_push(imageName: "rashiir/notes-app", imageTag: "latest", credentials: "dockerhubcred")
                }
            }
        }
        stage("Deploy") {
            steps {
                echo "this is deploying the code"
                sh "docker compose down"
\               sh "docker compose down && docker compose up -d --build"
            }
        }
    }
}
