description:-

A route to verify login
route:-
```
GET /api/verifyLogin
```
Request Cookies
The cookie `pb-login-token` must be set. This can be done by the route `/api/login`.

Response:
```
{
    "loggedIn": bool
}
```

Sample Responses:
```
{
    "loggedIn": false
}
```

Sample Responses:

```
{
    "loggedIn": true
}
```

Server error response:-

return `500 Internal Server Error`