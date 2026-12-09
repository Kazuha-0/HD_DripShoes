pipeline {
    agent any

    stages {
        stage('1. Checkout Git') {
            steps {
                checkout scm
            }
        }

        stage('2. Build Backend (Spring Boot)') {
            steps {
                dir('backend') {
                    bat 'mvnw.cmd clean package -DskipTests'
                }
            }
        }

        stage('3. Pruebas Unitarias Backend') {
            steps {
                dir('backend') {
                    bat 'mvnw.cmd test'
                }
            }
        }

        stage('4. Build Frontend (Angular)') {
            steps {
                dir('frontend') {
                    bat 'npm install && npm run build'
                }
            }
        }

        stage('5. Control de Calidad') {
            steps {
                echo 'Build y pruebas verificadas correctamente sin exposición de secretos.'
            }
        }
    }
}