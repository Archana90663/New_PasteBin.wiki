Description:-
A route to get a list of all routes

route:-
```
GET /api/allTexts
```
Response Types
```
type TextListing struct {
	id        string,
        userID    string",
        handle    string,
	title     string,
	created_at datetime,
	expire_at  datetime,
	body string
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
            "body": "dfdf"
        },
        {
            "id": "4d7162ab-f353-40ac-a67a-9d538ee5389b",
            "userID": "",
            "handle": "",
            "title": "ww",
            "created_at": "2022-01-27T20:32:33.171927-05:00",
            "expire_at": null,
            "body": "dfdf"
        }
    ]
}
```