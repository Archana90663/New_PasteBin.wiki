description:-

A route to get a text by ID
route:-
```
POST /api/getText
```

request format JSON:-
```
{
    "id": string,
}
````

sample request:-

```
{
    "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e"
}
```
Response:
```
{
    "id": string,
    "userID": string,
    "handle": string,
    "body": string,
    "title": string,
    "created_at": datetime,
    "TextLength": int,
    "tag": "public" | "private" | "unlisted"
}
```
Sample Responses:
```
{
    "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e",
    "userID": "101279789672677380918",
    "handle": "ab",
    "body": "adsf",
    "title": "",
    "created_at": "2022-01-27T18:41:19.535736-05:00",
    "expire_at": "2022-01-27T18:41:19.535736-05:00",
    "TextLength": 4,
    "tag": "public"
}
```
```
{
    "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e",
    "userID": "",
    "handle": "",
    "body": "adsf",
    "title": "",
    "created_at": "2022-01-27T18:41:19.535736-05:00",
    "expire_at": null,
    "TextLength": 4,
    "tag": ""
}
```
Expired Text Response:-
returns `410 Gone`
```
{
    "error": string
}
```
Not Found Response:-
returns `404 Not Found`
```
{
    "error": string
}
```
Unauthorized access to private paste response:-

returns `401 Unauthorized`
```
{
    "error": string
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