# Overview
The purpose of this Jupyterhub system is to provide an environment where each registered user can have their own Jupyter Notebook and access Earth System Data Lab (ESDL) datacube using the pre-installed Python, Julia, or R API. 
# Architecture
[[images/jupyterhub-otc-component-diagram.png]]
# Hardware resources
[[images/jupyterhub-otc-resource-diagram.png]]
Our current state (19.09.18) of Jupyterhub system at OTC is reflected in the image above. Two node workers are running 24/7. Additional nodes are manually added when more users are anticipated.

# Technology stack
### Operating system
* Ubuntu 16.04.4 LTS

### Docker
* version 18.03.1-ce
* API version: 1.37
* compose: v3

### Jupyterhub
* based on [jupyterhub/jupyterhub-onbuild:0.8.1](https://hub.docker.com/r/jupyterhub/jupyterhub-onbuild/) image
* [oauthenticator](https://github.com/jupyterhub/oauthenticator) 0.6.1
* [swarmspawner](https://github.com/CAB-LAB/SwarmSpawner)

### Jupyter
* uses [cablab/r-nb](https://hub.docker.com/r/cablab/r-nb/)
* Python3 bundled in Conda installation (list of packages can be found in [Dockerfile](https://github.com/esa-esdl/jupyterhub-swarm/blob/master/cablab-singleuser-python-nb/Dockerfile)). Note that this is not a comprehensive list, some packages had been installed on [base notebook image](https://github.com/jupyter/docker-stacks/blob/master/base-notebook/Dockerfile)
* [esdl-core](https://github.com/esa-esdl/esdl-core)
* [gridtools](https://github.com/esa-esdl/gridtools)
* Julia 0.6.2
* R 3.5