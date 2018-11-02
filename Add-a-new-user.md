Before doing anything on the Server node:
* Make sure that we have enough information about the new user: GitHub username, valid institutional email address, and a valid Institution
* Add this new user to the ESDL user list spreadsheet in ESDL Project directory

Do the following on the Server node:
* Make sure no user notebook services are running (by running `docker service ls`)
* Stop jupyterhub service `docker stack rm jupyterhub`
* `vim [jupyterhub-swarm dir]/userlist`, add the new user
* Rebuild jupyterhub image `docker rmi jupyterhub && docker build -f Dockerfile.jupyterhub -t jupyterhub .`
* Start jupyterhub `docker stack deploy --compose-file docker-compose.yml jupyterhub`
* Go to the Jupyterhub homepage and see if the new user is visible on the admin page (must run as an admin user).

After successful addition of the new user:
* Send an email to the said user using the email template located at ESDL Project directory