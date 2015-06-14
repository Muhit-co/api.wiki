## to get the announcements for a hood

`GET announcements/{hood_id}/{start?}/{take?}`

Example output:

```json
{
    "info": {
        "request_time": "Sun, 14 Jun 2015 17:25:47 +0300",
        "request_uri": "announcements/1",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/announcements/1",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Announcements: ",
    "data": [
        {
            "id": 1,
            "hood_id": 1,
            "location": null,
            "title": "Hola",
            "content": "Sevgili Fenerbahçeliler, 16.04.2015 tarihinde Saat 09.00-14.00 saatleri arasında Kılıç Sokak'ta elektrik kesilecektir.",
            "created_at": "2015-06-14 10:00:00",
            "updated_at": "2015-06-14 10:00:00",
            "user_id": 1
        }
    ]
}
```