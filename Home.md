#Endpoint Available


Endpoint [Obtain Token](https://bitbucket.org/cevs/admingooglecloud/wiki/Obtain%20Token)

Endpoint [Service](https://bitbucket.org/cevs/admingooglecloud/wiki/Service)

Endpoint [Start and Stop Service](https://bitbucket.org/cevs/admingooglecloud/wiki/Start,%20Stop%20Service)

Endpoint [List Instance](https://bitbucket.org/cevs/admingooglecloud/wiki/List%20Instance)

***
***

##General errors of the entire API

***

###Status: `405 Method Not Allowed`

Method incorrect the petition
```javascript
{
  "detail": "Method \'METHOD' not allowed."
}
```
***

###Status: `415 Unsupported Media Type`

Does not exists the header accept type

```javascript
{
  "detail": "Unsupported media type \"text/plain;charset=UTF-8\" in request."
}
```
****

###Status: `400 Bad Request`

if the json is badly written with a coma of more.

```javascript
{
  "detail": "JSON parse error - Expecting property name enclosed in double quotes: line 8 column 1 (char 182)"
}
```
***

###Status: `401 Unauthorized`

Do not was send an token
```javascript
{
  "detail": "Authentication credentials were not provided."
}
```
