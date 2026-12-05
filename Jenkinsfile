
pipeline {
    agent any

    stages {

        stage('Recuperation du projet') {
            steps {
                echo 'Recuperation du code source depuis GitHub'
                checkout scm
            }
        }

        stage('Generation du livrable') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh '''
    echo "=== HOSTNAME ==="
    hostname
    echo "=== DNS CONFIGURATION ==="
    cat /etc/resolv.conf
    echo "=== SONARQUBE DNS ==="
    getent hosts sonarqube || echo "DNS_FAILED"
    echo "=== SONARQUBE CONNECTION ==="
    curl -v --connect-timeout 5 http://sonarqube:9000/api/system/status || true
'''
                        sh '''
                            ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                            -DskipTests \
                            -Dsonar.projectKey=backend
                        '''
                    }
                }
            }
        }

        stage('Archivage du livrable') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Création de l image Docker') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh 'docker build -t "$DOCKER_USER/studentmang-app:latest" -f backend/Dockerfile backend'
                }
            }
        }

        stage('Push de l image sur Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        printf '%s' "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$DOCKER_USER/studentmang-app:latest"
                        docker logout
                    '''
                }
            }
        }
    }
}

