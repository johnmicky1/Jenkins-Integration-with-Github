pipeline {
    agent any
    options { timestamps() }
    stages {
        stage('Build') {
            steps {
                // Create output folder and a file (works on Windows agents)
                bat 'if not exist dist mkdir dist'
                bat 'echo Hello from Jenkins! > dist\\hello.txt'
            }
        }
        stage('Test') {
            steps {
                // check: list and print the file
                bat 'dir dist'
                bat 'type dist\\hello.txt'
            }
        }
        stage('Archive') {
            steps {
                // Store build outputs so you can download them
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }
    }
    post {
        success { echo 'Build complete. Artifact archived under "Build Artifacts".' }
    }
}
