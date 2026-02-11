🚀 DevOps Tech Challenge 1
                    ┌──────────────────────────┐
                    │        Developer         │
                    │     (Git Push to main)   │
                    └─────────────┬────────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │        GitHub Repo       │
                    │  devops-ecs-jenkins-...  │
                    └─────────────┬────────────┘
                                  │ Webhook
                                  ▼
                    ┌──────────────────────────┐
                    │   Jenkins (EC2 - Ubuntu) │
                    │   Pipeline-as-Code       │
                    └─────────────┬────────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │      Docker Engine       │
                    │  Build Backend & Frontend│
                    └─────────────┬────────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │      Amazon ECR          │
                    │  Container Registry      │
                    └─────────────┬────────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │      Amazon ECS          │
                    │      (Fargate)           │
                    └─────────────┬────────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │  Application Load Balancer │
                    └─────────────┬────────────┘
                                  │
                                  ▼
                            🌐 End Users
CI/CD Pipeline with Jenkins, Docker, ECR & ECS (Fargate)

This project demonstrates a complete end-to-end DevOps workflow:

✅ Jenkins running on EC2

✅ Docker image builds

✅ Push images to AWS ECR

✅ Deploy to ECS Fargate

✅ GitHub Webhook for automatic deployments

🏗️ Architecture Overview

GitHub → Jenkins (EC2) → Docker Build → ECR → ECS Fargate → ALB

1️⃣ Launch Jenkins on EC2
Launch EC2 Instance

AMI: Ubuntu

Instance Type: t2.micro

Open inbound ports:

22 (SSH)

8080 (Jenkins UI)

Connect to EC2
ssh -i your-key.pem ubuntu@<EC2-Public-IP>

2️⃣ Install Jenkins
Install Java
sudo apt update
sudo apt install openjdk-17-jdk -y

Add Jenkins Repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.gpg > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

Install Jenkins
sudo apt update
sudo apt install jenkins -y

Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

3️⃣ Install Docker on EC2
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker


Allow Jenkins to use Docker:

sudo usermod -aG docker jenkins
sudo systemctl restart jenkins

4️⃣ Access Jenkins UI

Open in browser:

http://<EC2-Public-IP>:8080


Get initial password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword


Install suggested plugins.

5️⃣ Configure Jenkins Pipeline
Create Pipeline Job

New Item → Pipeline

Select Pipeline script from SCM

SCM: Git

Repository URL:

https://github.com/ssewa88/devops-ecs-jenkins-challenge.git


Branch: main

Script Path:

Jenkinsfile

6️⃣ ECR Login & Image Push (Inside Jenkinsfile)
ECR Login
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin \
305601180466.dkr.ecr.us-east-1.amazonaws.com

Build Docker Images
docker build -t challenge-backend:latest ./backend
docker build -t challenge-frontend:latest ./frontend

Tag Images
docker tag challenge-backend:latest \
305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-backend:latest

docker tag challenge-frontend:latest \
305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-frontend:latest

Push Images
docker push 305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-backend:latest
docker push 305601180466.dkr

and the reason for each step

Perfect 👏🏾 Gabriel — this version includes what you did + why you did it, written clean and simple for GitHub.

You can replace your current README with this.

🚀 DevOps Tech Challenge 1
CI/CD Pipeline with Jenkins, Docker, ECR & ECS (Fargate)

This project demonstrates a complete end-to-end CI/CD pipeline:

✅ Jenkins running on EC2

✅ Docker image builds

✅ Push images to AWS ECR

✅ Deploy to ECS Fargate

✅ GitHub Webhook for automatic deployments

🏗️ Architecture Overview

GitHub → Jenkins (EC2) → Docker Build → ECR → ECS Fargate → ALB

1️⃣ Launch EC2 for Jenkins
Why?

Jenkins needs a server to run on.
We launch an EC2 instance to host Jenkins and act as our CI/CD engine.

Steps
Launch EC2

AMI: Ubuntu

Instance Type: t2.micro

Security Group:

22 (SSH access)

8080 (Jenkins UI access)

Connect to EC2
ssh -i your-key.pem ubuntu@<EC2-Public-IP>


Why?
To install and configure Jenkins directly on the server.

2️⃣ Install Jenkins
Why?

Jenkins automates our build, test, and deployment process.

Install Java (Required by Jenkins)
sudo apt update
sudo apt install openjdk-17-jdk -y


Why?
Jenkins runs on Java, so Java must be installed first.

Add Jenkins Repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.gpg > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null


Why?
This allows Ubuntu to download Jenkins from the official source.

Install Jenkins
sudo apt update
sudo apt install jenkins -y


Why?
Installs the Jenkins service.

Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins


Why?

start runs Jenkins

enable ensures Jenkins starts automatically after reboot

3️⃣ Install Docker on EC2
Why?

Jenkins must build Docker images before pushing them to ECR.

Install Docker
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker

Allow Jenkins to Use Docker
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins


Why?
By default Jenkins cannot run Docker commands.
We add Jenkins to the Docker group to fix permission issues.

4️⃣ Access Jenkins UI
Why?

To configure pipelines and connect GitHub.

Open in browser:

http://<EC2-Public-IP>:8080


Get unlock password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword


Install suggested plugins.

5️⃣ Create Jenkins Pipeline Job
Why?

Pipeline-as-Code ensures deployments are automated using a Jenkinsfile stored in GitHub.

Configure Pipeline

New Item → Pipeline

Pipeline script from SCM

SCM: Git

Repo:

https://github.com/ssewa88/devops-ecs-jenkins-challenge.git


Branch: main

Script Path:

Jenkinsfile

6️⃣ ECR Login (Inside Jenkinsfile)
Why?

ECR is a private Docker registry.
Jenkins must authenticate before pushing images.

aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin \
305601180466.dkr.ecr.us-east-1.amazonaws.com

7️⃣ Build Docker Images
Why?

Containers package the application and dependencies together.

docker build -t challenge-backend:latest ./backend
docker build -t challenge-frontend:latest ./frontend

8️⃣ Tag Docker Images
Why?

Docker images must be tagged with the ECR repository URL before pushing.

docker tag challenge-backend:latest \
305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-backend:latest

docker tag challenge-frontend:latest \
305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-frontend:latest

9️⃣ Push Images to ECR
Why?

ECS pulls container images from ECR during deployment.

docker push 305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-backend:latest
docker push 305601180466.dkr.ecr.us-east-1.amazonaws.com/challenge-frontend:latest

🔟 Deploy to ECS
Why?

ECS Fargate runs our containers without managing servers.

Force new deployment:

aws ecs update-service \
  --region us-east-1 \
  --cluster devops-ecs-jenkins-cluster \
  --service devops-ecs-jenkins-backend-svc \
  --force-new-deployment

aws ecs update-service \
  --region us-east-1 \
  --cluster devops-ecs-jenkins-cluster \
  --service devops-ecs-jenkins-frontend-svc \
  --force-new-deployment


This tells ECS:

“Pull the latest image and redeploy the service.”

1️⃣1️⃣ GitHub Webhook Setup
Why?

To automatically trigger Jenkins when code is pushed.

In GitHub:

Settings → Webhooks

Add webhook

Payload URL:

http://<EC2-Public-IP>:8080/github-webhook/


Content type: application/json

Event: Just the push event

Now every git push triggers the pipeline automatically.

✅ Final Result

✔ Code push to GitHub
✔ Jenkins builds Docker images
✔ Images pushed to ECR
✔ ECS redeploys automatically
✔ Application live behind ALB

🧠 What This Demonstrates

CI/CD automation

Docker containerization

AWS ECR usage

ECS Fargate deployment

Infrastructure integration

Production-style DevOps workflowThis is not an exhaustive list of extra features that could be added to this code challenge. At the end of the day, this section is for you to demonstrate any skills you want to show that’s not captured in the core requirement.
