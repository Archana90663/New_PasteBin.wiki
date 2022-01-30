description:-

Route to post a new text.

route:-
```
POST /api/submitText
```

request format JSON:-
```
{
    "title": string,
    "body": string
}
````

sample request:-
```
{
    "title": "ttt",
    "body": "adsf"
}
```

Success Response:-
returns `201 created`
```
{
    "id": string
}
```
Sample Response:-
```
{
    "id": "2039354c-4445-407e-9c03-742e23cecddf"
}
```
Bad request response:-
returns `400 Bad Request`
```
{
    "error": string
}
```

Server error response:-
return `500 Internal Server Error`