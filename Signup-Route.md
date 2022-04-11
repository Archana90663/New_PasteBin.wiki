> :warning: **This route no longer exists in the latest version**!

description:-

A route to signup

For testing, while running the backend, open `localhost:8080/test.html`. Login into this page and use the token provided to test the request.

route:-
```
POST /api/signup
```

request format JSON:-
```
{
    "idToken": string,
    "handle": string
}
````

sample request:-
```
{
    "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjcyOTE4OTQ1MGQ0OTAyODU3MDQyNTI2NmYwM2U3MzdmNDVhZjI5MzIiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJhY2NvdW50cy5nb29nbGUuY29tIiwiYXpwIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwiYXVkIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwic3ViIjoiMTAxMjc5Nzg5NjcyNjc3MzgwOTE4IiwiZW1haWwiOiJqb2huZ2FtZXJxd2VydEBnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6ImdvN2ZqbU00M29FVmpEZDdkVFNkbHciLCJuYW1lIjoiSm9obiBoZWNveCIsInBpY3R1cmUiOiJodHRwczovL2xoMy5nb29nbGV1c2VyY29udGVudC5jb20vYS9BQVRYQUp5V3Z5eE4zWEgza2Jtd0VlaGotdXo4WlVyd1YtNXplTFUyOWhWbT1zOTYtYyIsImdpdmVuX25hbWUiOiJKb2huIiwiZmFtaWx5X25hbWUiOiJoZWNveCIsImxvY2FsZSI6ImVuIiwiaWF0IjoxNjQ3OTY2ODUyLCJleHAiOjE2NDc5NzA0NTIsImp0aSI6ImIyZTZhYThjMWJiMTVhMTUzMzMzZTY4NmZiYTI2YzU2ZDc4ZDY5MzgifQ.L4KfcKmATiw3WnoRRjgvKBg3kI6AymWeW3SzFVsAhk8Z2xPXxBUD1yEXwqWeSnsXU-I5b21INvH6Ea0JGbXCnTouHwJcVF3T9niTtJkjpKIvRN9diCICpEVae5bzrGlpQCnveggnTGBFUGmWcfYDGhKjdRuIHLFvuHHeFbofSBzGhRkuY4ojhZ2o4YRDliKxKL6ZVNv8dYzlR8i3woCvb1FDi3Lw5bbdprK0m-zGMvvozUWKRe2nLNqOja02voCs2Holat4sJW3zv07ZpgUA--BcpwcjNBg5AAm8-lR19k1vE72zYNwaZsKfiwiTd84X6SvY4hUH8inUfDq4m-eJGA",
    "handle": "aa"
}
```



Success Response:-

returns `200 OK`

Unable to verify response:-

returns `401 Unauthorized`

Bad request response:-

returns `400 Bad Request`
```
{
    "error": string
}
```

Server error response:-

return `500 Internal Server Error`

User already exists response:-

returns `405 Method Not Allowed`
```
{
    "error": string
}
```

Handle Taken response:-

returns `409 Conflict`
```
{
    "error": string
}
```