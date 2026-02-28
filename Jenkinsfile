pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/rrahu1ss/springboot-temp.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy') {
            steps {
                sshPublisher(publishers: [
                    sshPublisherDesc(
                        configName: 'springboot-ec2',
                        transfers: [
                            sshTransfer(
                                sourceFiles: 'target/demo-0.0.1-SNAPSHOT.jar',
                                remoteDirectory: '',
                                execCommand: '''
                                    pkill -f demo-0.0.1-SNAPSHOT.jar || true
                                    nohup java -jar /home/ubuntu/demo-0.0.1-SNAPSHOT.jar > /home/ubuntu/app.log 2>&1 &
                                '''
                            )
                        ]
                    )
                ])
            }
        }

    }

    post {
        success {
            echo 'Build and Deploy Successful!'
        }
        failure {
            echo 'Build or Deploy Failed.'
        }
    }
}
