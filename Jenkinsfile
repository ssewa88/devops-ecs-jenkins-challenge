pipeline {
  agent any

  environment {
    AWS_REGION     = "us-east-1"
    AWS_ACCOUNT_ID = "305601180466"

    ECR_FRONTEND   = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/challenge-frontend"
    ECR_BACKEND    = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/challenge-backend"

    ECS_CLUSTER    = "devops-ecs-jenkins-cluster"
    ECS_FRONTEND_SVC = "devops-ecs-jenkins-frontend-svc"
    ECS_BACKEND_SVC  = "devops-ecs-jenkins-backend-svc"
  }

  stages {
    stage("Checkout") {
      steps {
        checkout scm
      }
    }

    stage("ECR Login") {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION \
          | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
        '''
      }
    }

    stage("Build Images") {
      steps {
        sh '''
          docker build -t challenge-backend:latest ./backend
          docker build -t challenge-frontend:latest ./frontend
        '''
      }
    }

    stage("Tag & Push Images") {
      steps {
        sh '''
          docker tag challenge-backend:latest  $ECR_BACKEND:latest
          docker tag challenge-frontend:latest $ECR_FRONTEND:latest

          docker push $ECR_BACKEND:latest
          docker push $ECR_FRONTEND:latest
        '''
      }
    }

    stage("Deploy to ECS") {
      steps {
        sh '''
          aws ecs update-service --region $AWS_REGION --cluster $ECS_CLUSTER --service $ECS_BACKEND_SVC --force-new-deployment
          aws ecs update-service --region $AWS_REGION --cluster $ECS_CLUSTER --service $ECS_FRONTEND_SVC --force-new-deployment
        '''
      }
    }
  }
}
