## to get a list of issues 

`GET issues/list/{start?}/{take?}`

(int) **start** is optional and defaults to 0 is a param to start your pagination. 
(int) **take** is optional and defaults to 20 is a param to take your pagination. 


example output: 

```json
{
    "info": {
        "request_time": "Sun, 05 Jul 2015 16:56:12 +0300",
        "request_uri": "api/issues/list/0/1",
        "request_url": "http://muhit.api/api/issues/list/0/1",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Issues starting with: 0",
    "data": [
        {
            "id": 4,
            "user_id": 1,
            "title": "Kaldırımlara park olmasın",
            "desc": "mına koyim buraya park eden eşektir. ",
            "status": "new",
            "city_id": 0,
            "district_id": 0,
            "hood_id": 0,
            "location": "Yayla Mahallesi, Şişli, Turkey",
            "created_at": "2015-07-05 16:34:39",
            "updated_at": "2015-07-05 16:34:39",
            "is_anonymous": 0,
            "user": {
                "id": 1,
                "username": "gcg",
                "email": "guneycan@gmail.com",
                "first_name": "Guney Can",
                "last_name": "Gokoglu",
                "picture": "placeholders/profile.png",
                "created_at": "2015-05-24 12:54:18",
                "updated_at": "2015-05-24 12:54:18",
                "active_hood": null,
                "opened_issue_counter": 0,
                "supported_issue_counter": 0
            },
            "tags": [
                {
                    "id": 1,
                    "name": "Yaya",
                    "background": "f2b42c",
                    "created_at": "-0001-11-30 00:00:00",
                    "updated_at": "-0001-11-30 00:00:00",
                    "pivot": {
                        "issue_id": 4,
                        "tag_id": 1
                    },
                    "issue_counter": 3
                }
            ],
            "images": [],
            "supporter_counter": 0
        }
    ]
}
```