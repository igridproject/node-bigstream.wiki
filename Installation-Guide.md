# Installation guide
[Bigstream Docker](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#bigstream-docker)  
[Linux Ubuntu](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#linux-ubuntu)

## Linux Ubuntu
Require Ubuntu 16.04 (LTS) or more
### Prerequisites
Redis and RabbitMQ server

### Install Redis 
1. Install Redis packages:
```
sudo apt-get update 
sudo apt-get install -y redis-server
```
2. Redis configuration:
```
sudo sed -i 's/appendonly no/appendonly yes/g' /etc/redis/redis.conf
sudo sed -i 's/bind 127.0.0.1/bind 0.0.0.0/g' /etc/redis/redis.conf
```
3. Start/Restart Service
```
sudo service redis-server restart
```
### Install RabbitMQ (deprecated)
1. Install RabbitMQ packages:
```
sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"
wget -O - "https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc" | sudo apt-key add -
echo 'deb https://dl.bintray.com/rabbitmq/debian xenial erlang-20.x' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
sudo apt-get update 
sudo apt-get install -y rabbitmq-server
```
2. RabbitMQ configuration:
```
echo '[rabbitmq_management].' | sudo tee /etc/rabbitmq/enabled_plugins
echo '[{rabbit, [{loopback_users, []}]}].' | sudo tee /etc/rabbitmq/rabbitmq.config
```
3. Start/Restart Service
```
sudo service rabbitmq-server restart
```

### Install bigstream
1. Install packages: 
```
sudo apt-get update  
sudo apt-get install -y curl wget git python3 libssl-dev
```
2. Install nodeJS:
```
sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -
sudo apt-get install -y nodejs build-essential
```  
3. Install PM2:
```
sudo npm install -y pm2 -g
sudo npm install pm2@latest -g
pm2 update
```
4. clone lastest version bigstream:
```
git clone -b dev https://github.com/igridproject/node-bigstream.git ~/node-bigstream
npm install --prefix ~/node-bigstream
sudo mkdir -p /var/bigstream/data
sudo chown -R $USER:$USER /var/bigstream/data
```
5. Setup node-bigstream configuration file:
```
cd ~/node-bigstream
cp conf/template/*.json conf/
sed -i 's/redis-server/127.0.0.1/g' ~/node-bigstream/conf/memstore.json
sed -i 's/rabbitmq-server/127.0.0.1/g' ~/node-bigstream/conf/amqp.json
sed -i 's/rabbitmq-server/127.0.0.1/g' ~/node-bigstream/conf/mqtt.json
sed -i 's/bigstream-server/127.0.0.1/g' ~/node-bigstream/conf/storage.json
node script/install_plugins.js
```

### Post Installation 
Set pm2 to autostart
```
sudo su
pm2 startup
exit
```

### Start bigstream service
```
pm2 start pm2-default.json
pm2 save
```
### Monitor bigstream process
```
pm2 monit
```
### Default Control API access
```
http://<server-ipaddress>:19980/v1.2/jobs
```
### Default Storage API access
```
http://<server-ipaddress>:19080/v1.2/storage
```

## Bigstream Docker
1. Install Docker and Docker-compose  
[Docker Installation Guide](https://docs.docker.com/install/)  
[Compose Installation Guide](https://docs.docker.com/compose/install/)
2. See Bigstream-docker [here](https://github.com/igridproject/bigstream-docker)
