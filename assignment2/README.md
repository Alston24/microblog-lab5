# Assignment 2 — DynamoDB CRUD

## Overview

Assignment 2 implements a Flask web application using Amazon DynamoDB as the NoSQL database.

The application demonstrates all required CRUD operations:

- Create
- Read
- Update
- Delete

## Architecture

Browser
→ EC2 Security Group
→ Nginx :8080
→ Gunicorn :5000
→ Flask
→ EC2 IAM Role
→ Amazon DynamoDB

## AWS Resources

- EC2 Instance
- Amazon DynamoDB
- IAM Role: Assignment2-DynamoDB-EC2-Role
- DynamoDB Table: Assignment2Items
- AWS Region: eu-north-1

## DynamoDB Datatypes

The application demonstrates five DynamoDB attribute types:

1. String (S)
2. Number (N)
3. Boolean (BOOL)
4. List (L)
5. Map (M)

## CRUD Operations

### Create
Users can create a new item through the web interface.

### Read
The application displays items stored in DynamoDB.

### Update
Existing items can be edited and updated.

### Delete
Existing items can be deleted.

## Security

The EC2 instance accesses DynamoDB using its IAM role.

No AWS access keys or credentials are stored in the application.

## Application URL

http://YOUR-EC2-PUBLIC-IP:8080
