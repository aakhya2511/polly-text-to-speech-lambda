# Serverless Text-to-Speech Pipeline using AWS Polly

A fully serverless pipeline that converts uploaded text files into speech using AWS Lambda, Amazon Polly, and Amazon S3.

---

## Overview

This project automates text-to-speech conversion:

- Upload a `.txt` file to an S3 bucket  
- Lambda function is triggered automatically  
- Text is processed using Amazon Polly  
- Generated audio is stored as an `.mp3` file in another S3 bucket  

---

## Architecture

User Upload (TXT)
        |
S3 Input Bucket (Trigger)
        |
AWS Lambda Function
        |
Amazon Polly (Text ? Speech)
        |
S3 Output Bucket (MP3 File)

---

## Tech Stack

- AWS Lambda - Serverless compute
- Amazon Polly - Text-to-speech conversion
- Amazon S3 - Storage (input/output)
- IAM Roles - Permissions management
- Python (boto3) - AWS SDK

---

## Project Structure

polly-text-to-speech-lambda/
 lambda_function.py
 README.md
 .gitignore
 requirements.txt
 sample-event.json

---

## Setup & Deployment

### 1. Create S3 Buckets

- polly-input-text-files for uploading `.txt` files  
- polly-output-audio-bucket for storing `.mp3` output  

---

### 2. Create IAM Role for Lambda

Attach these policies:

- AmazonPollyFullAccess
- AmazonS3FullAccess
- AWSLambdaBasicExecutionRole

---

### 3. Create Lambda Function

- Runtime: Python 3.14
- Handler: lambda_function.lambda_handler  
- Upload lambda_function.py  

---

### 4. Configure S3 Trigger

- Go to input bucket - Properties - Event Notifications  
- Add trigger:
  - Event: Object Created (PUT)
  - Destination: Lambda function  

---

### 5. Test the Pipeline

Upload the `test.txt` file in the input S3 bucket.

---

## Output

An audio file will be generated like:

speech-1712345678901.mp3

Stored in:

polly-output-audio-bucket

---

## Key Features

- Fully serverless architecture  
- Event-driven pipeline  
- Automatic text-to-speech conversion  
- Scalable and cost-efficient  
- Minimal infrastructure management  

---

## Error Handling

- Decodes S3 object keys properly  
- Validates Polly response  
- Logs errors to CloudWatch  

---

## Security Notes

- Uses IAM roles (no hardcoded credentials)  
- Can be improved with least-privilege policies  

---

## Future Improvements

- Restrict processing to `.txt` files only  
- Support multiple Polly voices  
- Add API Gateway for manual trigger  
- Add SNS notifications  
- Add Terraform / AWS SAM deployment  

---

## Example Flow

1. Upload example.txt  
2. Lambda triggers automatically  
3. Polly converts text  
4. MP3 file is generated and stored  

---

## Author

Built to demonstrate serverless architecture using AWS Lambda, S3, and Polly.
