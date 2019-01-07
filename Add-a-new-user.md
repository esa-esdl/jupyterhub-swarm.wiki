**Adding a new user**:
* Make sure that we have enough information about the new user: GitHub username, valid institutional email address, and a valid Institution
* Add this new user to the ESDL user list spreadsheet in ESDL Project directory (\\bcserver2\fs1\projects\ongoin\ESDL)
* Add the user to the jupyterhub using the 'add users' button in the top left corner
* Login to the jupyterhub server (80.158.3.253, user user ubuntu and esdl certificate)
* Add new user to userlist `vim/nano [jupyterhub-swarm dir]/userlist`
* Send an email to the said user using the email template located at ESDL Project directory

**Refreshing the jupyterhub node**:
* Make sure no user notebook services are running (by running `docker service ls`)
* Stop jupyterhub service `docker stack rm jupyterhub`
* Rebuild jupyterhub image `docker rmi jupyterhub && docker build -f Dockerfile.jupyterhub -t jupyterhub .`
* Start jupyterhub `docker stack deploy --compose-file docker-compose.yml jupyterhub`
* Go to the Jupyterhub homepage and see if the service is running.

