# Data In
## dt-example  
Name : example  
Parameter : none  
Example plug-in template for customize  

## dt-http-request  
Name : http-request   
Description : setup http get request to specific url with customizable option

| Parameter  |Type|value |
| ------------- | -- |------------- |
| url  |String|URL to get data  |
| encoding  |String|html, json or binary  |
| auth  |Object|Support Basic mode (require auth.username, auth.password)|
| headers  |Object| Support http header syntax|

### Example usage
Get in JSON format
```
"data_in": {
    "type": "http-request",
    "param": {
      "url": "http://example.net",
      "encoding": "json"
    }
}
```

Get in html format  
```
"data_in": {
    "type": "http-request",
    "param": {
      "url": "http://example.net",
      "encoding": "html"
    }
}
```

Some complex usage 
```
"data_in": {
    "type": "http-request",
    "param": {
      "url": "http://example.net?query=${data.key}",
      "encoding": "html"
    }
}
```
## dt-input  
Name : input   
Description : standard input plug-in no parameter require
### Example usage
```
"data_in": {
    "type": "input"
}
```
## dt-sftp-filesync  
Name : sftp-filesync   
Description : setup SFTP request and sync

| Parameter  |Type|value |
| ------------- | -- |------------- |
| host  |String|SFTP Server  |
| port  |String|Port  |
| username  |String| SFTP Username|
| password  |String| SFTP Password|
| dir  |String| Remote directory path|
| encoding  |String| binary for file download|
|last_modify_ts|String| Unixtimestamp
|filter|object | { ext:""}

### Example usage
Sync File from SFTP Server
```
"data_in": {
    "type": "sftp-filesync",
    "param": {
        "host": "sftp.example.com",
        "username": "guest",
        "password": "123456",
        "dir": "/home/data",
        "last_modify_ts": "1515519771",
        "filter": {
            "ext": ".csv"
        }
    }
}
```

***
# Data Transform  
TBA
***
# Data Out  
TBA