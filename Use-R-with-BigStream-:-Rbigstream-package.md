*Current document guide and Rbigstream package compatible with Bigstream Storage API version 1.2 or above  

## Table of content
[Package installation](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#package-installation)  
[Usage](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#usage)  
* [Load package](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#load-package)  
* [Setup connection configuration to BigStream Storage API](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#setup-connection-configuration-to-bigstream-storage-api)  
* [Get storage information](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#get-storage-information)  
* [Read a list of objects from storage](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#read-a-list-of-objects-from-storage)  
* [Put data to storage](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#put-data-to-storage)  
* [Save data to storage](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#save-data-to-storage)  
* [Help manual](https://github.com/igridproject/node-bigstream/wiki/Use-R-with-BigStream-:-Rbigstream-package#help-manual)  

# Package installation
1. install devtools, jsonlite and dplyr with R command
```
install.packages("devtools")
install.packages("jsonlite")
```
2. install latest version Rbigstream from github 
```
devtools::install_github("igridproject/Rbigstream")
```

# Usage
## Load package
```
library(Rbigstream)
library(jsonlite)
```

## Setup connection configuration to BigStream Storage API
bs.connect(host, storage_name, token)
```
host <- "http://<bigstream-storage-apt:port>/v1.2"
storage_name <- "test.example"
token <- ""  # if no token
bs.connect(host, storage_name, token)
```
output
```
Set up Bigstream host to http://<bigstream-storage-apt:port>/v1.2/storage
[1] "http://<bigstream-storage-apt:port>/v1.2/storage"
```
## Get current storage list
storage.list()
```
storage.list() 
```
output
```
call Bigstreram API ->  https://api.tanrabad.org/bs1.2/storage 
 [1] "rbigstream.example.pub"                    "test.csv"                             
 [3] "test.image"                                "test.example"                                                       

```

## Get storage information
storage.stat(storage_name)
```
storage.stat(storage_name) # storage.stat("test.example")
```
output
```
$storagename
[1] "test.example"

$count
[1] 457

$filename
[1] "test/example.bss"

$filesize
[1] 15918813
```

## Read a list of objects from storage
### from, to and limit parameter

Get the first 10 objects by default from storage 
```
df <- storage.read(storage_name)
```

Get 5 objects starting from the 5th object from storage
```
df <- storage.read(storage_name, from=5, limit=5)
```

Get the last 10 object from storage
```
df <- storage.read(storage_name,last=10)
```

Get the 1st 5 objects of the last 10 objects 
```
df <- storage.read(storage_name,last=10,limit=5)
```

### field parameter
Get the only meta of objects
```
df <- storage.read(storage_name,from=1,limit=3,field="meta")
```

Get the only meta except "_id" column
```
df <- storage.read(storage_name,from=1,limit=3,field="_meta")
```

Get only the object id 
```
df <- storage.read(storage_name,from=1,limit=3,field="id")
```

Get only the data of objects with object ids
```
df <- storage.read(storage_name,from=1,limit=3,field="data")
```

Get only the data of objects without object ids
```
df <- storage.read(storage_name,from=1,limit=3,field="_data")
```
### flatten parameter
the flatten parameter is TRUE by default. if false the result from function are in JSON format

Get the object without flatten data format (JSON)
```
json_data <- storage.read(storage_name,limit=1,flatten = FALSE)
prettify(json_data)
```
output
```
[
    {
        "_id": "00000000000000015b25f396",
        "data": {
            "type_code": "00",
            "type_name": "Non-define",
            "data": [
                {
                    "province_code": "00",
                    "province_name": "All",
                    "data": [
                        {
                            ...
                        }
                    ]
                }
           ]
       }
   }
]
```
## Get an object from storage
Similar to read command but return only 1 record

Get the latest object stored in storage_name 
```
last <- storage.get(storage_name)
```

Get an object by index parameter. Index start from 1 and if given negative order data will return from last to first object order (-1, -2, -3, …)  
```
data <- storage.get(storage_name,index=1)
```

Get an object by a specific key (search by “_key” field in meta of current storage)
```
storage.get(storage_name,key="201818")
```
## Put data to storage
This command append data on target storage
```
storage.put(storage_name = "test.putdata", df)
```

## Save data to storage
This command overwrite data on target storage
```
storage.save(storage_name = "test.putdata", df)
```

## Help manual
```
?bs.connect
?storage.list
?storage.get
?storage.read
?storage.put
?storage.stat
```


