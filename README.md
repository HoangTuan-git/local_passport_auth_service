# Postman Testing Guide

## 1) Setup and run
- Requirements: Node.js and MongoDB running locally.
- Install dependencies: npm install
- Start server: node app.js
- Server URL: http://localhost:3000
- MongoDB URI: mongodb://127.0.0.1:27017/passport_local_demo

## 2) Base URL and headers
- Auth base URL: http://localhost:3000/auth
- Send JSON: set header Content-Type: application/json

## 3) Test flow
1) Register
- POST /register
- Body (raw JSON):
{
  "username": "alice",
  "password": "123456"
}
- Result: 200 { message }
![alt text](<img/Screenshot 2025-09-27 111256.png>)
![alt text](<img/Screenshot 2025-09-27 111349.png>)
2) Login
- POST /login
- Body (raw JSON):
{
  "username": "alice",
  "password": "123456"
}
- On success, Postman stores the session cookie (connect.sid).
![alt text](<img/Screenshot 2025-09-27 111449.png>)
3) Access protected route
- GET /profile
- Requires login cookie (use the same tab/collection so Postman sends it automatically).
- Result: 200 with user info; if not logged in: 401.
![alt text](<img/Screenshot 2025-09-27 131058.png>)
4) Logout
- GET /logout
- Result: 200 { message: "Logged out" }
![alt text](<img/Screenshot 2025-09-27 131121.png>)
## 4) Tips and common issues
- If /profile returns 401: ensure you called /login first and the cookie is saved (Cookies tab).
- Duplicate username on register: returns 400.
- MongoDB not running: server won’t print "MongoDB connected" and won’t start.
- Missing Content-Type or invalid JSON body: returns 400.
