To add a remote node login to the admin panel at /admin and then create a new node object. Example node:
```
Host = example.com
Basic auth credentials: remotegroup:topsecret!
```

Next, add this host to the list called "CORS_ALLOWED_ORIGINS" in code/cmput404/settings.py. Like:
```
CORS_ALLOWED_ORIGINS = [
    "http://127.0.0.1:8011",
    "https://google.com",
    ....
]
```
