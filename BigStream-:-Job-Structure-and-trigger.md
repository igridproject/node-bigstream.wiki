# Table of content
[Job Structure](#Job-Structure)  

[Trigger](#Trigger)
* [Cron](#Cron)
* [HTTP Listener](#HTTP-Listener)
* [Storage Event](#Storage-Event)
* [Narrow Band](#Narrowband-IoT)

# Job Structure
BigStream platform do Data Acquisition, Data integration, Data transformation and connect Data source to Application or IoTs by setup config call "job". BigStream Job are flexible to do single work or multiple work at one. And can chain a lot of job together to do big processing or an Application.

BigStream JSON format to config job like following format:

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
        "type": "storage",
        "param": {
            "storage_name": "test.storage"
        }
    }
}
```
### Job main attribute 
All job must have id (name) and status 
* job_id : name  
* active : true or false  

example
```
"job_id": "myjob1",
"active": "true"
```
### Trigger
Setup how job start working There are many type of triggers see [here](#Trigger) . This section is not required because we can use alternative way to start the job too (by data out "call" standard plugin from another job  

example job work every hours
```
"trigger": {
    "type": "cron",
    "cmd": "* */1 * * *"
}
```
### DI, DT and DO (Data In, Data Transform and Data Out)
Jobs are combine of plugins and work as life cycle. Start by trigger and do DI (Data in) then transform with DT (Data Transform) then DO (Data Out). This section is always required 
 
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
    "type": "storage",
        "param": {
            "storage_name": "test.storage"
    }
}
```
See [BigStream Plugins](https://github.com/igridproject/node-bigstream/wiki/BigStream-:-Plugin-Lists) for more detail foreach plug-in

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
## Narrowband IoT
trigger when data send from nbudp to BigStream
```
"trigger": {
        "type": "nbudp",
        "keyname": "lsrenv"
}
```