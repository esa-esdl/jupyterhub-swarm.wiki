# Overview
The purpose of this Jupyterhub system is to provide an environment where each registered user can have their own Jupyter Notebook and access Earth System Data Lab (ESDL) datacube using the pre-installed Python, Julia, or R API. 
# Architecture
[[images/jupyterhub-otc-component-diagram.png]]
# Hardware resources
[[images/jupyterhub-otc-resource-diagram.png]]
At the moment, there are two VMs that form the system:
### Jupyterhub server
* 2 cores
* 8 GB RAM
* 100 GB storage
### Node 1
* 8 cores
* 64 GB RAM
* 100 GB storage

# Technology stack
### Operating system
* Ubuntu 16.04.2 LTS

### Docker
* version 17.03.1-ce
* API version: 1.27
* compose: v3

### Jupyterhub
* based on [jupyterhub/jupyterhub-onbuild:0.7.2](https://hub.docker.com/r/jupyterhub/jupyterhub-onbuild/) image
* [oauthenticator](https://github.com/jupyterhub/oauthenticator) 0.6.1
* [swarmspawner](https://github.com/CAB-LAB/SwarmSpawner)

### Jupyter
* uses [cablab/r-nb](https://hub.docker.com/r/cablab/r-nb/)
* Python3 bundled in Conda installation (list of packages can be found in [Dockerfile](https://github.com/CAB-LAB/jupyterhub-swarm/blob/master/cablab-singleuser-python-nb/Dockerfile))
* [cablab-core](https://github.com/CAB-LAB/cablab-core)
* [gridtools](https://github.com/CAB-LAB/gridtools)
* Julia 0.5.0
* R 3.4.1-2xenial0