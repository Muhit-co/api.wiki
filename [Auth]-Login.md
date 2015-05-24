## to login 

`POST auth/login`

with the json formatted user data 

example: 

```json
{
  "client_id":"1", 
  "client_secret":"1", 
  "email":"user@email.com", 
  "password":"user-password"
}
```

example return on successful login: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 13:12:50 +0300",
        "request_uri": "auth/login",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/auth/login",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Logged in. ",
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
            "active_hood": null,
            "level": 0
        },
        "oauth2": {
            "access_token": "lxd7dhxNKe67ig6S3r8CbCuC6lmm90P8Mzswz8TE",
            "token_type": "Bearer",
            "expires_in": 604800,
            "refresh_token": "wkanTix4SKdijkWk0YFEgz7DEWcMlFm2b0tJ5ooQ"
        }
    }
}
```


example return on un-successful login 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 13:14:37 +0300",
        "request_uri": "auth/login",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/auth/login",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Wrong user credentials",
    "data": {
        "client_id": "1",
        "client_secret": "1",
        "email": "guneycan@gmail.com",
        "password": "pas"
    }
}
```