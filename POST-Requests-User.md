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
Definition: Information about signup
Value:
{
    "mail": $(Mail),
    "name": $(Name),
    "password": $(Password)
}
```

HTTP response if successful:
```
Code: 200
Format: JSON
Description: "ok"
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
Definition: Information about signup
Value:
{
    "mail": $(Mail),
    "password": $(Password)
}
```

HTTP response if successful:
```
Code: 200
Format: JSON
Description: JWT token
Value: String
```