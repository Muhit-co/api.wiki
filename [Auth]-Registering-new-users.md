## to register a new user ;

`POST auth/register`

with the json encoded data: 

```json
{
  "client_id":"1", 
  "client_secret":"1", 
  "email":"user@email.com", 
  "password":"passwordforuser", 
  "username":"usernameforuser", 
  "first_name": "First Name", 
  "last_name": "Lastname",
  "active_hood": hood_id
}
```

all the params except "hood_id" is required for registration

example successful response: 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 12:54:18 +0300",
        "request_uri": "auth/register",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/auth/register",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Registered and logged in. ",
    "data": {
        "user": {
            "username": "gcg",
            "email": "guneycan@gmail.com",
            "first_name": "Guney Can",
            "last_name": "Gokoglu",
            "updated_at": "2015-05-24 12:54:18",
            "created_at": "2015-05-24 12:54:18",
            "id": 1
        },
        "oauth2": {
            "access_token": "2bXhNgBomczfPVpTkVAvi7g7GeBkGnU0Qhlcf0Bq",
            "token_type": "Bearer",
            "expires_in": 604800,
            "refresh_token": "C67WjHjvGiLZnWlVLyDyPhIOs9NOYfxd2MUdSQ7G"
        }
    }
}
```


## example returns for bad requests: 

### duplicate entry

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 12:57:44 +0300",
        "request_uri": "auth/register",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/auth/register",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Duplicate entry on email.",
    "data": {
        "client_id": "1",
        "client_secret": "1",
        "email": "guneycan@gmail.com",
        "password": "",
        "username": "gcg",
        "first_name": "Guney Can",
        "last_name": "Gokoglu"
    }
}
```

### missing fields 

```json
{
    "info": {
        "request_time": "Sun, 24 May 2015 12:58:37 +0300",
        "request_uri": "auth/register",
        "request_url": "http://muhit-area51.elasticbeanstalk.com/auth/register",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Missing fields, last_name is required",
    "data": {
        "client_id": "1",
        "client_secret": "1",
        "email": "guneycan@gmail.com",
        "password": "",
        "username": "gcg",
        "first_name": "Guney Can"
    }
}
```