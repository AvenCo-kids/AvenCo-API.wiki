# Data Models User

Data models is a page to explain the format of data received on/by the server.

On this page you can find data models of the following models:
- [Signup payload]()
- [Login payload]()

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
