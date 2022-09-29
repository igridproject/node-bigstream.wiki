# Installation guide
* [Bigstream Docker](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#bigstream-docker)
* [Linux Ubuntu](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#linux-ubuntu)
  * [Container Method](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#container-method)
    * [Prerequisites](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#prerequisites)
      * [Image pull method](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#image-pull-method)
      * [Custom build image method](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#custom-build-image-method)
  * [Packages method](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#packages-method)
    * [Install Redis](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#install-redis-official-docs)
    * [Install RabbitMQ (deprecated)](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#install-rabbitmq-deprecated)
    * [Install BigStream](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide#install-bigstream)


## Linux Ubuntu
Require Ubuntu 18.04 (LTS) or more

### Container method

#### Prerequisites
Docker engine [See install docs here](https://docs.docker.com/engine/install/)

##### Image pull Method
**Fast and easy install**
1. create docker-compose.yml
```
version: '3'
services:
  bigstream:
    image: "${BIGSTREAM_IMG}"
    container_name: bs_bigstream
    restart: always
    depends_on:
     - redis
     - rabbitmq
    networks:
     - bsnet
    ports:
     - "19980:19980"
     - "19080:19080"
     - "19180:19180"
     - "19150:19150/udp"
    environment:
     - "BS_SECRET=${BS_SECRET}"
     - "BSCONFIG_HTTPLISTENER_MAXBODY=128mb"
     - "BS_NUM_WORKER=${BS_NUM_WORKER}"
     - "BS_NUM_READER=${BS_NUM_READER}"
     - "TZ=Asia/Bangkok"
    volumes:
     - ${VOLUME:-./volume}/bigstream/data:/var/bigstream/data
  redis:
    image: "redis:${REDIS_TAG}"
    command: redis-server --appendonly yes
    container_name: bs_redis_server
    restart: always
    networks:
       bsnet:
          aliases:
             - redis-server
    ports:
     - "6379:6379"
    volumes:
     - ${VOLUME:-./volume}/redis/data:/data
  rabbitmq:
    image: "igridproject/rabbitmq"
    command: rabbitmq-server --hostname rabbitmq-server
    container_name: bs_rabbitmq_server
    restart: always
    networks:
       bsnet:
          aliases:
             - rabbitmq-server
    ports:
     - "5672:5672"
networks:
  bsnet:
     driver: bridge
```

2. create .env config and edit BS_SECRET
```
BIGSTREAM_IMG=igridproject/bigstream:dev
BS_SECRET=changeit
REDIS_TAG=4
PREFIX_NO=19
BS_NUM_WORKER=4
BS_NUM_READER=1
VOLUME=/var/docker-volume
```

3. Deploy with docker compose command
```
docker compose up -d
```

##### Custom build Image method
For advanced user or plugin development before build production image.

1. Download lastest bigstream version from repo:
```
git clone -b dev https://github.com/igridproject/node-bigstream.git ~/node-bigstream
```

2. After done customize plugin run docker build command
*Known issue edit Dockerfile and change any "python" to "python3" . This issue will be fix in next release.
```
docker build --no-cache -t bigstream:custom .
```

3. follow instruction in Image pull Method
*Different change BIGSTREAM_IMG value in .env config in step 2 to "bigstream:custom"
 
***

### Packages method  
Redis
#### Install Redis [Official docs](https://redis.io/docs/getting-started/installation/install-redis-on-linux/)
If you're running a very minimal distribution (such as a Docker container) you may need to install lsb-release first:
```
sudo apt install lsb-release
```
1. Add the repository to the apt index, update it, and then install:  
```
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt-get update
sudo apt-get install redis
```
2. Install and configuration:  
```
sudo sed -i 's/appendonly no/appendonly yes/g' /etc/redis/redis.conf
sudo sed -i 's/bind 127.0.0.1/bind 0.0.0.0/g' /etc/redis/redis.conf
```

***

#### Install RabbitMQ (deprecated)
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

***

#### Install BigStream
1. Install packages: 
```
sudo apt-get update  
sudo apt-get install -y curl wget git python3 libssl-dev
```
2. Install nodeJS and pm2 and Then copy/paste the displayed command from `pm2 startup` into the terminal:

```
sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -
sudo apt-get install -y nodejs build-essential
sudo npm install -y pm2 -g
sudo npm install pm2@latest -g
pm2 update
pm2 startup
```

3. Download lastest bigstream version from repo:
```
git clone -b dev https://github.com/igridproject/node-bigstream.git ~/node-bigstream
npm install --prefix ~/node-bigstream
```
4. Setup data path for bigstream:  
```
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
6. Start bigstream service and save startup script in pm2
```
pm2 start pm2-default.json
pm2 save
```
Monitor bigstream process
```
pm2 monit
```




## Default Control API access
```
http://<server-ipaddress>:19980/v1.2/jobs
```
## Default Storage API access
```
http://<server-ipaddress>:19080/v1.2/storage
```
