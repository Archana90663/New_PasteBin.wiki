Description:-
A route to get a list of all texts

route:-
```
GET /api/allTexts
```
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
            "id": "7187e8fa-51b9-4f39-b8d2-bd919286b1e0",
            "userID": "",
            "title": "aaa",
            "created_at": "2022-04-17T09:44:55.524061Z",
            "expire_at": null,
            "body": "adsf",
            "name": "",
            "email": "",
            "picture": ""
        },
        {
            "id": "69da2526-ee96-436a-89ad-05fa9f628461",
            "userID": "101279230808345737938",
            "title": "aaa",
            "created_at": "2022-04-17T09:31:05.170761Z",
            "expire_at": null,
            "body": "adsf",
            "name": "Param gupta",
            "email": "param.gupta107@gmail.com",
            "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c"
        }
    ]
}
```