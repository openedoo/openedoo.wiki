Module Member
====================

### Create Account (Registration member) :
You can create an account in the following way,
send POST method to http://(HOST):(PORT)/beta/member/register : 
```
{
    "username":"USER_MEMBER",
    "password":"USER_PASSWORS",
    "email":"USER_EMAIL",
    "name":"USER_NAME",
    "phone":"PHONE_NUMBER"
}
```

### Confirmation Account
Account will be available if already activation, this way :
```
http://(HOST):(PORT)/beta/member/activation/<token>
```
Token will be available in the database

### Login
You can login with send POST method to http://(HOST):(PORT)/beta/member/login
```
{
    "username":"USER_MEMBER",
    "password":"USER_PASSWORD",
}
```

### Change Password
Send POST Method to http://(HOST):(PORT)/beta/member/password
```
{
    "user_id":"USER_ID",
    "old_password":"OLD_PASSWRD",
    "new_password":"NEW_PASSWORD",
    "confirm_password":"CONFIRM_PASS"
}
```
### Logout
Only use GET method
```
http://(HOST):(PORT)/beta/member/logout
```

