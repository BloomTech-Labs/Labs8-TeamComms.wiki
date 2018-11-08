# Register User
Register a User if the username does not already exist. Usernames must be unique.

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

**Code** : 200

**Content example** 👍 

```
{
    "token": 123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG,
    "user": {
        "username": "jerry",
        "email": "testemail@email.com",
        "phone_number": 1234567890,
        "organization": "Organization LLC",
        "premium": false,
        "is_active": true
}
```
### Error Response
**Condition** : If fields are missed.

**Code** : 400 BAD REQUEST

***

# Login User
Login a User and returns a token for User.

**URL** : `/api/users/login`

**Method** : `POST`

**Data example** All fields must be sent.

```json
{
    "username": "jerry",
    "password": "password123",
}
```

### Success Response
**Condition** : If everything is OK and a User didn't exist.

**Code** : 200

**Content example** 👍 

```
{
    "token": 123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG123aBc456DfG,
    "user": {
        "username": "jerry",
        "email": "testemail@email.com",
        "phone_number": 1234567890,
        "organization": "Organization LLC",
        "premium": false,
        "is_active": true
}
```
### Error Response
**Condition** : If 'username' and 'password' combination is wrong.

**Code** : 401

***

# Update User
Update a User if a User is logged in and authenticated with token.

**URL** : `/api/users/edit`

**Method** : `PUT`

**Data example** All fields are optional.

*Header* : Pass token in header with a key of "auth"

```json
{
    "username": "jerry",
    "password": "password123",
    "phone_number": 1234567890,
    "email": "testemail@email.com",
    "organization": "Organization LLC",
    "is_active": true
}
```

### Success Response
**Condition** : If user is authenticated and everything is updated successfully.

**Code** : 200

**Content example** 👍 

```
{
    "user": {
        "username": "jerry",
        "email": "testemail@email.com",
        "phone_number": 1234567890,
        "organization": "Organization LLC",
        "premium": false,
        "is_active": true
}
```
### Error Response
**Condition** : If error updating or authenticating User.

**Code** : 401

***

# Delete/Inactivate User
To delete a User, use the above `Edit User` endpoint and change `active: false`.