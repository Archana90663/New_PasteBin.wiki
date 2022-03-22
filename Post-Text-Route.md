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
    "body": string,
    "expire_at": datetime //Optional,
    "tag": "public" | "private" | "unlisted" //Optional and defualted to public
}
````

sample requests:-
```
{
    "title": "ttt",
    "body": "adsf"
    "tag": "public"
}
```
```
{
    "title": "dd",
    "body": "dd",
    "expire_at": "2022-01-31T21:23:21.184827-05:00"
}

```
Constraints:-

- The title cannot be more than 260 characters.
- The body cannot be more than 10,000 characters.
- The expire_at date of a text cannot be before the current time.
- Private paste can be only created while logged in.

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