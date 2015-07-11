## to create a new issue

`POST issues/add`

with the data: 

```json
{
  "title": "Test issuesu", 
  "desc": "herşey beni çok rahatsız ediyor kaptan ya... ", 
  "location":"Karaköy, Beyoğlu, İstanbul", 
  "tags": ["1", "2"],
  "images": [BASE64ENCODED_IMAGE1, BASE64_ENCODED_IMAGE2, ...],
  "coordinates": "41.062071499999995, 29.0092178",
  "is_anonymous": 0
}
```

images are optional but all the rest is required. 

successful call will return created issue 

```json
{
    "info": {
        "request_time": "Tue, 26 May 2015 20:03:18 +0300",
        "request_uri": "issues/add",
        "request_url": "http://muhit.api/issues/add",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Issue saved",
    "data": {
        "id": 6,
        "user_id": 1,
        "title": "Test issuesu",
        "desc": "herşey beni çok rahatsız ediyor kaptan ya... ",
        "status": "new",
        "city_id": 0,
        "district_id": 0,
        "hood_id": 0,
        "location": "Karaköy, Beyoğlu, İstanbul",
        "created_at": "2015-05-26 20:03:18",
        "updated_at": "2015-05-26 20:03:18",
        "user": {
            "id": 1,
            "username": "gcg",
            "email": "guneycan@gmail.com",
            "first_name": "guney",
            "last_name": "gokoglu",
            "picture": "placeholders/profile.png",
            "created_at": "2015-05-17 17:48:33",
            "updated_at": "2015-05-17 17:48:33",
            "active_hood": null,
            "level": 0
        },
        "tags": [
            {
                "id": 1,
                "name": "Yaya",
                "background": "default",
                "created_at": "-0001-11-30 00:00:00",
                "updated_at": "-0001-11-30 00:00:00",
                "pivot": {
                    "issue_id": 6,
                    "tag_id": 1
                },
                "issue_counter": 1
            },
            {
                "id": 2,
                "name": "Yeşillendirme",
                "background": "default",
                "created_at": "-0001-11-30 00:00:00",
                "updated_at": "-0001-11-30 00:00:00",
                "pivot": {
                    "issue_id": 6,
                    "tag_id": 2
                },
                "issue_counter": 1
            }
        ],
        "images": []
    }
}

```

sorry about lacking images examples, encoding an image file on terminal will result in SOOOOOOO long text so I will skip that. 

