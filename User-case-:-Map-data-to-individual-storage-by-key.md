# Map data to individual storage by key
   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When the data input as json array of record with key. We can use BigStream Data Transformation (DT) "map" plug-in to Map and send to Data Out (DO) as individual for each key.

## Example Scenario
We have thermal sensor 200 points and have a central Web Service API that provide data as format below.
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

Target : Obtain data and keep in BigStream Storage name as thermal.sensor.<device_id> (200 storages).

### Process Flow:
```
+---------------+      +---------------------------------------------------------------------+
|               |      |                                                                     |
|               |      |                                         +--> DO Storage sensor 101  |
|               |      |                                         +--> DO Storage sensor 102  |
|API Data Source| ---> | BigStream DI ---> DT Mapping plugin --->+--> DO Storage sensor 103  |
|               |      |                                         +-->           ...          |
|               |      |                                         +--> DO Storage sensor 200  |
|               |      |                                                                     |
+---------------+      +---------------------------------------------------------------------+
```

## BigStream Job
### Pooling Data job
* Data In (DI) - plugin "http-request" for pooling data from web service and cron setting to run every 5 minute 
* Data Transform (DT) - plugin "map" to map array of record to individual record for each sub-job. We select "device_id" as key. 
* Data Out (DO) - plugin call to send each map data for individual job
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
      "type": "map",
      "param": {
        "script": [ "data=src.data" ]
      }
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

### Storage control job
* Data In (DI) - input from caller job in this use case are each individual data from "sensor-data-reader" job
* Data Transform (DT) - plugin "filter-duplicate" to check if data is duplicate or not base on datetime of each sensor device data
* Data Out (DO) - normal BigStream storage for each sensor device id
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
With current designed if there are new device change, add new or remove one. As long as Data source maintain same JSON format structure This setup still work correctly. We can see new device id storage added or removed device storage no new data push.
