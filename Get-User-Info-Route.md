description:-

A route to get user info
route:-
```
GET /api/login
```
Request Cookies
The cookie `pb-login-token` must be set. This can be done by the route `/api/login`.

Response:
```
{
    "id": string,
    "name": string,
    "email": string,
    "picture": string,
    "sub": string,
}
```
Sample Responses:
```
{
    "id": "101279230808345737938",
    "name": "Param gupta",
    "email": "param.gupta107@gmail.com",
    "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c",
    "sub": "101279230808345737938"
}
```
Not logged in response:-

returns `401 Unauthorized`

Server error response:-

return `500 Internal Server Error`