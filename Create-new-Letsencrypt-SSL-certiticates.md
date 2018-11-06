## SSL certificate generation and deployment
Here is how to create new SSL certificates in the case of first time installation or expiry of the old certificates.
#### Install certbot

More comprehensive information can be found [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04#step-1-install-certbot).
```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot
```
#### Stop running Jupyterhub service
Before executing the command below, make sure that there are no active users on the platform. This can be done by going to the admin page of the platform and check the `Last seen` time. The best is to do it outside business hours. 
```bash
docker stack rm jupyterhub
```

#### Create certificate
```bash
sudo certbot certonly #choose standalone, and then enter the domain name
```

#### Copy the new certificate files
```bash
mkdir [jupyterhub-swarm dir]/secrets/attic
mv [jupyterhub-swarm dir]/secrets/jupyterhub.crt [jupyterhub-swarm dir]/secrets/attic/jupyterhub.crt.20170824
mv [jupyterhub-swarm dir]/secrets/jupyterhub.key [jupyterhub-swarm dir]/secrets/attic/jupyterhub.key.20170824
sudo cp /etc/letsencrypt/archive/jupyterhub.earthsystemdatalab.net/cert1.pem [jupyterhub-swarm dir]/secrets/jupyterhub.crt
sudo cp /etc/letsencrypt/archive/jupyterhub.earthsystemdatalab.net/privkey1.pem [jupyterhub-swarm dir]/secrets/jupyterhub.key
```
Note: make sure that the right certs are copied (eg. look at the date)

#### Build a new Jupyterhub image
```bash
docker rmi jupyterhub
docker build -f Dockerfile.jupyterhub -t jupyterhub .
```

#### Start Jupyterhub service
```bash
docker stack deploy --compose-file docker-compose.yml jupyterhub
```

## Check if the new certificate has been used by Jupyterhub
With Chrome: 
* go to the Jupyterhub URL
* Click `F12`
* Click `Security` tab and click `View Certificate`
* The new certificate should have an expiry date 3 months from the generation date

NOTE: sometimes the Jupyterhub session is cached and it still shows the old certificate. In this case, try `Ctrl`+`Shift`+`R` to force refresh the page. When that still does not work, try Incognito mode.