# Restful-Booker API Testing Project (Postman)

## 📌 Project Overview
This project focuses on API testing of the **Restful-Booker** application using **Postman**.  
The purpose of this project is to validate different REST APIs by performing functional testing, authentication handling, and response validation.

API Documentation Reference:  
https://restful-booker.herokuapp.com/apidoc

---

## 🧰 Tools & Technologies Used
- Postman
- REST API
- HTTP Methods (GET, POST, PUT, PATCH, DELETE)
- JSON
- Git & GitHub

---

## 📂 Project Structure
Postman-API-Project
│
├── collections
│ └── Restful-Booker.postman_collection.json
│
├── environments
│ └── Restful-Booker.postman_environment.json
│
├── docs
│ └── API_Test_Cases.xlsx
│
├── screenshots
│ └── api-response.png
│
└── README.md

---

## 🔗 APIs Covered
- Create Booking
- Get Booking IDs
- Get Booking by ID
- Update Booking
- Partial Update Booking
- Delete Booking
- Authentication (Token generation)

---

## 🔐 Authentication
- Token-based authentication is used
- Auth token is generated using **POST /auth**
- Token is stored as an environment variable and reused in secured APIs

---

## 🧪 Testing Types Performed
- Functional Testing
- Smoke Testing
- Regression Testing
- Positive & Negative Testing
- Response Validation
- Status Code Validation

---

## 🧾 Assertions Used
- Status code validation
- Response body validation
- JSON key verification
- Dynamic variable handling using environment variables

---

## ▶️ How to Run the Project
1. Clone or download the repository
2. Open Postman
3. Import the **Collection**
4. Import the **Environment**
5. Select the environment
6. Run APIs individually or using **Collection Runner**

---

## 📈 Sample Status Codes Validated
- 200 OK
- 201 Created
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found

---

## 🎯 Key Learning Outcomes
- Hands-on API testing using Postman
- Understanding RESTful principles
- Token-based authentication handling
- Writing assertions in Postman
- Managing environments and variables
- Version control using GitHub

---

## 👤 Author
**Created by: Ananya Rawte**

---

## 📌 Notes
This project is created for learning and practice purposes and follows real-world API testing standards.


