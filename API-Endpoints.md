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
## All Surveys 

### /all_surveys(GET)

#### Request cURL

```
curl http://localhost:5000/all_surveys
```

#### Response body

```
[
    {
        "_id": "6260a340b67a6fafea376db0",
        "survey_name": "Survey 1",
        "survey_intro": "Just a line that will be ignored by the frontend.",
        "owner_id": 5,
        "owner_name": "Mike",
        "questions": [
            {
                "type": "FreeInput",
                "question": "Question 1"
            },
            {
                "type": "FreeInput",
                "question": "Question 2"
            },
            {
                "type": "FreeInput",
                "question": "Question 3"
            }
        ],
        "survey_id": 1
    }
]
```

#### Response headers

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Content-Length: 2117
ETag: W/"845-fvhuIou0rOVpwFrbNBkpGfiRUSU"
Date: Wed, 27 Apr 2022 22:26:39 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

## Survey submission

## Survey response

## Response collection

# Ad-hoc
This section includes temporary API used for development, and the APIs will be removed in production.