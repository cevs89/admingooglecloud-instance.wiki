####Method: `GET, POST, PUT, DELETE`
####Header: `Content-Type: application/json`, `Authorization token <token_string>`
####Main URL: `/api/v1/service/`
####DataType: `JSON`

***

##Data
| Field       | type data       | Required |
| ------------|-----------------|----------|
| service     | Data String     | True     |
| machine     | Data String     | True     |
| project     | Data String     | True     |
| zone        | Data String     | True     |
| instance    | Data String     | True     |
| description | Data String     | True     |
| status      | Data String     | True     |

***

###Body

```javascript
{
  "service":"Google Cloud",
  "machine":"name_machine",
  "project":"name_project",
  "zone":"zonce_instace",
  "instance":"nane_instance",
  "description":"descripcion_instance",
  "status":"status_initial"
}
```
***

##Method GET

###cURL GET petition

```javascript
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/service/
```

###Request GET
URL `/api/v1/service/`

***

###Reponse GET

Status: `200 OK`

```javascript
[{
  "id": 2,
  "service": "Google Cloud",
  "machine": "Carlo Prueba",
  "project": "inference",
  "zone": "us-central1-a",
  "instance": "instance-3",
  "status": "TERMINATED",
  "description": "Esto es un instancia de prueba"
}, {
  "id": 3,
  "service": "Google Cloud",
  "machine": "Carlo Prueba 2",
  "project": "inference",
  "zone": "us-east1-c",
  "instance": "instance-reco-ka",
  "status": "TERMINATED",
  "description": "Esto es un instancia de prueba"
}, {...}]
```
***

#### Details GET

###cURL GET Details petition

```javascript
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://damain.com/api/v1/service/2/
```

###Request GET Details
URL `/api/v1/service/{id}/`

***

###Reponse GET Details

Status: `200 OK`

```javascript
{
  "id": 2,
  "service": "Google Cloud",
  "machine": "Carlo Prueba",
  "project": "inference",
  "zone": "us-central1-a",
  "instance": "instance-3",
  "status": "TERMINATED",
  "description": "Esto es un instancia de prueba"
}
```

###Errors GET Details

If the service does not exist

Status: `404 Not Found`

```javascript
{
  "message": "Service Does not exists, please try again"
}
```

***

##Method POST

###cURL POST petition

```
curl -X POST -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/service/ --data '{
  "service":"Google Cloud",
  "machine":"name_machine",
  "project":"name_project",
  "zone":"zonce_instace",
  "instance":"nane_instance",
  "description":"descripcion_instance",
  "status":"status_initial"
}'
```
###Request POST
URL `/api/v1/service/`
###Send Body.

***

###Reponse POST

###Correct

If all it correct!

Status: `200 OK.`
```javascript
{
  "message": "Create Correct"
}
```
***

###Errors

Status: `400 Bad Request`

If any field is missing

```javascript
{
  "field": ["required field"]
}
```

***

##Method PUT

###cURL PUT petition

```javascript
curl -X PUT -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/service/2/ --data '{
  "service":"Google Cloud",
  "machine":"name_machine",
  "project":"name_project",
  "zone":"zonce_instace",
  "instance":"nane_instance",
  "description":"descripcion_instance",
  "status":"status_initial"
}'
```
###Request PUT

URL `/api/v1/service/{id}/`
###Send Body.

***

###Reponse PUT

###Correct

If all it correct!

Status: `200 OK.`
```javascript
{
  "message": "Update Correct"
}
```
***

###Errors

If the service does not exist

Status: `404 Not Found`

```javascript
{
  "message": "Service Does not exists, please try again"
}
```


Status: `400 Bad Request`

If any field is missing

```javascript
{
  "field": ["required field"]
}
```
***

##Method DELETE

###cURL DELETE petition

```javascript
curl -X DELETE -H 'Content-Type: application/json' -H 'Authorization: token 828ef14c9e02b8b087af1ce32dd78b96e28194e7' -i http://domain.com/api/v1/service/4/
```

###Request DELETE

URL `/api/v1/service/{id}/`

***


###Reponse DELETE

###Correct

If all it correct!

Status: `200 OK.`
```javascript
{
  "message": "Delete Correct"
}
```
***

###Errors

If the service does not exist

Status: `404 Not Found`

```javascript
{
  "message": "Service Does not exists, please try again"
}
```


Status: `400 Bad Request`

If service does not exist.

```javascript
{
  "message": "The service you are trying to find does not exist"
}
```
***

##Error general:

Status: `400 Bad Request`

If you send a parameter that is not as expected

Example: `/api/v1/service/sdsd/`

```javascript
{
  "message": "It is not integer",
  "detail": "invalid literal for int() with base 10: 'sdsd'"
}
```