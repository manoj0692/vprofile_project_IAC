# Vprofile - Multi-tier Java Web Application
Vprofile is a multi-tier web application stack written in Java, consisting of interconnected microservices that simulate real-world e-commerce infrastructure.
  
## 📋 Prerequisites
 Tool are Required to be installed on host machine:
- Vagrant (VM Automation tool)
- Bash Shell Script 
- Oracle Virtual Box (hypervisors) with different boxes
- IDE (Visual Studio Code)
- Git bash (CLI(Command line Interface) in Windows which let us use Unix/Linux like commands)
---
## Features

The provisioning part of Multivm Vagrant file performs the following tasks automatically:

- MySQL Setup (Database SVC)
- Memcache Application Setup (DB Caching SVC)
- RabbitMQ Application Setup(Broker/Queue SVC)
- Tomcat (Application Setup SVC)
- Nginx Application Setup(Web SVC)

## 🌐 Access the Websites
- **VprofileApplication:** Access through Web01  [http://192.168.56.11]
- **WorkFlow:**
The user request goes to the Nginx server web01 (used as a load balancer). It forwards the request to the Tomcat server where our application is hosted. after that itforwards that request to RabbitMQ(message broker) to Memcached for caching data. It is connected to the MySQL server where the user information is stored. If the same request comes next time it accesses the data cached in Memcached.
---
## 🛑 Stopping and Removing the VM
Stop the VM:
```bash
vagrant halt ##Poweroff all the vagrant
```
Destroy the VM:
```bash
vagrant destroy ##Remove all the VM
```

