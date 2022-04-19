Description:-
A route to get a list of all user texts

route:-
```
GET /api/allUserTexts
```

Request Cookies
The cookie `pb-login-token` must be set. This can be done by the route `/api/login`.

Response Types
```
type TextListing struct {
	id        string,
        userID    string,
	title     string,
	created_at datetime,
	expire_at  datetime,
	body       string,
	name:      string,
	email:     string,
	picture:   string,
}
```
```
type AllTextsResponse struct {
	texts []TextListing
}
```

Sample Response:-
```
{
    "texts": [
        {
            "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e",
            "title": "aa",
            "userID": "101279789672677380918",
            "handle": "ab",
            "created_at": "2022-01-27T18:41:19.535736-05:00",
            "expire_at": "2022-03-27T18:41:19.535736-05:00",
            "body": "dfdf",
            "name": "Param gupta",
            "email": "param.gupta107@gmail.com",
            "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c"
        },
        {
            "id": "4d7162ab-f353-40ac-a67a-9d538ee5389b",
            "userID": "101279789672677380918",
            "handle": "ab",
            "title": "ww",
            "created_at": "2022-01-27T20:32:33.171927-05:00",
            "expire_at": null,
            "body": "dfdf",
            "name": "Param gupta",
            "email": "param.gupta107@gmail.com",
            "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c"
        }
    ]
}
```

Not logged in response:-

returns `401 Unauthorized`

Server error response:-

return `500 Internal Server Error`