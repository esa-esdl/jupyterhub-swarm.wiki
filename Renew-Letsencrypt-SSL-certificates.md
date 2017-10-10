## SSL certificate renewal and deployment

Make sure that certbot is installed in the machine. Follow [this instruction](archive/cablab.earthsystemdatacube.net) for the installation steps.

#### Stop running Jupyterhub service
```bash
docker stack rm jupyterhub
```

#### Renew certificate
```bash
sudo certbot renew
```
This will generate a new set of certificates in the letsencrypt folder (/etc/letsencrypt/archive/cablab.earthsystemdatacube.net)

#### Copy the new certificate files
```bash
mv [jupyterhub-swarm dir]/secrets/jupyterhub.crt [jupyterhub-swarm dir]/secrets/attic/jupyterhub.crt.20171010
mv [jupyterhub-swarm dir]/secrets/jupyterhub.key [jupyterhub-swarm dir]/secrets/attic/jupyterhub.key.20171010
sudo cp /etc/letsencrypt/archive/cablab.earthsystemdatacube.net/cert1.pem [jupyterhub-swarm dir]/secrets/jupyterhub.crt
sudo cp /etc/letsencrypt/archive/cablab.earthsystemdatacube.net/privkey1.pem [jupyterhub-swarm dir]/secrets/jupyterhub.key
```
Note: make sure that the right certs are copied (eg. look at the file date)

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