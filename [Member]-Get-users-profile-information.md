## to get a users profile information 

`GET api/members/profile/{id?}`

the id is optional, if none provided, the OAuth senders own profile will returned. 

Example response: 

```json
Information about your request: 
{
    "url": "http://muhit.api/api/members/profile",
    "content_type": "application/json",
    "http_code": 200,
    "header_size": 557,
    "request_size": 163,
    "filetime": -1,
    "ssl_verify_result": 0,
    "redirect_count": 0,
    "total_time": 0.689917,
    "namelookup_time": 0.005362,
    "connect_time": 0.005957,
    "pretransfer_time": 0.006086,
    "size_upload": 0,
    "size_download": 524,
    "speed_download": 759,
    "speed_upload": 0,
    "download_content_length": -1,
    "upload_content_length": 0,
    "starttransfer_time": 0.689857,
    "redirect_time": 0,
    "redirect_url": "",
    "primary_ip": "192.168.10.21",
    "certinfo": [],
    "primary_port": 80,
    "local_ip": "192.168.10.1",
    "local_port": 65329
}
Response for your request: 
{
    "info": {
        "request_time": "Sun, 05 Jul 2015 16:54:28 +0300",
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
            "active_hood": null,
            "opened_issue_counter": 0,
            "supported_issue_counter": 0
        }
    }
}

```