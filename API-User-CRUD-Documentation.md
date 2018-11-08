# API Documentation
## Register User
REgister a User if a User does not already exist. Usernames must be unique.

**URL** : `/api/users/register`

**Method** : `POST`

**Data example** All fields must be sent.

```json
{
    *Required
    "username": "jerry",
    "password": "password123",
    "phone_number": 1234567890,
    "email": "testemail@email.com",
    *Optional
    "organization": "Organization LLC",
    "premium": false
}
```

### Success Response
**Condition** : If everything is OK and a User didn't exist.

**Code** : 201 CREATED

**Content example** 👍 

```
{
    "token": 123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG,
    "user": {
        "username": "jerry",
        "email": "testemail@email.com",
        "phone_number": 1234567890,
        "organization": "Organization LLC",
        "premium": false
}
```