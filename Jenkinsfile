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
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    fuser -k 8080/tcp || true
                    sleep 2
                    nohup java -jar /var/lib/jenkins/workspace/springboot-build/target/demo-0.0.1-SNAPSHOT.jar > /tmp/app.log 2>&1 &
                '''
            }
        }
    }
    post {
        success {
            echo '✅ Build and Deploy Successful!'
        }
        failure {
            echo '❌ Build or Deploy Failed.'
        }
    }
}
```

---

## The Only Change is This Line:

**Before** (was failing):
```
> /home/ubuntu/app.log
```

**After** (will work):
```
> /tmp/app.log
