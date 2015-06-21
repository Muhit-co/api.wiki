All the successfull login/register requests return a refresh token in **data.oauth2.refresh_token** field. 

After an access_token expires, one can use the refresh_token for create a new access_token without user interaction. 

## to refresh an access token

`POST auth/refresh-token`

with the following post fields: 

* client_id
* client_secret
* refresh_token 

```json
{"client_id":"1", "client_secret":"1", "refresh_token": "M1XFWEOkDgIdcLybHMhsh1x2ghRsqkyGhxlVjRs8"}
```

Successfull response return with HTTP header 200 all the other http headers means errör and user should be redirected to login page for manually creating a new access_token with a login 

successfull reponse 

```json
{
    "info": {
        "request_time": "Sun, 21 Jun 2015 13:51:01 +0300",
        "request_uri": "api/auth/refresh-token",
        "request_url": "http://muhit.api/api/auth/refresh-token",
        "api_version": "0.1",
        "response_time": 0
    },
    "msg": "Access token refreshed",
    "data": {
        "oauth2": {
            "access_token": "q4GmlTK1th5kP0utJQoti0T99Rd8vAAneJKiH6rd",
            "token_type": "Bearer",
            "expires_in": 2592000,
            "refresh_token": "SxdBNIzDC5YBKfIEW2mmw1tWBYNbx70FTcwFf0fm"
        }
    }
}
```