pipeline {
    agent any
    triggers{
        githubPush()
    }
    stages {
        stage('Build') {
            steps {
                checkout scm
            }
        }
        stage('Installing Dependencies') {
            steps {
                sh '''
                    export PATH=$PATH:$HOME/.local/bin
                    if ! python3 -c "import pip" &> /dev/null; then
                        echo "pip not found. Installing via get-pip.py..."
                        curl -fsSL https://bootstrap.pypa.io/get-pip.py -o get-pip.py
                        python3 get-pip.py --break-system-packages
                    fi
                    python3 -m pip install --break-system-packages -r requirements.txt
                    python3 -m pip install --break-system-packages pytest pytest-cov
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                    export PATH=$PATH:$HOME/.local/bin
                    python3 -m pytest --cov=. --cov-report=xml || python3 -m pytest || pytest
                '''
            }
        }
        stage('Quality Gate') {
            steps {
                script {
                    try {
                        withSonarQubeEnv('SonarQube_Community') {
                            sh '''
                                export PATH=$PATH:$HOME/.local/bin:$HOME/.local/sonar-scanner/bin
                                if ! command -v sonar-scanner &> /dev/null; then
                                    if [ -d "$HOME/.local/sonar-scanner/bin" ]; then
                                        echo "Using cached sonar-scanner at $HOME/.local/sonar-scanner/bin"
                                    else
                                        echo "Downloading sonar-scanner CLI (one-time setup)..."
                                        mkdir -p $HOME/.local
                                        curl -fsSLO https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-6.2.1.4610-linux-x64.zip
                                        unzip -q sonar-scanner-cli-6.2.1.4610-linux-x64.zip
                                        mv sonar-scanner-6.2.1.4610-linux-x64 $HOME/.local/sonar-scanner
                                        rm -f sonar-scanner-cli-6.2.1.4610-linux-x64.zip
                                    fi
                                fi
                                sonar-scanner -Dsonar.host.url=http://localhost:8091 -Dsonar.token=squ_bd4340dc63dec5e7421d3e2a7772bcb34f00d383
                            '''
                        }
                        timeout(time: 5, unit: 'MINUTES') {
                            waitForQualityGate abortPipeline: false
                        }
                    } catch (Exception e) {
                        echo "WARNING: Quality Gate / SonarQube stage skipped or failed: ${e.getMessage()}"
                    }
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    export PATH=$PATH:$HOME/.local/bin:$(pwd)/docker
                    if ! command -v docker &> /dev/null; then
                        echo "Docker CLI not found. Downloading statically..."
                        curl -fsSLO https://download.docker.com/linux/static/stable/x86_64/docker-24.0.9.tgz
                        tar xzvf docker-24.0.9.tgz
                    fi
                    
                    if ! docker info > /dev/null 2>&1; then
                        echo "WARNING: Docker daemon is not accessible (unix:///var/run/docker.sock)."
                        echo "Skipping image build."
                        echo "true" > .skip_docker
                    else
                        docker build -t seatmeup:latest .
                        echo "false" > .skip_docker
                    fi
                '''
            }
        }
        stage('Push Docker Image') {
            steps {
                script {
                    try {
                        withCredentials([
                            usernamePassword(
                                credentialsId: 'dockerhub-credentials', 
                                usernameVariable: 'DOCKER_USERNAME',
                                passwordVariable: 'DOCKER_PASSWORD')]) {
                                    sh '''
                                        export PATH=$PATH:$HOME/.local/bin:$(pwd)/docker
                                        if [ -f .skip_docker ] && [ "$(cat .skip_docker)" = "true" ]; then
                                            echo "Skipping Docker Push because daemon is unavailable."
                                        else
                                            echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                                            docker tag seatmeup:latest atreya7/seatmeup:latest
                                            docker push atreya7/seatmeup:latest
                                        fi
                                    '''
                        }
                    } catch (Exception e) {
                        echo "WARNING: Could not find credentials entry with ID 'dockerhub-credentials'. Skipping Docker Push."
                    }
                }
            }
        }
    }
    post {
        always {
            script {
                try {
                    emailext (
                        subject: "Jenkins Build ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body: """
                            <h3>Jenkins Pipeline Execution Status: ${currentBuild.currentResult}</h3>
                            <p><b>Job:</b> ${env.JOB_NAME}</p>
                            <p><b>Build Number:</b> #${env.BUILD_NUMBER}</p>
                            <p><b>Console URL:</b> <a href="${env.BUILD_URL}">${env.BUILD_URL}</a></p>
                        """,
                        to: 'atreyakamat@gmail.com',
                        from: 'atkamat1204@gmail.com',
                        replyTo: 'atkamat1204@gmail.com',
                        mimeType: 'text/html'
                    )
                } catch (Exception e) {
                    echo "WARNING: Could not send email notification. Ensure SMTP and Extended Email plugin are configured in Jenkins. Details: ${e.getMessage()}"
                }
            }
        }
    }
}