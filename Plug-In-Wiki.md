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
Description : setup http get request to specific url with customizable option
***
# Data Transform  
TBA
***
# Data Out  
TBA