# API Endpoint
This document defines the API endpoints used to communicate between frontend and backend.

# User
## Register

## Login

## Lookup

### /user/:id (GET)

#### Request cURL

```
curl http://localhost:5000/user/1
```

#### Response body

```
{
    "user_name": "mike",
    "user_email": "test@test.com",
    "email_verified": true,
    "user_info": {
        "avatar": "https://www.google.com/",
        "age": 50,
        "gender": "Male"
    },
    "user_intro": "the user is too lazy!",
    "user_id": 1
}
```

#### Response headers

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Content-Length: 194
ETag: W/"c2-kqUyvhFmEi6UtNHBC5xh65qcBv8"
Date: Wed, 27 Apr 2022 22:23:57 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

# Survey
## Survey submission

## Survey response

## Response collection

# Ad-hoc
This section includes temporary API used for development, and the APIs will be removed in production.