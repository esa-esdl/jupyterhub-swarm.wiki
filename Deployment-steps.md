## Before installation
Make sure that you have a look at the hardware and software specifications in which the following instruction is valid. They are available [here](https://github.com/CAB-LAB/jupyterhub-swarm/wiki/Jupyterhub-Setup-at-EODC#hardware-resources).

## Install Docker
### If old Docker installation exists
```bash
sudo apt-get remove docker.io docker-engine
sudo rm -r /var/lib/docker/
```
### Installation
```bash
sudo apt-get update
sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88 # to verify that the fingerprint is 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce=17.03.1~ce-0~ubuntu-xenial
```
### First time only
```bash
sudo groupadd docker
sudo usermod -aG docker <username>
```

### (optional) Enable on start-up
```bash
sudo systemctl enable docker
```

## Environment specific configuration
### EODC
EODC Openstack seems to use lower Maximum Transmission Unit (MTU) values and Docker container does not infer this value. As a result, connection to https sites always failed. Extra configuration when starting up Docker daemon is needed ([link1](https://stackoverflow.com/questions/35300497/docker-container-not-connecting-to-https-endpoints) [link2](https://rahulait.wordpress.com/2016/02/28/modifying-default-mtu-for-docker-containers/))
```bash
sudo cp /lib/systemd/system/docker.service /etc/systemd/system/docker.service
sudo vim /etc/systemd/system/docker.service
	# modify "ExecStart=/usr/bin/dockerd -H fd://" to "ExecStart=/usr/bin/docker daemon -H fd:// --mtu=1450"
sudo systemctl daemon-reload
sudo service docker restart
```
Unfortunately, that is not enough. The default `docker_gwbridge`(which is used as a default swarm network) had been created with the default MTU value (1500). This has to be deleted and re-created.
```bash
sudo apt-get install bridge-utils
sudo service docker stop
sudo ifconfig docker_gwbridge down
sudo brctl delbr docker_gwbridge
brctl show docker_gwbridge # to see if docker_gwbridge has been removed, should have this message "can't get info No such device"
sudo service docker start
# at this point, the docker_gwbridge is somehow automatically created. Try removing it
# First remove the attached container(s) to this network. See: https://docs.docker.com/engine/swarm/networking/#customize-the-docker_gwbridge
docker network disconnect -f docker_gwbridge gateway_ingress-sbox
docker network rm docker_gwbridge
docker network create --subnet 172.18.0.0/16 --opt com.docker.network.bridge.name=docker_gwbridge --opt com.docker.network.bridge.enable_icc=false --opt com.docker.network.bridge.enable_ip_masquerade=true --opt com.docker.network.driver.mtu=1450 docker_gwbridge
sudo service docker restart
```
Finally, the following options needs to be added to `docker-compose.yml`. 
```
networks:
   swarmnet:
   docker_gwbridge:
      driver: bridge
      driver_opts:
         com.docker.network.driver.mtu: 1450
```
### Firewall
For environments protected by Firewall, the following port numbers need to be allowed.
* Port **7946** TCP/UDP for container network discovery.
* Port **4789** TCP/UDP for the container overlay network.
* TCP port **2377** for cluster management communications.
* TCP and UDP port **2049** for NFS server.
* TCP and UDP port **111** for rpcbind/sunrpc (for NFS).
* TCP **8081** presumably for the notebook server to communicate with the hub (need more information)
* TCP **8888** presumably to communicate with the notebook server (need more information)
* TCP **443** for the HTTPS connection to the hub

## Swarm configuration


## Jupyterhub configuration

## Notebook images