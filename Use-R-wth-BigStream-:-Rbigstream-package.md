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


