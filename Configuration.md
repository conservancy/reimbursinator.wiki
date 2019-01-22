## Cross-origin Resource Sharing

This project comes with Django configured to allow cross-origin resource sharing with certain hosts. This should be configured to reflect the host or hosts which will be serving the front end content.

This is configured in `back/reimbursinator/settings.py` as follows:

```
CORS_ORIGIN_WHITELIST = (
    'localhost:8443',
    '192.168.99.100:8443',
    '127.0.0.1:8443',
)
```

Allow-all option and other settings are available at [the django-cors-headers project page](https://github.com/ottoyiu/django-cors-headers)