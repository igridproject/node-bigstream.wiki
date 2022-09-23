# Installation guide
[Bigstream Docker](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#bigstream-docker)  
[Linux Ubuntu](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#linux-ubuntu)

## Linux Ubuntu
Require Ubuntu 18.04 (LTS) or more

### Prerequisites
Docker engine for custom RabbitMQ image see [Docker Installation Guide](https://docs.docker.com/install/)  
Redis

### Packages method 
#### Install Redis [Official docs](https://redis.io/docs/getting-started/installation/install-redis-on-linux/)
Prerequisites:  
If you're running a very minimal distribution (such as a Docker container) you may need to install lsb-release first:
```
sudo apt install lsb-release
```
Add the repository to the apt index, update it, and then install:  
```
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt-get update
sudo apt-get install redis
```
Install and configuration:  
```
sudo sed -i 's/appendonly no/appendonly yes/g' /etc/redis/redis.conf
sudo sed -i 's/bind 127.0.0.1/bind 0.0.0.0/g' /etc/redis/redis.conf
```

#### Install RabbitMQ (deprecated)
Install RabbitMQ packages:
```
sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"
wget -O - "https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc" | sudo apt-key add -
echo 'deb https://dl.bintray.com/rabbitmq/debian xenial erlang-20.x' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
sudo apt-get update 
sudo apt-get install -y rabbitmq-server
```
RabbitMQ configuration:
```
echo '[rabbitmq_management].' | sudo tee /etc/rabbitmq/enabled_plugins
echo '[{rabbit, [{loopback_users, []}]}].' | sudo tee /etc/rabbitmq/rabbitmq.config
```
#### Install bigstream
Install packages: 
```
sudo apt-get update  
sudo apt-get install -y curl wget git python3 libssl-dev
```
Install nodeJS, pm2 and setup pm2 startup:
```
sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -
sudo apt-get install -y nodejs build-essential
sudo npm install -y pm2 -g
sudo npm install pm2@latest -g
pm2 update
pm2 startup
```
Then copy/paste the displayed command onto the terminal  

download lastest bigstream version from repo:
```
git clone -b dev https://github.com/igridproject/node-bigstream.git ~/node-bigstream
npm install --prefix ~/node-bigstream
```
setup data path for bigstream:  
```
sudo mkdir -p /var/bigstream/data
sudo chown -R $USER:$USER /var/bigstream/data
```
Setup node-bigstream configuration file:
```
cd ~/node-bigstream
cp conf/template/*.json conf/
sed -i 's/redis-server/127.0.0.1/g' ~/node-bigstream/conf/memstore.json
sed -i 's/rabbitmq-server/127.0.0.1/g' ~/node-bigstream/conf/amqp.json
sed -i 's/rabbitmq-server/127.0.0.1/g' ~/node-bigstream/conf/mqtt.json
sed -i 's/bigstream-server/127.0.0.1/g' ~/node-bigstream/conf/storage.json
node script/install_plugins.js
```
Start bigstream service
```
pm2 start pm2-default.json
pm2 save
```
Monitor bigstream process
```
pm2 monit
```


### Container method
//todo

## Default Control API access
```
http://<server-ipaddress>:19980/v1.2/jobs
```
## Default Storage API access
```
http://<server-ipaddress>:19080/v1.2/storage
```
