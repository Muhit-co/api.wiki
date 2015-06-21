## to get a users profile information 

`GET api/members/profile/{id?}`

the id is optional, if none provided, the OAuth senders own profile will returned. 

Example response: 

```json
{
    "info": {
        "request_time": "Sun, 21 Jun 2015 14:29:19 +0300",
        "request_uri": "api/members/profile",
        "request_url": "http://muhit.api/api/members/profile",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "User profile information",
    "data": {
        "user": {
            "id": 1,
            "username": "gcg",
            "email": "guneycan@gmail.com",
            "first_name": "Guney Can",
            "last_name": "Gokoglu",
            "picture": "placeholders/profile.png",
            "created_at": "2015-05-24 12:54:18",
            "updated_at": "2015-05-24 12:54:18",
            "active_hood": null
        }
    }
}
```