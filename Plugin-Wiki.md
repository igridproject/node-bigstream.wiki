# Table of content
[Data In](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-in)  
* [dt-http-request](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-http-request)  
* [dt-input](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-input)  
* [dt-sftp-filesync](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-sftp-filesync)  

[Data Transform](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-transform)

* [dt-filter-condition](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-filter-condition)
* [dt-filter-duplicate](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-filter-duplicate)	
* [dt-map](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-map)	
* [dt-noop](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-noop)
* [dt-reduce](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-reduce)	
* [dt-transform](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-transform)
* [dt-window-event](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#dt-window-event)  

[Data Out](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#data-out)  

* [do-bssfile](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-bssfile)
* [do-call](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-call)
* [do-console](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-console)
* [do-dir](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-dir)
* [do-dweet](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-dweet)
* [do-line-notify](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-line-notify)
* [do-netpie](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-netpie)
* [do-pgsql](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-pgsql)
* [do-storage](https://github.com/igridproject/node-bigstream/wiki/Plugin-Wiki#do-storage)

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
Name : transform  
Description : transform data with javascript data from DI can reference by data or src.data variable


| Parameter  |Type|value |
| ------------- | -- |------------- |
| script  |String or Array of String|Java script  |
| ba64script  |String|Java script encoding base64 format  |

**Example**  
generic pickup value and operator
```
"data_transform": {
    "type": "transform",
    "param" : {
        "script" : [
            "let newdata = {}",
            "newdata.value = src.data.obs.rawvalue/1000",
            "newdata.type = src.data.obs.type",
            "data = newdata"
        ]
    }
}
```

**Example**  
some operation like format datetime
```
"data_transform": {
    "type": "transform",
    "param" : {
        "script" : [
            "let date=src.data.Observe.Time.substring(0,src.data.Observe.Time.indexOf(' ')).split('/')",
            "let time=src.data.Observe.Time.substring(src.data.Observe.Time.indexOf(' ')+1).split(':')",
            "if(date[1].length<2) date[1]='0'+date[1] ",
            "src.data.Observe.Time = date[2]+'-'+date[1]+'-'+date[0]+' '+time[0]+':'+time[1]+':'+time[2]",
            "data = src.data"
        ]
    }
}
```

**Example**  
some complex java script can be embed with base64
```
"data_transform": {
    "type": "transform",
    "param" : {
        "ba64script" : "ZGF0YSA9IHNyYy5kYXRhLnJlZHVjZSgoZmluYWwsIGN1cnJlbnQpID0+IHsKICAgIHZhciBuZXdLZXkgPSBjdXJyZW50LnN0YXRpb24uc3RhdGlvbl9pZDsKICAgIGlmICghZmluYWxbbmV3S2V5XSkgZmluYWxbbmV3S2V5XSA9IHt9OwogICAgZmluYWxbbmV3S2V5XT17CiAgICAgICAgc3RhdGlvbjogY3VycmVudC5zdGF0aW9uLAogICAgICAgIHZhbHVlOiBjdXJyZW50LnZhbHVlLAogICAgICAgIHN0YWdlOihjdXJyZW50LnZhbHVlPj01MCk/KGN1cnJlbnQudmFsdWU+PTgwKT8oY3VycmVudC52YWx1ZT4xMDApPzM6MjoxOjAKICAgIH07CiAgICByZXR1cm4gZmluYWw7Cn0sIHt9KQ=="
    }
}
```
base64 decode version 
```
data = src.data.reduce((final, current) => {
    var newKey = current.station.station_id;
    if (!final[newKey]) final[newKey] = {};
    final[newKey]={
        station: current.station,
        value: current.value,
        stage:(current.value>=50)?(current.value>=80)?(current.value>100)?3:2:1:0
    };
    return final;
}, {})
```
## dt-window-event 
Name : window-event  
Description : create windows event object using FIFO mode. if incoming data is array order is ignore. output of this plug-in is array of window.

| Parameter  |Type|value |
| ------------- | -- |------------- |
| size  |Integer or String| window size default is 1  |
| reject  |String| Need data to fill-in first or not. Default is true|  
| name  |String| window event name |  

**Example**  
window size = 2
```
"data_transform": {
    "type": "window-event",
    "param" : {
        "script" : [
            "size":2,
            "name":"test-windows"
        ]
    }
}
```
To reference data attribute after example  format  
```
{
    "meta": { "_size" : 2 },
    "data": [ 
        { meta : {...}, data : {...} } ,
        { meta : {...}, data : {...} }
    ]
}

```
***
# Data Out  

## do-bssfile  
Name : bssfile  
Description : write data as bss file system. 

| Parameter  |Type|value |
| ------------- | -- |------------- |
| filename  |String| filename  |

## do-call	
Name : call  
Description : sent data output to other job. An array of data will be split automatically.  

| Parameter  |Type|value |
| ------------- | -- |------------- |
| to  |Array of String| job name in bigstream  |

Example call a single job
```
"data_out": {
    "type": "call",
    "param": {
        "to": [
            "next.job"
        ]
    }
}
```
## do-console	

## do-dir	

## do-dweet	

## do-line-notify	

## do-netpie	

## do-pgsql	

## do-storage
