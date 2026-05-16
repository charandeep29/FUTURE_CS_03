# API Security Risk Analysis Report

## Project Overview
This project demonstrates basic API security testing using Postman and public APIs.

The assessment focuses on:
- Authentication testing
- Input validation testing
- API request/response analysis
- Basic security risk identification

---

# Tools Used

- Postman
- JSONPlaceholder API
- ReqRes API

---

# API Endpoints Tested

## 1. GET Users Endpoint

Endpoint:
https://jsonplaceholder.typicode.com/users

Method:
GET

Purpose:
Retrieve user data from the API.

### Observation
The endpoint successfully returned user information in JSON format.

### Security Notes
- Publicly accessible endpoint
- No authentication required
- Data exposure risk exists if sensitive data is returned

---

## 2. POST Create Endpoint

Endpoint:
https://jsonplaceholder.typicode.com/posts

Method:
POST

Purpose:
Test API data submission behavior.

### Payload Used

```json
{
  "title": "API Security Test",
  "body": "Testing POST request",
  "userId": 1
}