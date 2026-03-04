pipeline {
    agent any

    stages {
        stage('Récupération du code') {
            steps {
                echo 'Clonage du dépôt GitHub...'
                checkout scm
            }
        }
        
        stage('Déploiement sur le Swarm') {
            steps {
                echo 'Déploiement en cours...'
                sh 'docker stack deploy -c docker-compose.yml mon-app-swarm'
            }
        }
    }
}
