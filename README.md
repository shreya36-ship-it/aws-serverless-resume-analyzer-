# AWS Serverless Resume Analyzer

## Overview
This project is a serverless application built using AWS S3 and AWS Lambda.
It automatically analyzes uploaded resumes, extracts technical skills,
and predicts a suitable job role.

## Architecture
User uploads resume → S3 Event Trigger → AWS Lambda → JSON output in S3

## Technologies Used
- AWS S3
- AWS Lambda (Python)
- IAM
- AWS Free Tier

## How It Works
1. Upload a resume (.txt) to the S3 bucket
2. Lambda function is triggered automatically
3. Skills are extracted using keyword matching
4. Job role is predicted and stored as a JSON file

## Cost
This project runs completely under AWS Free Tier with zero cost.

## Author
Shreya princy
