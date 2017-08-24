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


## Swarm configuration

## Jupyterhub configuration

## Notebook images