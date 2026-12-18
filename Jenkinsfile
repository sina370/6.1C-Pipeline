pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Task: Install the application dependencies (FastAPI, LangGraph and the LLM client library) with uv from the uv.lock file"
                echo "Task: Build a Docker image of the FastAPI application and LangGraph agent, and push it to the container registry (Amazon ECR)"
                echo "Tools: uv and Docker"
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo "Task: Run unit tests on each LangGraph node, the agent tools and the prompt templates, using a fake LLM that returns fixed answers so results are repeatable"
                echo "Task: Run integration tests that call the FastAPI endpoints and check the full LangGraph agent workflow runs from request to response, using the non-production LLM"
                echo "Tools: pytest (unit tests) and pytest with FastAPI TestClient (integration tests)"
            }
        }
        stage('Code Analysis') {
            steps {
                echo "Task: Analyse the Python code of the API and the LangGraph agent for bugs, maintainability issues, duplicated code and complexity, to ensure it meets industry standards"
                echo "Tool: SonarQube"
            }
        }
        stage('Security Scan') {
            steps {
                echo "Task: Scan the application code and its Python dependencies for known vulnerabilities"
                echo "Task: Check the code for security issues such as hard-coded LLM API keys"
                echo "Tool: Snyk"
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo "Task: Pull the Docker image from Amazon ECR and run it on the staging server, with the staging configuration and the non-production LLM API key"
                echo "Task: Confirm the API health check endpoint responds"
                echo "Tool: AWS EC2 (staging instance)"
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo "Task: Send test requests to the API endpoints on the staging server and check the non-production LLM responses and the LangGraph agent tool calls work end to end in a production-like environment"
                echo "Tool: Postman (Newman)"
            }
        }
        stage('Deploy to Production') {
            steps {
                echo "Task: Pull the same Docker image that passed staging from Amazon ECR and run it on the production server, with the production configuration and the production LLM API key"
                echo "Tool: AWS EC2 (production instance)"
            }
        }
    }
}
