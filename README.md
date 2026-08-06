# AWS Cloud Data Engineering End-to-End Project

## Overview

This project demonstrates an end-to-end AWS Cloud Data Engineering pipeline that automatically processes CSV data using AWS services.

The workflow starts by uploading a CSV file to Amazon S3. An S3 event triggers an AWS Lambda function (deployed using a Docker container image). The Lambda function cleans and transforms the data using Python (Pandas) and loads the processed data into an Amazon RDS MySQL database. The final data is verified using MySQL Workbench.

## AWS Services Used

* Amazon EC2
* Amazon S3
* AWS Lambda
* Amazon ECR
* Amazon RDS (MySQL)
* IAM Roles
* Amazon VPC
* Security Groups
* Amazon CloudWatch

## Technologies Used

* Python
* Docker
* Pandas
* SQLAlchemy
* PyMySQL
* Shell Scripting
* MySQL Workbench

## Project Workflow

1. Upload CSV file to Amazon S3.
2. Amazon S3 triggers AWS Lambda.
3. Lambda reads the CSV file.
4. Data is cleaned and transformed using Python.
5. Processed data is inserted into Amazon RDS MySQL.
6. Data is verified using MySQL Workbench.

## Project Result

* Successfully processed and loaded **75,706 records** into the `clean_transaction` table.
* Verified the data using MySQL Workbench.
* Successfully implemented an end-to-end AWS data pipeline.

## Repository Structure

```text
.
├── Dockerfile
├── lambda_function.py
├── requirements.txt
└── screenshots/
```

## Screenshots

The repository includes screenshots of:

* Amazon S3 Bucket
* AWS Lambda Function
* Amazon CloudWatch Logs
* Amazon RDS MySQL
* MySQL Workbench Table
* Record Count (75,706)
* Sample Data

## Author

**Shahnawaz Malik**

AWS DevOps Engineer
