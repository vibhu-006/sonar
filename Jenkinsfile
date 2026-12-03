
pipeline {
    agent any
    
    tools {
        jdk &#39;JDK 25&#39;
        maven &#39;Maven-3.10&#39;
}

   
    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Maven Validation') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube Analysis'

                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=Jenkins-Calculator'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube Analysis Successful!'
        }

        failure {
            echo 'Build Failed. Check Console Output.'
        }
    }
}
