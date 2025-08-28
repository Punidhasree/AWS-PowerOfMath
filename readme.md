# Power of Math - AWS Serverless Application

A serverless web application that calculates exponential values (base to the power of exponent) using AWS services and stores the results in a database.

## 🚀 Application Overview

Power of Math is a full-stack serverless application that demonstrates the integration of multiple AWS services to create a functional web calculator. Users can input a base number and an exponent, and the application will calculate the result while storing it in a database for record-keeping.

## 🏗️ Architecture

The application follows a serverless architecture pattern using the following AWS services:

```
Frontend (HTML/JS) → API Gateway → Lambda Function → DynamoDB
                                        ↓
                                   CloudWatch Logs
```

### Components:

- **Frontend**: Static HTML/CSS/JavaScript hosted on AWS Amplify
- **API Gateway**: RESTful API endpoint for handling HTTP requests
- **Lambda Function**: Python-based serverless compute for mathematical operations
- **DynamoDB**: NoSQL database for storing calculation results
- **IAM**: Identity and Access Management for secure service permissions
- **AWS Amplify**: Static web hosting and deployment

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

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Structure and content
- **CSS3**: Styling with custom color scheme
- **JavaScript (ES6)**: Client-side logic and API calls
- **Fetch API**: HTTP requests to backend

### Backend
- **Python 3.9+**: Lambda runtime
- **AWS Lambda**: Serverless compute
- **DynamoDB**: Database storage
- **API Gateway**: REST API management

### AWS Services
- **AWS Amplify**: Frontend hosting
- **AWS Lambda**: Serverless functions
- **Amazon DynamoDB**: NoSQL database
- **Amazon API Gateway**: API management
- **AWS IAM**: Access management

## 🎯 Features

- **Real-time Calculations**: Instant exponential calculations
- **Data Persistence**: All results stored in DynamoDB
- **Responsive Design**: Clean, modern UI with custom styling
- **Error Handling**: Built-in error management and logging
- **Serverless Architecture**: Scalable and cost-effective
- **RESTful API**: Standard HTTP POST requests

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

## 📊 Database Schema

### PowerOfMathDB Table Structure

| Field | Type | Description |
|-------|------|-------------|
| ID | String (Primary Key) | The calculated result as string |
| LatestGreetingTime | String | Timestamp when calculation was performed |

## 🔌 API Documentation

### Endpoint
```
POST https://fp0b95463e.execute-api.eu-north-1.amazonaws.com/Dev
```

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

### Error Handling
- Invalid input types will result in server errors
- Network errors are caught and logged in browser console

## 🎨 Frontend Features

### Styling
- **Color Scheme**: 
  - Background: `#222629` (Dark gray)
  - Primary: `#86C232` (Green)
  - Text: `#FFFFFF` (White)
- **Typography**: System UI font family
- **Responsive Elements**: Form inputs and buttons

### JavaScript Functionality
- Input validation
- API integration using Fetch API
- Error handling with try-catch
- User feedback through alerts

## 📝 Usage Instructions

1. **Access the Application**: Navigate to your Amplify app URL
2. **Enter Values**: 
   - Input a base number in the first field
   - Input an exponent in the second field
3. **Calculate**: Click the "CALCULATE" button
4. **View Result**: The result will be displayed in an alert popup
5. **Data Storage**: Results are automatically saved to DynamoDB

### Example Calculations
- Base: `2`, Exponent: `3` → Result: `8.0`
- Base: `5`, Exponent: `2` → Result: `25.0`
- Base: `10`, Exponent: `0` → Result: `1.0`

## 🔍 Monitoring and Logging

### CloudWatch Integration
- Lambda function automatically logs to CloudWatch
- Monitor function invocations, duration, and errors
- Set up alarms for error rates or performance issues

### DynamoDB Monitoring
- Track read/write capacity units
- Monitor item count and table size
- Set up CloudWatch alarms for capacity issues

## 🚦 Troubleshooting

### Common Issues

1. **CORS Errors**
   - Ensure CORS is enabled on API Gateway
   - Check that proper headers are included

2. **Lambda Timeout**
   - Increase timeout settings in Lambda configuration
   - Currently set to 30 seconds (recommended)

3. **DynamoDB Access Denied**
   - Verify IAM role has correct permissions
   - Check DynamoDB table name matches code

4. **API Gateway 500 Errors**
   - Check Lambda function logs in CloudWatch
   - Verify request format matches expected structure

## 📈 Future Enhancements

- [ ] Add input validation on frontend
- [ ] Implement error messages instead of alerts
- [ ] Add calculation history display
- [ ] Support for decimal inputs
- [ ] Add more mathematical operations
- [ ] Implement user authentication
- [ ] Add data visualization for results
- [ ] Mobile-responsive improvements

## 💰 Cost Considerations

This serverless architecture is cost-effective for low to moderate traffic:

- **Lambda**: Pay per request and execution time
- **DynamoDB**: Pay per read/write operations
- **API Gateway**: Pay per API call
- **Amplify**: Free tier available for small applications

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 📧 Support

For questions or issues:
1. Check AWS CloudWatch logs
2. Review API Gateway and Lambda configurations
3. Verify DynamoDB table setup
4. Check IAM permissions

---

**Built with ❤️ using AWS Serverless Services**