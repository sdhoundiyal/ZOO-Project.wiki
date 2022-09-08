# **A guide for the code added during GSoC-22**

This repository consists of two branches:

## 1. The main branch

The main branch consists of all the code written during the summer. Much of it was written as learning exercises to familiarise myself with the Zoo-Project, docker, and QGIS python console.

## 2. The gsoc22 branch


The gsoc22 branch removes much of the redundant code and the aforementioned exercises (such as hello-world scripts). It reorganizes the files from the main branch into a more understandable structure. This page provides an overview of this structure and documentation on using this code.

It primarily consists of five parts:

1. Installing the ZOO-Project and QGIS

2. Exporting the tools in the QGIS processing toolbox and making them accessible through Python using the files created in the previous step.

3. Automating these steps through a bash script and creating a docker image for these steps.

4. Documentation of the three services created during this project.

5. Documentation of the services partially implemented during this GSoC as well as descriptions of additional services which maybe implemented in the future.

### **1. Installing the ZOO-Project and QGIS**

The Zoo-project can be setup by following these steps:

> 1.1. clone the Zoo-Project repository

`git clone https://github.com/ZOO-Project/ZOO-Project.git`

`cd ZOO-Project`

> 1.2. Inside the ZOO-Project directory, replace the contents of the docker-compose.yml with [this code](https://gist.github.com/aryanxk02/1368534336640d163e8ead241c31125e)

> 1.3. Now head to the docker directory and change the contents of the main.cfg file with the [this code](https://gist.github.com/aryanxk02/8290457778fdcd003210fd2273e97209)

>1.4. Build the docker image

`sudo docker compose`

>1.5 The instance of the ZOO-project can then be accessed at `localhost`

### **2. Exporting the tools in the QGIS processing toolbox and making them accessible through Python using the files created in the previous step.**

Accessing the QGIS processing toolbox requires that the paths for these tools be saved so they can be accessed without the QGIS GUI. This is achieved by running [this code]() in the QGIS python console

### **3. Automating these steps through a bash script and creating a docker image for these steps.**

### **4. Documentation of the three services created during this project.**

### **5. Documentation of the services partially implemented during this GSoC as well as descriptions of additional services which may be implemented in the future.**