####Method: `GET`
####Header: `Content-Type: application/json`, `Authorization token <token_string>`
####URL: `/api/v1/list/instance/`

***

##cURL petition

```
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/list/instance/
```

***

##Request.
URL: `/api/v1/list/instance/`

***

##Reponse

###Correct

If all it correct!

Status: `200 OK.`
```javascript
[{
  "name": "afiches-copec",
  "status": "TERMINATED"
}.{...}]
```
or


Status: `200 OK.`
```javascript
[]
```