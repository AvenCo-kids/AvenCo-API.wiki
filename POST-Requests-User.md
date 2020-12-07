# Resume of POST requests

On this page you'll find documentation about the following requests:
- [Signup]()
- [Login]()

# Signup

Description: Create an account in the database.

HTTP request to create an account:
```
POST http://localhost:3000/user
```

Body:
```
Body:
Type: JSON
Definition: Information about signup
```

HTTP response if successful:
```
Code: 200
Format: JSON
Description: JWT token
Value: String
```