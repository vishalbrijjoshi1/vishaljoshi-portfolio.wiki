
Built a complete CI/CD pipeline deploying a sample app to AWS EKS automatically! 🚀



Jenkins auto-triggered from GitHub

Terraform provisions EKS cluster

Kubernetes deploys sample app

End-to-end automation in ~2 hours

📋 Prerequisites (10 mins)
text
✅ AWS account (Free Tier eligible)
✅ GitHub account
✅ Local machine with Terraform + AWS CLI
✅ Jenkins EC2 (t3.micro, Ubuntu 22.04)
🚀 Step-by-Step Guide
1. Terraform Infrastructure (30 mins)
Create main.tf for EKS cluster:

text
provider "aws" {
  region = "us-east-1"
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"
  
  cluster_name    = "demo-eks"
  cluster_version = "1.29"
  
  vpc_id     = "vpc-0a1b2c3d4e5f6g7h8"  # Your VPC
  subnet_ids = ["subnet-xxx", "subnet-yyy"]
  
  eks_managed_node_groups = {
    demo = {
      desired_size = 2
      instance_types = ["t3.medium"]
      min_size     = 1
      max_size     = 3
    }
  }
}
bash
terraform init
terraform plan
terraform apply
2. Jenkins Server Setup (20 mins)
bash
# On Ubuntu EC2
sudo apt update && sudo apt install -y openjdk-17-jre

# Install Jenkins
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update && sudo apt install -y jenkins

sudo systemctl start jenkins
sudo systemctl enable jenkins
Admin Password: sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Install Plugins:

Pipeline

Docker Pipeline

Terraform

AWS Credentials

GitHub

3. Jenkins Pipeline (Jenkinsfile)
groovy
pipeline {
    agent any
    
    environment {
        AWS_REGION = 'us-east-1'
        TF_VAR_cluster_name = 'demo-eks'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourusername/jenkins-terraform-cicd-demo.git'
            }
        }
        
        stage('Terraform Plan') {
            steps {
                sh 'terraform init'
                sh 'terraform plan -var-file=tfvars/dev.tfvars'
            }
        }
        
        stage('Terraform Apply') {
            when { branch 'main' }
            steps {
                sh 'terraform apply -auto-approve -var-file=tfvars/dev.tfvars'
            }
        }
        
        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f k8s/'
                sh 'kubectl rollout status deployment/demo-app'
            }
        }
    }
    
    post {
        always {
            sh 'terraform destroy -auto-approve || true'
        }
    }
}
4. Kubernetes Manifests (k8s/deployment.yaml)
text
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
      - name: demo-app
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-app-svc
spec:
  selector:
    app: demo-app
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
5. Test the Pipeline (10 mins)
text
1. Push code to GitHub main branch
2. Jenkins auto-triggers via webhook
3. Terraform creates EKS cluster
4. App deploys automatically
5. Get LoadBalancer URL: kubectl get svc
📁 Repository Structure
text
jenkins-terraform-cicd-demo/
├── Jenkinsfile
├── main.tf
├── tfvars/
│   └── dev.tfvars
├── k8s/
│   └── deployment.yaml
└── README.md
🎉 Results
✅ Zero-touch deployments
✅ Infrastructure as Code
✅ Auto-scaling EKS
✅ Production-ready pipeline

🔗 Resources
[Terraform EKS Module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)

[Jenkins Docker Image](https://hub.docker.com/_/jenkins)

[Fork this repo](https://github.com/yourusername/jenkins-terraform-cicd-demo)

Need DevOps help? DM me for freelance consulting! #DevOps #CI_CD #Terraform #AWS #Kubernetes