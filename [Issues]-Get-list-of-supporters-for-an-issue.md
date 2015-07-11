## to get supporter list for an issue

`GET supporters/{issue_id}/{start?}/{take?}`

## example requests 

```json
{
    "info": {
        "request_time": "Sat, 11 Jul 2015 20:56:12 +0300",
        "request_uri": "api/supporters/7",
        "request_url": "http://muhit.api/api/supporters/7",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "List of issue supporters: 7",
    "data": [
        {
            "id": 1,
            "username": "gcg",
            "email": "guneycan@gmail.com",
            "first_name": "Guney Can",
            "last_name": "Gokoglu",
            "picture": "placeholders/profile.png",
            "created_at": "2015-05-24 12:54:18",
            "updated_at": "2015-05-24 12:54:18",
            "hood_id": null,
            "location": null,
            "coordinates": null,
            "is_verified": 0,
            "opened_issue_counter": 5,
            "supported_issue_counter": 2
        }
    ]
}

```

```json
{
    "info": {
        "request_time": "Sat, 11 Jul 2015 20:58:45 +0300",
        "request_uri": "api/supporters/5",
        "request_url": "http://muhit.api/api/supporters/5",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "List of issue supporters: 5",
    "data": []
}

```