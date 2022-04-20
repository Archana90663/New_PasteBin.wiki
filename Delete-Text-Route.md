description:-

A route to delete a text by ID
route:-
```
POST /api/deleteText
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
    id: "a428ff85-d691-45f6-938c-5d2d99c7df73"
}

```

Success Response:-
returns ```200 Ok```


Bad request response:-
returns `400 Bad Request`
```
{
    "error": string
}
```
Server error response:-
return `500 Internal Server Error`