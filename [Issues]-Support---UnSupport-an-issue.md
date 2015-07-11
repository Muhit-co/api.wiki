## to support an issue

`GET support/{issue_id}`

## to un-support an issue

`GET un-support/{issue_id}`

on successfull responses issue id and current_supporter counter will return

## examples 

```json 
{
    "info": {
        "request_time": "Sat, 11 Jul 2015 20:45:25 +0300",
        "request_uri": "api/support/7",
        "request_url": "http://muhit.api/api/support/7",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Issue supported",
    "data": {
        "current_supporter_counter": 1,
        "issue_id": "7"
    }
}

```

```json
{
    "info": {
        "request_time": "Sat, 11 Jul 2015 20:45:47 +0300",
        "request_uri": "api/support/7",
        "request_url": "http://muhit.api/api/support/7",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Already supported",
    "data": []
}
```

