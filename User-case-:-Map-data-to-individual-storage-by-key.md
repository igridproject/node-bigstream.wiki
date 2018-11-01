# Map data to individual storage by key
_Author : Krit Punpreuk_
***   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When the data input as json array of record with key. We can use BigStream Data Transformation (DT) "map" plug-in to Map and send to Data Out (DO) as individual for each key.

## Example Scenario
Let we have thermal sensor 200 points and there is a central Web Service API that provide data as format below.
```
[
  {
    "device_id": "101",
    "device_name": "sensor1",
    "datetime": "2018-09-11 10:00:00",
    "temp": "30.31",
  },
  {
    "device_id": "102",
    "device_name": "sensor2",
    "datetime": "2018-09-11 10:00:00",
    "temp": "30.97",
  },
  {
    "device_id": "103",
    "device_name": "sensor3",
    "datetime": "2018-09-11 10:00:00",
    "temp": "30.25",
  },
  ...
  {
    "device_id": "200",
    "device_name": "sensor3",
    "datetime": "2018-09-11 10:00:00",
    "temp": "31.1",
  }  
]
```

Target : get the data and store in BigStream Storage name in format like "thermal.sensor.<device_id>". (total 200 storages!)

### Process Flow:
Work flow design like this one.
```
Data source                                                    BigStream
+---------------+     +----------------------------------------------------------------------------------------+
|               |     |          Job 1                                                Job 2                    |
|               |     | +---------------------+    call by each    +------------------------------------------+|
|               |     | |                     | element in array   |                                          ||
|API Data Source| --> | |DI --> DT --> DO Call|        -->         |DI --> DT Transform data --> DO to Storage||
|               |     | |                     | sensor 101,102,103 |                                          ||
|               |     | +---------------------+                    +------------------------------------------+|
|               |     |                                                                                        |
+---------------+     +----------------------------------------------------------------------------------------+
```
We get data from Restful API by DI then map the array data to each sensor record and put to separate storage by sensor device id.


## BigStream Job
Here are two job. First job for get data and split to each record 1:n and second one to do write storage.


### First job : Pooling Data job
Just get data and map then send to next job. 

* Data In (DI) - plugin "http-request"   
For pooling data from web service with cron setting to run every 5 minute.
* Data Transform (DT) - no plugin use  
* Data Out (DO) - plugin call   
because data is an array so BigStream will split to each call per element in array

**1st job configuration : sensor-data-reader**
```
{
  "job_id": "sensor-data-reader",
  "active": "true",
  "trigger": {
    "type": "cron",
    "cmd": "*/5 * * * *"
  },
  "data_in": {
    "type": "http-request",
    "param": {
      "url": "https://<sensor_data>/get",
      "encoding": "json"
    }
  },
  "data_transform": [
    {
      "type": "noop"
    }
  ],
  "data_out": {
    "type": "call",
    "param": {
      "to": [ "sensor-storage" ]
    }
  }
}
```

### Second job : Storage control job
* Data In (DI) - Input from caller job.   
For these use case are each individual data after map from "sensor-data-reader" job
* Data Transform (DT) - plugin "filter-duplicate"   
We select "device_id" is key and check if data is duplicate or not by datetime value of each sensor device data.
* Data Out (DO) - Normal BigStream storage for each sensor device id

**2nd job configuration : sensor-storage**
```
{
  "job_id": "sensor-storage",
  "active": "true",
  "data_in": {
    "type": "input"
  },
  "data_transform": {
    "type": "filter-duplicate",
    "param": {
      "name": "${data.device_id}",
      "key": "${data.datetime}"
    }
  },
  "data_out": {
    "type": "storage",
    "param": {
      "storage_name": "thermal.sensor.${data.device_id}"
    }
  }
}
```

## Conclusion
With current designed 1:n storage mapping with given key. If there are new device change eg. add new or remove one. As long as Restful API maintain  us same data JSON format structure. These setup will handle correctly. We can see new device storage added or removed device storage no new data push.
