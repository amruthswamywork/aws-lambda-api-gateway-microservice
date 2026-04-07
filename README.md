# aws-lambda-api-gateway-microservice
Production-ready serverless REST API built using AWS Lambda and API Gateway with infrastructure automation, monitoring, and DevOps best practices
# aws-lambda-api-gateway-microservice
Production-ready serverless REST API built using AWS Lambda and API Gateway with infrastructure automation, monitoring, and DevOps best practices


# 🚀 AWS Lambda + API Gateway Serverless API

A production-ready serverless REST API built using AWS Lambda and Amazon API Gateway. This project demonstrates cloud-native architecture, DevOps practices, and infrastructure automation.

---

## 📌 Project Overview

This project showcases how to build and deploy a scalable, highly available serverless API using AWS services.

### ✅ Key Features
- Serverless REST API using AWS Lambda
- API exposure via Amazon API Gateway
- Event-driven architecture
- Scalable and cost-efficient design
- IAM-based secure access
- Logging & monitoring with CloudWatch

---

## 🏗️ Architecture

Client → API Gateway → Lambda Function → Response

---

## 🛠️ Tech Stack

- **Cloud Provider:** AWS
- **Compute:** AWS Lambda
- **API Management:** Amazon API Gateway
- **Monitoring:** Amazon CloudWatch
- **IAM:** Role-based access control
- **Infrastructure (Optional):** Terraform / AWS CLI

---

---

## ⚙️ Setup & Deployment

### 🔹 Prerequisites
- AWS CLI configured
- IAM permissions for Lambda & API Gateway

### 🔹 Steps

1. Clone the repository
```bash
git clone https://github.com/<your-username>/aws-lambda-api-gateway-microservice.git
cd aws-lambda-api-gateway-microservice


Zip Lambda function
zip lambda.zip lambda_function.py
Create Lambda function
aws lambda create-function \
--function-name my-function \
--runtime python3.9 \
--handler lambda_function.lambda_handler \
--zip-file fileb://lambda.zip \
--role <IAM_ROLE_ARN>
Create API Gateway and integrate Lambda

🔐 Security Best Practices
Use IAM roles instead of hardcoded credentials
Enable API Gateway throttling
Use environment variables securely
Apply least privilege principle

📊 Monitoring & Logging
Logs available in CloudWatch
Enable X-Ray for tracing (optional)

🚀 Future Enhancements
CI/CD pipeline using GitHub Actions
Terraform for full infrastructure automation
Custom domain with HTTPS
Authentication using Cognito / JWT

📌 Use Case

Ideal for:

Backend APIs
Microservices architecture
Event-driven applications
👨‍💻 Author

Amruth Swamy

GitHub: https://github.com/amruthswamywork
Portfolio: https://amruthswamywork.github.io/Amruthswamy_Cloud-DevOps-S
LinkedIn: https://www.linkedin.com/in/amruthswamycp079
