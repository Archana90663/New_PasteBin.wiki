description:-

Route to post a new text.

route:-
```
POST /api/submitText
```

request format JSON:-
```
{
    "body": string
}
````

sample request:-
```
{
    "body": "adsf"
}
```

Success Response:-
returns `201 created`

Bad request response:-
returns `400 Bad Request`
```
{
    "error": string
}
```

Server error response:-
return `500 Internal Server Error`
