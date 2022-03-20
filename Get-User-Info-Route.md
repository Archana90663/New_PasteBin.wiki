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
    "email": string,
    "handle": string
}
```
Sample Responses:
```
{
    "id": "101279230808345737938",
    "email": "test@tt.t",
    "handle": "aa"
}
```
Not logged in response:-

returns `401 Unauthorized`

Server error response:-

return `500 Internal Server Error`