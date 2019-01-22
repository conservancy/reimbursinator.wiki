## Cross-origin Resource Sharing

This project comes with Django configured to allow cross-origin resource sharing to all hosts. This is the line `CORS_ORIGIN_ALLOW_ALL = True` in `back/reimbursinator/settings.py`. Ideally, the back end should be configured to allow only the host serving the front end files. This can be done by removing the ALLOW_ALL line, and replacing it with a whilelist, such as:

```
CORS_ORIGIN_WHITELIST = (
    'google.com',
    'hostname.example.com',
    'localhost:8000',
    '127.0.0.1:9000'
)
```

Instructions available at https://github.com/ottoyiu/django-cors-headers