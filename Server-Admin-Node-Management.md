To add a remote node login to the admin panel at /admin and then create a new node object. Example node:
```
Host = example.com
Api_prefix = /api
Username: team99
Password: secret
Remote credentials = False
```
Set `Remote credentials = False` if the credentials will be used but `example.com` to connect with this server and set `Remote credentials = True` if the credentials will be used to connect to exmaple.com. `Api_prefix` is optional. 


Next, add this host to the list called "CORS_ALLOWED_ORIGINS" in code/cmput404/settings.py. Like:
```
CORS_ALLOWED_ORIGINS = [
    "http://example.com",
    "https://google.com",
    ....
]
```
