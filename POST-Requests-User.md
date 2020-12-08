# Resume of POST requests

On this page you'll find documentation about the following requests:
- [Signup](https://github.com/AvenCo-kids/AvenCo-API/wiki/POST-Requests-User#signup)
- [Login](https://github.com/AvenCo-kids/AvenCo-API/wiki/POST-Requests-User#login)

# Signup

Description: Create an account in the database.

HTTP request to create an account:
```
POST http://localhost:3000/user/signup
```

Body:
```
Body:
Type: JSON
Definition: Signup payload
```
For more information about ``Signup payload``, refer to this [page](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-User#signup-payload).

HTTP response if successful:
```
Code: 200
Format: JSON
Description: user's id
```

# Login

Description: Login to an account in the database.

HTTP request to create an account:
```
POST http://localhost:3000/user/login
```

Body:
```
Body:
Type: JSON
Definition: Login payload
```
For more information about ``Login payload``, refer to this [page](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-User#login-payload).

HTTP response if successful:
```
Code: 200
Format: JSON
Description: JWT token
Value: String
```