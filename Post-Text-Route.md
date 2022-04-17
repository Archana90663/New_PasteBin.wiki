description:-

Route to post a new text.

route:-
```
POST /api/submitText
```
```
language = ['abap', 'aes', 'apex', 'azcli', 'bat', 'bicep', 'c', 'cameligo', 'clojure', 'coffeescript', 'cpp', 'csharp', 'csp', 'css', 'dart', 'dockerfile', 'ecl', 'elixir', 'flow9', 'freemarker2', 'freemarker2.tag-angle.interpolation-bracket', 'freemarker2.tag-angle.interpolation-dollar', 'freemarker2.tag-auto.interpolation-bracket', 'freemarker2.tag-auto.interpolation-dollar', 'freemarker2.tag-bracket.interpolation-bracket', 'freemarker2.tag-bracket.interpolation-dollar', 'fsharp', 'go', 'graphql', 'handlebars', 'hcl', 'html', 'ini', 'java', 'javascript', 'json', 'julia', 'kotlin', 'less', 'lexon', 'liquid', 'lua', 'm3', 'markdown', 'mips', 'msdax', 'mysql', 'objective-c', 'pascal', 'pascaligo', 'perl', 'pgsql', 'php', 'pla', 'plaintext', 'postiats', 'powerquery', 'powershell', 'proto', 'pug', 'python', 'qsharp', 'r', 'razor', 'redis', 'redshift', 'restructuredtext', 'ruby', 'rust', 'sb', 'scala', 'scheme', 'scss', 'shell', 'sol', 'sparql', 'sql', 'st', 'swift', 'systemverilog', 'tcl', 'twig', 'typescript', 'vb', 'verilog', 'xml', 'yaml']
```
request format JSON:-
```
{
    "title": string,
    "body": string,
    "expire_at": datetime //Optional,
    "tag": "public" | "private" | "unlisted" //Optional and defualted to public
    "language": langage //Optional
}
````

sample requests:-
```
{
    "title": "ttt",
    "body": "adsf"
    "tag": "public"
    "language": javascript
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