
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                sh '''
                    echo "Java version:"
                    java -version

                    echo "Maven version:"
                    mvn -version

                    echo "Node version:"
                    node -v

                    echo "NPM version:"
                    npm -v
                '''
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    echo 'Building Spring Boot backend and running tests'
                    sh 'mvn clean package'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing backend code with SonarQube'

                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')
                    ]) {
                        dir('backend') {
                            sh '''
                                mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                                  -Dsonar.projectKey=appgestion \
                                  -Dsonar.projectName=AppGestion \
                                  -Dsonar.token=$SONAR_TOKEN
                            '''
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate result'

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    echo 'Installing Angular dependencies'
                    sh 'npm install'

                    echo 'Building Angular frontend'
                    sh 'npm run build'
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Archiving backend and frontend artifacts'

                archiveArtifacts(
                    artifacts: 'backend/target/*.jar',
                    fingerprint: true
                )

                archiveArtifacts(
                    artifacts: 'frontend/dist/**/*',
                    allowEmptyArchive: true,
                    fingerprint: true
                )
            }
        }
    }

    post {
        success {
            echo 'CI PIPELINE COMPLETED SUCCESSFULLY!'
        }

        failure {
            echo 'CI PIPELINE FAILED! Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
