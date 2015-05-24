## to get cities

`GET hoods/cities/{search}`

(string) **search** is optional and defaults to empty or (string) null

### example outputs: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:54:13 +0300",
        "request_uri": "hoods/cities",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/cities",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Cities: ",
    "data": [
        {
            "id": 2,
            "name": "Adana",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        },
        {
            "id": 1,
            "name": "İstanbul",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    ]
}
```

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:54:43 +0300",
        "request_uri": "hoods/cities/ada",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/cities/ada",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Cities: ",
    "data": [
        {
            "id": 2,
            "name": "Adana",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    ]
}
```

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:54:58 +0300",
        "request_uri": "hoods/cities/aasdasasfas",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/cities/aasdasasfas",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Cities: ",
    "data": []
}
```

## to get districts

`GET hoods/districts/{city_id}/{search}`

(int) **city_id** is optional and defaults to empty or (string) null
(string) **search** is optional and defaults to empty or (string) null


### example output: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:55:56 +0300",
        "request_uri": "hoods/districts",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/districts",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Districts: ",
    "data": [
        {
            "id": 1,
            "city_id": 1,
            "name": "Şişli",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    ]
}
```

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:56:24 +0300",
        "request_uri": "hoods/districts/null/şiş",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/districts/null/şiş",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Districts: ",
    "data": [
        {
            "id": 1,
            "city_id": 1,
            "name": "Şişli",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    ]
}
```

## to get hoods

`GET hoods/hoods/{city_id}/{district_id}/{search}`

(int) **city_id** is optional and defaults to empty or (string) null
(int) **district_id** is optional and defaults to empty or (string) null
(string) **search** is optional and defaults to empty or (string) null

### example outputs: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 16:56:52 +0300",
        "request_uri": "hoods/hoods",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/hoods/hoods",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Hoods: ",
    "data": [
        {
            "id": 1,
            "city_id": 1,
            "district_id": 1,
            "name": "Yayla",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    ]
}
```