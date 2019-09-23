# Table of content
[Job Structure](#Job-Structure)  

[Trigger](#Trigger)
* [Cron](#Cron)
* [HTTP Listener](#HTTP-Listener)
* [Storage Event](#Storage-Event)
* [Narrow Band](#Narrow-Band)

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

Following are section of DI, DT and DO (Data Input, Data Transform and Data Out). This section is always required 
 
See [here](https://github.com/igridproject/node-bigstream/wiki/Job-Plugin-Wiki) for more detail for each plug-in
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