# Table of content
[Data In](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-in)  
* [dt-http-request](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-http-request)  
* [dt-input](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-input)  
* [dt-sftp-filesync](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-sftp-filesync)  

[Data Transform](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-transform)

* [dt-filter-condition](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-filter-condition)
* [dt-filter-duplicate](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-filter-duplicate)
* [dt-jsmap](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-filter-jsmap)	
* [dt-map](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-map)	
* [dt-noop](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-noop)
* [dt-reduce](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-reduce)	
* [dt-transform](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-transform)
* [dt-window-event](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-window-event)  

[Data Out](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-out)  
* do-bssfile	
* do-call	
* do-console	
* do-dir	
* do-dweet	
* do-line-notify	
* do-netpie	
* do-pgsql	
* do-storage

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

**Example**  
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

**Example**    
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

**Example**  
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

## dt-filter-condition	
Name : dt-filter-condition   
Description : create filter to customize reject condition

## dt-filter-duplicate	
Name : dt-filter-duplicate  
Description : check if data is duplicate then reject it

## dt-jsmap	
Name : jsmap  

## dt-map	
Name : map  
Description : Map array data to object and custom script 

## dt-noop
Name : noop  
Description : Dummy for do nothing 

**Example**  
```
"data_transform": {
    "type": "noop"
}
```
## dt-reduce	


## dt-transform  


## dt-window-event 


***
# Data Out  
TBA