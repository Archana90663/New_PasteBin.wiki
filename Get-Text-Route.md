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
language = ['','abap', 'aes', 'apex', 'azcli', 'bat', 'bicep', 'c', 'cameligo', 'clojure', 'coffeescript', 'cpp', 'csharp', 'csp', 'css', 'dart', 'dockerfile', 'ecl', 'elixir', 'flow9', 'freemarker2', 'freemarker2.tag-angle.interpolation-bracket', 'freemarker2.tag-angle.interpolation-dollar', 'freemarker2.tag-auto.interpolation-bracket', 'freemarker2.tag-auto.interpolation-dollar', 'freemarker2.tag-bracket.interpolation-bracket', 'freemarker2.tag-bracket.interpolation-dollar', 'fsharp', 'go', 'graphql', 'handlebars', 'hcl', 'html', 'ini', 'java', 'javascript', 'json', 'julia', 'kotlin', 'less', 'lexon', 'liquid', 'lua', 'm3', 'markdown', 'mips', 'msdax', 'mysql', 'objective-c', 'pascal', 'pascaligo', 'perl', 'pgsql', 'php', 'pla', 'plaintext', 'postiats', 'powerquery', 'powershell', 'proto', 'pug', 'python', 'qsharp', 'r', 'razor', 'redis', 'redshift', 'restructuredtext', 'ruby', 'rust', 'sb', 'scala', 'scheme', 'scss', 'shell', 'sol', 'sparql', 'sql', 'st', 'swift', 'systemverilog', 'tcl', 'twig', 'typescript', 'vb', 'verilog', 'xml', 'yaml']
```
```
Response:
```
{
    "id": string,
    "userID": string,
    "body": string,
    "title": string,
    "created_at": datetime,
    "TextLength": int,
    "tag": "public" | "private" | "unlisted"
    "language": language,
    "name": string,
    "email": string,
    "picture": string
}
```
Sample Responses:
```
{
    "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e",
    "userID": "101279789672677380918",
    "body": "adsf",
    "title": "",
    "created_at": "2022-01-27T18:41:19.535736-05:00",
    "expire_at": "2022-01-27T18:41:19.535736-05:00",
    "TextLength": 4,
    "tag": "public",
    "language": "c"
    "name": "Param gupta",
    "email": "param.gupta107@gmail.com",
    "picture": "https://lh3.googleusercontent.com/a/AATXAJzvU57U5dVdud5eFmNcDitXNInbYiOnEY9cnhE2=s96-c"
}
```
```
{
    "id": "cdcb85b5-43e3-40cf-a739-e3c3eb0b7b7e",
    "userID": "",
    "body": "adsf",
    "title": "",
    "created_at": "2022-01-27T18:41:19.535736-05:00",
    "expire_at": null,
    "TextLength": 4,
    "tag": "",
    "language": "",
    "name": "",
    "email": "",
    "picture": ""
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