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

### Example 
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
## input  
## sftp-filesync  
***
# Data Transform  
TBA
***
# Data Out  
TBA