### Dockerfile

The recipe of the images is available at [jupyterhub-swarm](https://github.com/esa-esdl/jupyterhub-swarm) repo. There are three different recipes and the other of image creation is as follows:
* cablab-singleuser-python-nb
* cablab-singleuser-julia-nb
* cablab-singleuser-r-nb

The reason of this separation is that previously the image was built in Dockerhub and it very often failed because the build took a long time and Dockerhub has a time limit on each build. 

quay.io is linked to `jupyterhub-swarm` repository such that each change in the repository will trigger a new build. However, be careful about the order in which an image is built. For example, for a change in the python notebook, first build the Python image, and then the Julia, and then the R so that in the final image (the R image), the change in the Python image is carried over.

### Remote Repository

The building and the storage of ESDL Jupyter NB/Lab Docker image is done at [quay.io](https://quay.io/user/esdc)