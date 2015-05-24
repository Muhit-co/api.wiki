## to login with obtained facebook access token 

`POST auth/login-with-facebook`

with the json encoded post body; 

```json
{
  "client_id":"1", 
  "client_secret":"1",
  "access_token":"FACEBOOK ACCESS TOKEN"
}
```

successful response example: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 14:01:52 +0300",
        "request_uri": "auth/login-with-facebook",
        "request_url": "http://muhit.api/auth/login-with-facebook",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Logged in.",
    "data": {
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
        "oauth2": {
            "access_token": "NsHrMrXCKL08EHzVBcLycGmdrMSiFBHbuZ1Pb1Wh",
            "token_type": "Bearer",
            "expires_in": 604800,
            "refresh_token": "hWgsKkBiGq8QtAQ9ofNFcvaK6SAICLtPo0eWfgOo"
        }
    }
}
```