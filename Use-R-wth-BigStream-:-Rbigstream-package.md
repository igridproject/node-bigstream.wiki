*Current document guide and Rbigstream package compatible with Bigstream Storage API version 1.2 or above  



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

Get the last 10 object from storage “trb.casecount.26.province.2018”
```
df <- storage.read(storage_name,last=10)
```

Get the 1st 5 objects of the last 10 objects 
```
df <- storage.read(storage_name,last=10,limit=5)
```

### field parameter
Get the meta of objects
```
storage.read(storage_name,from=1,limit=3,field="meta")
```

Get the meta except "_id" column
```
storage.read(storage_name,from=1,limit=3,field="_meta")
```

Get only the object id 
```
storage.read(storage_name,from=1,limit=3,field="id")
```


