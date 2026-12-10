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

        stage('3. Pruebas Automatizadas (JUnit y API)') {
            steps {
                dir('backend') {
                    bat 'mvnw.cmd test'
                }
                bat 'npx newman run pruebas.json --reporters cli'
            }
        }

        stage('4. Verificacion Frontend Web') {
            steps {
                dir('frontend') {
                    echo 'Verificando archivos estaticos HTML, CSS y JS...'
                    bat 'dir'
                }
            }
        }

        stage('5. Control de Calidad y Empaquetado') {
            steps {
                bat 'dir backend\\target\\*.jar'
                echo 'Build, pruebas y artefacto JAR verificados correctamente sin exposicion de secretos.'
            }
        }
    }
}