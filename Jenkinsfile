pipeline {
    agent any

    stages {
        stage('Checkout') {
            // This pulls the latest code from your Git repository
            steps {
                git branch: 'main', url: 'https://github.com/mohan371/SanatanStartUp.git'
            }
        }

        stage('Build') {
            // For a simple HTML site, we don't need a build step
            steps {
                echo 'Skipping build for static HTML website.'
            }
        }

        stage('Deploy') {
            // This copies the website files to the live server directory
            steps {
                bat '''
                    powershell -Command "Remove-Item -Recurse -Force C:\\web-deploy\\* -ErrorAction SilentlyContinue"
                    powershell -Command "Copy-Item -Path * -Destination C:\\web-deploy -Recurse -Force"
                '''
            }
        }
    }
}