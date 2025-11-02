pipeline {
    agent any

    stages {
        stage("Clone Code") {
            steps {
                echo "🔁 Cloning the code from GitHub..."
                git branch: "main", url: "https://github.com/arnavghost/angulardockers.git"
            }
        }

        stage("Clean Old Containers & Images") {
            steps {
                echo "🧹 Removing old containers and images..."
                shs '''
                cd hello-app
                docker-compose down
                '''
            }
        }

        stage("Build Docker Image") {
            steps {
                echo "⚙️ Building Docker image..."
                sh '''
                docker-compose up --build -d
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful! Application is running"
        }
        failure {
            echo "❌ Deployment failed! Check Jenkins logs for details."
        }
    }
}
