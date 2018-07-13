# Objective
The objective of this activity is to understand the capability of Jupyterhub platform that has been configured in Open Telekom Cloud (OTC) infrastructure as a dry-run of [ESA Summer School](http://eoscience4society.esa.int/EOSS18/index.php) early August in Frascati. 

# Participants
* Researchers at MPI BGC Jena
* Developers at BC

Expected total participants: 8

# Procedures
## Pre-requisites
* GitHub username (for authentication to the Jupyterhub)

## Steps
* Go to https://jupyterhub.earthsystemdatalab.net
  * If this is your first time logging in to the platform, you will be asked to enter your GitHub credentials
  * Otherwise, you will be redirected to the home page
* Upon successful login, you will be redirected to the main page of Jupyterlab, where you will see three directories (on the directory navigation panel on the left-hand side): **datacube**, **shared-nb**, and **workspace**. 
* On your workspace directory, you will see Notebook files named **ESDL Stress Test.ipynb** and **ESDL Stress Test with Zarr.ipynb**. 
* Open **ESDL Stress Test.ipynb** file. Run all the cells by clicking **Run > Run All Cells** at the top menu.
* Open **ESDL Stress Test with Zarr.ipynb** file. Run all the cells by clicking **Run > Run All Cells** at the top menu. 
* When all cells have been successfully processed, a json file shall be generated in the workspace directory, which contains some details on how fast each command was executed. These files would in the end be collected and analysed so that a real capability of this platform can be determined.
* It is estimated that **ESDL Stress Test.ipynb** Notebook should run around 550 seconds and **ESDL Stress Test with Zarr.ipynb** around 150 seconds. 
* You are free to do anything you want in this platform after executing those two notebooks. 
