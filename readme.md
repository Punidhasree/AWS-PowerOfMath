# Power of Math - AWS Serverless Application

A serverless web application that calculates exponential values (base to the power of exponent) using AWS services and stores the results in a database.

## 🚀 Application Overview

Power of Math is a full-stack serverless application that demonstrates the integration of multiple AWS services to create a functional web calculator. Users can input a base number and an exponent, and the application will calculate the result while storing it in a database for record-keeping.

## 🏗️ Architecture

The application follows a serverless architecture pattern using the following AWS services:

```
Frontend (HTML/JS) → API Gateway → Lambda Function → DynamoDB
                                        ↓
                                       IAM 
```

### Components:

- **API Gateway**: RESTful API endpoint for handling HTTP requests
- **Lambda Function**: Python-based serverless compute for mathematical operations
- **DynamoDB**: NoSQL database for storing calculation results
- **IAM**: Identity and Access Management for secure service permissions
- **AWS Amplify**:  web hosting and deployment

## 📁 Project Structure

```
power-of-math/
├── frontend/
│   └── index.html          # Frontend application
├── lambda/
│   └── lambda_function.py  # Lambda function code
├── README.md              # This documentation
└── architecture.png       # Architecture diagram (optional)
```

### AWS Services
- **AWS Amplify**: Frontend hosting
- **AWS Lambda**: Serverless functions
- **Amazon DynamoDB**: NoSQL database
- **Amazon API Gateway**: API management
- **AWS IAM**: Access management

## 🔧 Setup and Deployment

### Prerequisites
- AWS Account with appropriate permissions
- AWS CLI configured
- Basic knowledge of AWS services

### Step 1: DynamoDB Table Setup
1. Create a DynamoDB table named `PowerOfMathDB`
2. Set primary key as `ID` (String)
3. Use default settings for other configurations

### Step 2: Lambda Function Deployment
1. Create a new Lambda function with Python 3.9+ runtime
2. Copy the code from `lambda_function.py`
3. Set up the following environment:
   - Runtime: Python 3.9 or later
   - Handler: `lambda_function.lambda_handler`
4. Configure timeout to 30 seconds (recommended)

### Step 3: IAM Permissions
Create an IAM role for the Lambda function with the following policies:
- `AWSLambdaBasicExecutionRole`
- Custom policy for DynamoDB access:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:PutItem",
                "dynamodb:GetItem",
                "dynamodb:UpdateItem",
                "dynamodb:DeleteItem"
            ],
            "Resource": "arn:aws:dynamodb:*:*:table/PowerOfMathDB"
        }
    ]
}
```

### Step 4: API Gateway Configuration
1. Create a new REST API in API Gateway
2. Create a resource and method (POST)
3. Set up Lambda proxy integration
4. Enable CORS for web browser access
5. Deploy the API to a stage (e.g., "Dev")
6. Note the API endpoint URL

### Step 5: Frontend Deployment
1. Update the API endpoint URL in the frontend JavaScript code
2. Create a new Amplify app
3. Upload the HTML file or connect to a Git repository
4. Deploy the application


## 🔌 API Documentation


### Request Format
```json
{
    "base": "2",
    "exponent": "3"
}
```

### Response Format
```json
{
    "statusCode": 200,
    "body": "\"Your result is 8.0\""
}
```





