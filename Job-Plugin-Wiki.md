# Table of content
[Job Structure](#Job-Structure)  

[Trigger](#Trigger)
* [Cron](#Cron)
* [HTTP Listener](#HTTP-Listener)
* [Storage Event](#Storage-Event)
* [Narrow Band](#Narrow-Band)

[Data In](#data-in)  
* [di-http-request](#di-http-request)  
* [di-input](#di-input)  
* [di-sftp-filesync](#di-sftp-filesync)  

[Data Transform](#data-transform)

* [dt-filter-condition](#dt-filter-condition)
* [dt-filter-duplicate](#dt-filter-duplicate)	
* [dt-map](#dt-map)	
* [dt-noop](#dt-noop)
* [dt-reduce](#dt-reduce)	
* [dt-transform](#dt-transform)
* [dt-window-event](#dt-window-event)  

[Data Out](#data-out)  

* [do-bssfile](#do-bssfile)
* [do-call](#do-call)
* [do-console](#do-console)
* [do-dir](#do-dir)
* [do-dweet](#do-dweet)
* [do-line-notify](#do-line-notify)
* [do-netpie](#do-netpie)
* [do-pgsql](#do-pgsql)
* [do-storage](#do-storage)

# Job Structure
BigStream job config have following format:

```
{
    "job_id": "jobname",
    "active": "true",
    "trigger": {
        "type": "cron",
        "cmd": "* */1 * * *"
    },
    "data_in": {
        "type": "input"
    },
    "data_transform": {
        "type": "transform",
         "param": {
             "script": "meta={},data={'field':'src.datatype','value':src.value}"
         }
    },
    "data_out": {
        "type": "call",
        "param": {
            "to": "job.linenotify"
        }
    }
}
```
first section is main attribute id (name) and active (true or false). This section is required.
```
    "job_id": "jobname",
    "active": "true"
```
Next is the trigger section. There are 3 type of triggers see [here](#Trigger) . This section is not required because we can use alternative way to start the job too (by call from another job via do-call plugin)
```
    "trigger": {
        "type": "cron",
        "cmd": "* */1 * * *"
    }
```

Following are section of DI, DT and DO (Data Input, Data Transform and Data Out). This section is always required too
```
    "data_in": {
        "type": "input"
    },
    "data_transform": {
        "type": "transform",
         "param": {
             "script": "meta={},data={'field':'src.datatype','value':src.value}"
         }
    },
    "data_out": {
        "type": "call",
        "param": {
            "to": "job.linenotify"
        }
    }
```
# Trigger
## Cron
same as cron in Linux  
**Example**  
every hours
```
    "trigger": {
        "type": "cron",
        "cmd": "* */1 * * *"
    }
```
every 10 seconds
```
    "trigger": {
        "type": "cron",
        "cmd": "*/10 * * * * *"
    }
```

## HTTP Listener
This trigger make BigStream open http listener port (Default are port 19180)

We can push data to BigStream on follwing URL
`http://<bigstream-server-url:19180>/<appkey>`  
In case use JWT for access control
`http://<bigstream-server-url:19180>/<vouser>.<appkey>`  

Get method at http://<bigstream-server-url:19180/ex01?name=krit
```
    "trigger": {
        "type": "http",
        "appkey": "ex01",
        "method": "get"
    }
```

data in BigStream
```
{ "name" : "krit"}
```
Also open as POST method
```
    "trigger": {
        "type": "http",
        "appkey": "ex01",
        "method": "post"
    }
```
**NOTE**  
same appkey will apply to all job work that use same appkey  

## Storage Event
It trigger job when new data is written on given storage name 
```
  "trigger": {
    "type": "storage",
    "storage_name": "raindata",
    "event": "newdata"
  }
```
Data given by Storage Event
```
{
    "object_type" : "storage_event_data",
    "event': "newdata",
    "storage_name" : "<storage name>",
    "resource_id" : "<object_id>",
    "resource_location": "data url"
}
```
## Narrow Band
trigger when data send from nbudp to BigStream
```
    "trigger": {
        "type": "nbudp",
        "keyname": "lsrenv"
    }
```
## 

# Data In
## dt-example  
Name : example  
Parameter : none  
Example plug-in template for customize  

## di-http-request  
Name : http-request   
Description : setup http get request to specific url with customizable option

| Parameter  |Type|value |
| ------------- | -- |------------- |
| url  |String|URL to get data  |
| encoding  |String|json or binary  |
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

Get in text format  
```
"data_in": {
    "type": "http-request",
    "param": {
      "url": "http://example.net",
      "encoding": "text"
    }
}
```

Some complex usage 
```
"data_in": {
    "type": "http-request",
    "param": {
      "url": "http://example.net?query=${data.key}",
      "encoding": "text"
    }
}
```
## di-input  
Name : input   
Description : standard input plug-in no parameter require  

**Example**    
```
"data_in": {
    "type": "input"
}
```
## di-sftp-filesync  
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
Description : create filter to customize reject condition. reject data when condition is true.

| Parameter  |Type|value |
| ------------- | -- |------------- |
| condition  |String |Java script |

**Example**  
reject data (no action) if temperature value less than 30
```
"data_transform": {
    "type": "filter-condition",
    "param" : {
        "condition":"data.temperature < 30"
    }
}
```

## dt-filter-duplicate	
Name : dt-filter-duplicate  
Description : check if data is duplicate then reject it.  
_Note : This plugin implement with object-hash. When use object as key. it ignore inside properties order in object._

| Parameter  |Type|value |
| ------------- | -- |------------- |
| name  |String | text or Java script |
| key  |String | text or Java script |

**Example**  
reject data (no action) if new temperature value data is same
```
"data_transform": {
    "type": "filter-duplicate",
    "param" : {
        "name":"temp",
        "key":"${data.temperature}"
    }
}
```
**Example**  
more complex.  
reject data (no action) if new temperature value data is same for each station
```
"data_transform": {
    "type": "filter-duplicate",
    "param" : {
        "name":"${data.station_id}",
        "key":"${data.temperature}"
    }
}
```

## dt-map	
Name : map  
Description : Map array data to object and custom script. Same as map function in javascript.  

| Parameter  |Type|value |
| ------------- | -- |------------- |
| script  | Array of String | Java script |

**Example**  
map data and calculate new attribute.
```
"data_transform": {
    "type": "map",
    "param" : {
        "script": [
            "let newdata",
            "let max_temp = 80",
            "newdata.temp_percent = src.data.temp*100/max_temp",
            "newdata.light_percent = (1-src.data.light)*100",
            "data = newdata"
        ]
    }
}
```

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
Description : write directly as bss file system on disk. 

| Parameter  |Type|value |
| ------------- | -- |------------- |
| filename  |String| filename  |

**Example**  
write to data.bss
```
"data_out": {
    "type": "bssfile",
    "param": {
        "filename": "data"
    }
}
```

## do-call	
Name : call  
Description : sent data output to other job. An array of data will be split automatically.  

| Parameter  |Type|value |
| ------------- | -- |------------- |
| to  |Array of String| job name in bigstream  |

**Example**  
call a single job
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
Name : console  
Description : output meta and data to console log. This plugin no need parameter.  

**Example**
```
"data_out": {
    "type": "console"
}
```

## do-dir	
Name : dir  
Description : output data as text file. In given directory path.  

| Parameter  |Type|value |
| ------------- | -- |------------- |
| path  |String| directory path  |

**Example**
```
"data_out": {
    "type": "dir",
    "param" : {
        "path":"/var/data/"
    }
}
```

## do-dweet	
Name : dweet  
Description : output data to dweet service (https://dweet.io). dweet thing must be unique name.

| Parameter  |Type|value |
| ------------- | -- |------------- |
| thing  |String| dweet thing name  |

**Example**
```
"data_out": {
    "type": "dweet",
    "param" : {
        "thing":"example-thing-name"
    }
}
```

## do-line-notify	
Name : line-notify  
Description : output data line-notify service. see [https://notify-bot.line.me](https://notify-bot.line.me) for more infomation

| Parameter  |Type|value |
| ------------- | -- |------------- |
| token  |String| line-notify token  |
| message  |String or | text message (can use java script expression)  |
| image_url  |String| image url (can use java script expression)  |

**Example**  
Basic
```
"data_out": {
    "type": "line-notify",
    "param" : {
        "token" : "...token...",
        "message" : "Hello from Bigstream"
    }
}
```

**Example**  
Use with script
```
"data_out": {
    "type": "line-notify",
    "param" : {
        "token" : "...token...",
        "message" : "Hello from Bigstream you data is ${data.value}."
    }
}
```

## do-netpie	
Name : netpie  
Description : output to NETPIE.  

| Parameter  |Type|value |
| ------------- | -- |------------- |
|  || |
|  || |

## do-pgsql  
Name : pgsql  
Description : output to Postgresql Database  

| Parameter  |Type|value |
| ------------- | -- |------------- |
|  || |
|  || |

## do-storage
Name : storage  
Description : output Bigstream storage. "." equal sub directory path  
eg. test.name1 is /bigstream-rootdata>/test/names.bss

| Parameter  |Type|value |
| ------------- | -- |------------- |
| storage  |String| storage name (can use java script expression)   |

**Example**  
Basic store in /bigstream-rootdata/test/pub.bss  
```
"data_out": {
    "type": "storage",
    "param" : {
        "storage_name" : "test.pub"
    }
}
```

**Example**  
use with script /bigstream-rootdata/test/<id from data>/pub.bss 
```
"data_out": {
    "type": "storage",
    "param" : {
        "storage_name" : "test.${data.id}.pub"
    }
}
```