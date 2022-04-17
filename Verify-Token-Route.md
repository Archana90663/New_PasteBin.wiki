description:-

A route to verify a google sign-in token.
For testing, while running the backend, open `localhost:8080/test.html`. Login into this page and use the token provided to test the request.

route:-
```
POST /api/verifyToken
```

request format JSON:-
```
{
    "idToken": string,
}
````

sample request:-
```
{
    "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjNkZDZjYTJhODFkYzJmZWE4YzM2NDI0MzFlN2UyOTZkMmQ3NWI0NDYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJhY2NvdW50cy5nb29nbGUuY29tIiwiYXpwIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwiYXVkIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwic3ViIjoiMTAxMjc5MjMwODA4MzQ1NzM3OTM4IiwiZW1haWwiOiJwYXJhbS5ndXB0YTEwN0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6IlBNTU9OVVhOMG5CbERQaGE2a0dCbFEiLCJuYW1lIjoiUGFyYW0gZ3VwdGEiLCJwaWN0dXJlIjoiaHR0cHM6Ly9saDMuZ29vZ2xldXNlcmNvbnRlbnQuY29tL2EvQUFUWEFKenZVNTdVNWRWZHVkNWVGbU5jRGl0WE5JbmJZaU9uRVk5Y25oRTI9czk2LWMiLCJnaXZlbl9uYW1lIjoiUGFyYW0iLCJmYW1pbHlfbmFtZSI6Imd1cHRhIiwibG9jYWxlIjoiZW4iLCJpYXQiOjE2NDYxNzAyOTksImV4cCI6MTY0NjE3Mzg5OSwianRpIjoiYjYwYzE3Y2IyYjNmMTE3OTAxMjQ0YWQ4NWViYzFhMWQ5ODc1YmQ2OCJ9.bkBjzxpTfxlskZOgNnGSWn3wFBLku2KOreo_9O8GLwxJtyKnBHbUyAghqBV3aRdRen0MpQjMhSa0BK0ooMvHb2QIYTZvUwKYQTioL4HRxK3KfiQWFDnpfwa5uT2izqlXGrd67KaMca_UndVSMcJmk_qUaVRfvHw2T1YJtWDgYCc_2pxytmqS0ScMsnsGKUq1T91WDm1X4Houhw7kva6TkyFn5Drj5DegRA7LNjqyutxDOctn9QWC-0cHvK5BTPyyHIuj8e--DSEmqT7JsAb9qQHs5YoQSM4xyrgdlGrC7jE6bj0bY6eIuOv9H6NubCb432-1_4iOuMfaHFeKQUx3zA"
}
```



Success Response:-

returns `200 OK`
```
{
    "id": string,
    "name": string,
    "email": string,
    "picture": string,
    "sub": string,
}
```
Sample Response:-
```
{
    "id": "101279230808345737938",
    "name": "Param gupta",
    "email": "param.gupta107@gmail.com",
    "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c",
    "sub": "101279230808345737938"
}
```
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
