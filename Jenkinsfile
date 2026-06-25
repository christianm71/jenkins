pipeline {
    // 1. Define where the pipeline will run. 'any' means any available agent/node.
    agent any 

    // 2. Global environment variables used across all stages
    environment {
        APP_NAME = "MyAwesomeApp"
        DEPLOY_ENV = "Staging"
    }

    // 3. Parameters allow you to trigger the build with manual input
    parameters {
        string(name: 'VERSION', defaultValue: '1.0.0', description: 'Version to deploy')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Do you want to run tests?')
    }

    stages {
        // STAGE 1: Checkout (Implicitly happens if using SCM, but added here for clarity)
        stage('Checkout') {
            steps {
                echo "Checking out code from repository..."
                checkout scm
            }
        }

        // STAGE 2: Build
        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME} version ${params.VERSION}..."
                // Replace the line below with your actual build command (e.g., mvn clean package, npm run build)
                sh 'echo "Running build commands here..." && sleep 2'
            }
        }

        // STAGE 3: Test (Conditional stage based on the parameter)
        stage('Test') {
            when {
                expression { return params.RUN_TESTS }
            }
            steps {
                echo "Executing unit tests..."
                // Replace with your actual test command (e.g., mvn test, pytest, npm test)
                sh 'echo "Running tests... All tests passed!" && sleep 2'
            }
        }

        // STAGE 4: Deploy
        stage('Deploy') {
            steps {
                echo "Deploying ${env.APP_NAME} to ${env.DEPLOY_ENV}..."
                // Replace with your deployment script (e.g., ansible-playbook, kubectl apply, scp)
                sh 'echo "Deploying to server... Success!" && sleep 2'
            }
        }
    }

    // 4. Post-execution block: Runs after the stages complete
    post {
        always {
            echo "Pipeline finished. Cleaning up workspace..."
        }
        success {
            echo "Build Successful! 🚀"
        }
        failure {
            echo "Build Failed! ❌ Please check the logs."
        }
    }
}
