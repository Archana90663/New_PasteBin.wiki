description:-

Route to login.

route:-
```
POST localhost:8080/api/login
```

request format JSON:-
```
{
    "idToken": string
}
````

sample request:-
```
{
    "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjcyOTE4OTQ1MGQ0OTAyODU3MDQyNTI2NmYwM2U3MzdmNDVhZjI5MzIiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJhY2NvdW50cy5nb29nbGUuY29tIiwiYXpwIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwiYXVkIjoiODk0NDgyOTkwMzQyLTFwZWFxaWZjdmc2ZzRxcm03YTRqNW9mazlsaG5sdHJuLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwic3ViIjoiMTAxMjc5MjMwODA4MzQ1NzM3OTM4IiwiZW1haWwiOiJwYXJhbS5ndXB0YTEwN0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6IlpWRlZqNVdKYWV6NGxsaXJ6UFFKUXciLCJuYW1lIjoiUGFyYW0gZ3VwdGEiLCJwaWN0dXJlIjoiaHR0cHM6Ly9saDMuZ29vZ2xldXNlcmNvbnRlbnQuY29tL2EvQUFUWEFKenZVNTdVNWRWZHVkNWVGbU5jRGl0WE5JbmJZaU9uRVk5Y25oRTI9czk2LWMiLCJnaXZlbl9uYW1lIjoiUGFyYW0iLCJmYW1pbHlfbmFtZSI6Imd1cHRhIiwibG9jYWxlIjoiZW4iLCJpYXQiOjE2NDc4MTcxOTQsImV4cCI6MTY0NzgyMDc5NCwianRpIjoiODA4NjkzYWY3OGI2NDNmYTg3ZmVjZWU5MWI0NDU0NDExYWZlODc4ZSJ9.AaOH4OnRHq3byVS9gF_JANxBQXue11KQrPQrNGnGv07AOM8iQwstahhRtHUkUNCwMrwygLa99cP-TKCTzUiQYaXqMMPR5caDVbVfckKKs-_Iy3WWffrisd66WJpwLXB4im-536ITMMWBHW0ROw363Sdwjt7IDYbwqBL1C8u9EuIAtvxc7uAHHp06H4KFR_cksNcRtwR27bsQevbNfEjYdS1hNPl6i8dnZ1mv5DcFtrumMG5WuEDbz6PnDIvWfz42sR5zUy-VjXcEej9uBX-Bagv_m7JvwRBf3h2hrlJTCiHS0bL5xXSyO6UcycOYd4npmoe27dCvL5fl038q_sVlQg"
}
```


Success Response:-

returns `200 OK`
Sets a cookie named `pb-login-token` with the session token.


Bad request response:-

returns `400 Bad Request` 
```
{
    "error": string
}
```

User does not exist response:-

return `404 Not Found`
```
{
    "error": string
}
```

Could not verify token response:-

return `401 Unauthorized`
```
{
    "error": string
}
```
Session not created error response:-

returns `409 Conflict`

Server error response:-

returns `500 Internal Server Error`