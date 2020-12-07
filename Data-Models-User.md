# Data Models User

Data models is a page to explain the format of data received on/by the server.

On this page you can find data models of the following models:
- [Signup payload](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-User#signup-payload)
- [Login payload](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-User#login-payload)

# Signup payload

```typescript
{
    email: string;
    name: string;
    password: encrypted string;
}
```

# Login payload

```typescript
{
    email: string;
    password: encrypted string;
}
```
