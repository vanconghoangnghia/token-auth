# Token Auth Service

An API-based authentication system using JWT (JSON Web Tokens) with MongoDB, supporting user registration, login, and a protected profile endpoint.

## Setup
- Install MongoDB and run on `mongodb://127.0.0.1:27017`.
- Install dependencies: `npm install`.
- Start the server: `npm start` (port 3000).

## Testing with Postman

- **Register**: 
  - **POST**: http://localhost:3000/api/auth/register
    - Request Body (raw JSON): `{"username":"user1","email":"user1@example.com","password":"pass123"}`.
    - Expected: 200 OK, {"message":"User registered successfully!"}.
    - Check in database: `mongo`, `use tokenAuthApp`, `db.users.find()`.
    ![Register Request](public/image.png)
    ![Database Check](public/image-1.png)

- **Login**: 
  - **POST**: http://localhost:3000/api/auth/login
    - Request Body (raw JSON): `{"email":"user1@example.com","password":"pass123"}`.
    - Expected: 200 OK, {"token":"..."} (contains JWT token, valid for 1 hour).
    - Note: Save the token for profile access.
    ![Login Request](public/image-2.png)

- **Profile**: 
  - **GET**: http://localhost:3000/api/auth/profile
    - Headers: Add "Authorization" with value "Bearer <token>" (replace <token> with the token from login).
    - Expected: 200 OK, user data (e.g., {"_id":"...", "username":"user1", "email":"user1@example.com"}).
    - Without token or invalid token: 401 Unauthorized.
    ![Profile Request](public/image-3.png)