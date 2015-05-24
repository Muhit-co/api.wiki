## to get list of tags 

`GET tags/{search}`

(string) **search** is optional and defaults to empty or (string) null

example outputs: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 17:39:34 +0300",
        "request_uri": "tags",
        "request_url": "http://muhit.api/tags",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Tags:",
    "data": [
        {
            "id": 1,
            "name": "Yaya",
            "background": "default",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00",
            "issue_counter": 0
        },
        {
            "id": 2,
            "name": "Yeşillendirme",
            "background": "default",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00",
            "issue_counter": 0
        }
    ]
}
```

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 17:41:04 +0300",
        "request_uri": "tags/yeşi",
        "request_url": "http://muhit.api/tags/yeşi",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Tags:",
    "data": [
        {
            "id": 2,
            "name": "Yeşillendirme",
            "background": "default",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00",
            "issue_counter": 0
        }
    ]
}
```

no tags example: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 17:41:23 +0300",
        "request_uri": "tags/yeşiasdasdasd",
        "request_url": "http://muhit.api/tags/yeşiasdasdasd",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Tags:",
    "data": []
}
```
