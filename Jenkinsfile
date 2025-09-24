pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'No build step needed for static site'
            }
        }

        stage('Deploy') {
            steps {
                bat """
                powershell -Command "New-Item -ItemType Directory -Path 'C:\\srv\\my-web' -Force | Out-Null;
                Remove-Item -Recurse -Force 'C:\\srv\\my-web\\*' -ErrorAction SilentlyContinue;
                Copy-Item -Path * -Destination 'C:\\srv\\my-web' -Recurse -Force"
                """
            }
        }
    }
}
