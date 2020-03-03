####Method: `POST`
####Header: `Content-Type: application/json`
####URL: `/api/v1/obtain-token/`

***

##Data
| Field    | type data       |
| ---------|-----------------|
| username | Data String     |
| password | Password secret |


##Body

```javascript
{
"username": "user_credential",
"password": "password_credential"
}

```
***

##cURL petition

```
curl -X POST -H 'Content-Type: application/json' -i http://domain.com/api/v1/obtain-token/ --data '{
"username": "credential",
"password": "password_credential"
}'
```

***

##Reponse

###Correct

If all it correct!

Status: `200 OK.`
```javascript
{
  "token": "<token_string>" // Example: 828ef14c9e02b8b087af1ce32dd78b96e28194e7
}
```
***

###Errors

If you send an users incorrect or not exists.

Status: `404 Not Found`

```javascript
{
  "message": "Username does not exist"
}
```

Status: `400 Bad Request`

Password invalid.
```javascript
{
  "message": "Incorrect username or password, please check"
}
```