####Method: `GET`
####Header: `Content-Type: application/json`, `Authorization token <token_string>`
####URL: `/api/v1/{action}/service/`

***

##Actions
| Action   | type data       |
| ---------|-----------------|
| start    | Data String     |
| stop     | Data String     |


##cURL petition

```
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/start/service/
```

***

##Request

URL: `/api/v1/start/service/` or `/api/v1/stop/service/`

***

##Reponse

###Correct.

***

###Erros