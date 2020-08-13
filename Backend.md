# Fluent Validation
Author: Женя - zhenia01

## Overview
[FluentValidation](https://docs.fluentvalidation.net/en/latest/index.html) is a .NET library for building strongly-typed validation rules.
We use it to validate API request models

## Usage
Validation rules lay in the **buildeR.Common.FluentValidators**
1. Add <EntityName>Validator class that extends from AbstractValidator<EntityName>
2. Provide validation rules in the constructor

### Examples
Validator for user:
```C#
public class UserValidator : AbstractValidator<User>
{
    public UserValidator()
    {
        RuleFor(u => u.Email).EmailAddress();
        // ...
    }
}
```
Post request handler in the users controller: 
```C#
[HttpPost]
public IActionResult Post(User user)
{
    return Ok($"{user.Email}");
}
```
I. **Invalid data request**: 
```http
POST http://localhost:5050/users
Content-Type: application/json

{
"email": "invalid"
}
```

Result: 
```javascript
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "traceId": "|2f243154-44dfcab1aa75a9d9.",
  "errors": {
    "Email": [
      "'Email' is not a valid email address."
    ]
  }
}
```
**Valid data request**: 
```http
POST http://localhost:5050/users
Content-Type: application/json

{
"email": "zhenia01@gmail.com"
}
```

Result: 
```
zhenia01@gmail.com

Response code: 200 (OK); Time: 33ms; Content length: 18 bytes
```