description:-

Route to logout.

route:-
```
GET localhost:8080/api/logout
```

Success Response:-

returns `200 OK`
Deletes the cookie named `pb-login-token`


No session found response:-

returns `404 Not Found`
```
{
    "error": string
}
```