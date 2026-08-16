## Agentic-Chatbot-Using-LangGraph
## Agentic-Chatbot-app-CICD-Deployment-with-Github-Actions-on-AWS

## Description : About the Deployment
   1. Build docker image of the source code
   2. Push your docker image to docker hub
   3. launch your ec2
   4. pull your image from docker hub in ec2
   5. launch your docker image ec2

## 1. Login to AWS console

## 2. Create IAM user for deployment
    #Policy:
    1. AmazonEC2FullAccess

## 3. Create EC2 machine (UBUNTU)

## 4. Open EC2 and Install docker in EC2 Machine:
     # Optional 
     1) sudo apt-get update -y
     2) sudo apt-get upgrade 
     
    #Install Docker
     3) curl -fsSL https://get.docker.com -o get-docker.sh
     4) sudo sh get-docker.sh
     5) sudo usermod -aG docker ubuntu
     6) newgrp docker
    N.B do port mapping to port 8501

## 5. Configure EC2 as self-hosted runner:
     1) setting -> actions -> runner -> new self hosted runner -> choose os -> then run command one by one

## 6. How to add secret keys to Github Actions:
   REGISTRY=docker.io
   DOCKER_USERNAME = your_dockerhub_username
   DOCKER_PASSWORD= your_dockerhub_access_token
   IMAGE_NAME= agentic_chatbot
   AWS_ACCESS_KEY_ID = your_aws_access_key
   AWS_SECRET_ACCESS_KEY = your_aws_secret_key
   AWS_REGION = us-east-1
   OPENAI_API_KEY = your_openai_api_key
   TAVILY_API_KEY = your_tavily_api_key
   OPENWEATHER_API_KEY = your_openweather-api_key
   GOOGLE_API_KEY = your_google_api_key
   LANGSMITH_TRACING = true
   LANGSMITH_ENDPOINT = https://api.smith.langchain.com
   LANGSMITH_API_KEY = your_langsmith_api_key
   LANGSMITH_PROJECT = agentic_chatbot_project
   OPENROUTER_API_KEY = your_openrouter_key
   