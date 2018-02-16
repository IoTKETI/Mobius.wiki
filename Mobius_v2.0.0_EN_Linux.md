*Installation Guide for Mobius_v2.0.0 with Linux (English)*
# Pre-requisites Installation (Linux)
## MySQL Installation </br>
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36193022-80cc8666-11a7-11e8-9f84-df67a645b6b7.png"></br>

Mobius server platform stores the data uploaded from devices into MySQL database. MySQL is an open source RDBMS and the installation procedures are introduced as follows:

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36193173-2a19867e-11a8-11e8-9964-ae686be9e704.png"></br>

Different versions of MySQL are provided for downloading at below link: </br>

http://dev.mysql.com/downloads/mysql.</br>

MySQL 5.7 version can be installed with </br>

`sudo apt-get install mysql-server` </br>

command because Ubuntu version 16.04 or later is done without installing any additional package. Version 14.04 of Ubuntu requires that you download the deb file directly from the server and add it to the package installation list for MySQL 5.7 installation. The download will proceed through </br>

`wget http://dev.mysql.com/get/mysql-apt-config_0.6.0-1_all.deb`. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36193578-c1edb17c-11a9-11e8-9ea6-40538828e780.png"></br>

The downloaded deb file is installed by using "dpkg" command. For the next step, select MySQL Server (mysql-5.7) in the Select MySQL Version screen, then select Apply to proceed.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36193807-993dc4dc-11aa-11e8-83f2-2f225a81bde2.png"></br>

Updating the installation package list can be done by typing command below. </br>

`sudo apt-get update` </br>

And type </br> 

`sudo apt-get install mysql-server`. </br>

The root password will be displayed when you proceed the installation. This password is necessary for interworking with Mobius in the future, so you must remember to set the password.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194066-ac571324-11ab-11e8-9de1-3be1b799968d.png"></br>

You can check whether the version of MySQL installed is version 5.7 or not by using "mysql -version" command. </br>
  
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194317-80072b64-11ac-11e8-95dd-774473077022.png"></br>

MySQL will run automatically when the installation is complete. However, you can check the execution of MySQL by typing the command </br>

`sudo service mysql status`. </br>

By this, we have installed MySQL successfully and then we have to configure the MySQL in terms of creation of a database for Mobius. In *OCEAN alliance* website download page, the MySQL database file can be downloaded to use. How to download and import the file will be explained later. </br>

## MQTT Server Installation </br>

Mobius enables IoT devices to communicate with MQTT server through MQTT protocol. To use this function, an MQTT broker needs to be installed. We recommend using open source MQTT broker Mosquitto server. Note: MQTT protocol can optionally support, if users are not implement MQTT functionalities, “installation of MQTT server” step can be ignored. In addition, the installation process requires installing the version of MQTT supported by Linux.

<img width="300" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194720-3cb9f876-11ae-11e8-9964-682f212e63d8.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194722-3dea2a18-11ae-11e8-947c-1db6b42ca207.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194724-3f2b25ee-11ae-11e8-8587-736ac4b9e38a.png"></br>

Windows mosquitto can only be downloaded and installed from the homepage, but in Linux, mosquitto and mosquitto-clients must be installed separately. It is installed through the command </br>

`sudo apt-get install mosquitto` </br>

and </br>
 
`sudo apt-get install mosquitto-clients`. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194895-dad4d42c-11ae-11e8-9567-7ee164f53e42.png"></br>

Check the installed version of mosquito through the "mosquitto -v" command. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36194897-dc86cfc8-11ae-11e8-9e25-7ac45377511e.png"></br>

After installed Mosquitto broker, we can test whether the Mosquitto broker works properly or not as follows: </br>

Step -1: Subscription test </br>

Open the Terminal Command and input command as below </br>

`mosquitto_sub -h localhost -t /mytopic/1` </br>

Step -2: Notification test </br>

Open the Terminal Command and input command as below </br>

`mosquitto_pub -h localhost -t /mytopic/1 -m "Hello MQTT test"` </br>

## Node JS Installation </br>
Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. In contrast to multi-thread based servers, node.js operates on a single thread using non-blocking I/O calls and it allows to support tens of thousands of concurrent connections. With node.js, users don’t need to worry about the dead-locking of processes because almost no function in node.js directly performs I/O. So there is no locking problem at all and therefore, scalable systems can be reasonably developed through node.js. </br>

Node.js was originally written by developer Ryan Dahl in 2009 and distributed as an open source. Currently a diverse of modules developed from contributors are included such as covering file system I/O, networking, binary data (buffers), cryptography and data streams.  </br>

<img width="600" alt="2018-02-16 16:09" src="https://user-images.githubusercontent.com/29790334/36297008-bfd537b2-1333-11e8-8ece-2c17ced27540.png"></br>

It is possible to install v6.x version through command below </br>

`sudo apt-get install nodejs`, </br>
 
but we will install v8.x version here. Users of Ubuntu OS 16.04 version can proceed as shown in Figure 21. Since Ubuntu OS14.04 users cannot install Node.js v8.x directly from the package, the latest v8 LTS provided from the Node source homepage adds the apt repository through the command </br>

`curl –sL https://deb.nodesource.con/setup_8.x | sudo -E bash –`. </br>

<img width="600" alt="2018-02-16 16:09" src="https://user-images.githubusercontent.com/29790334/36297200-be4d2dcc-1334-11e8-9a99-e65c4749ac51.png"></br>

When the apt repository is complete, it is installed via the command. </br> 

`sudo apt-get install -y nodejs` </br>

<img width="600" alt="2018-02-16 16:09" src="https://user-images.githubusercontent.com/29790334/36297203-c0d5efde-1334-11e8-84c7-b800f71598d5.png"></br>

The last version of Node.js installed is checked thought the "node -v" command. </br>

# Mobius Installation

Mobius server platform is distributed with the source code package in OCEAN alliance website (http://www.iotocean.org) or the Mobius GitHub (https://github.com/IoTKETI/Mobius ). </br>

User can download the zipped package and configure the Mobius server in terms of communication port and CSE name etc. </br>

<img width="600" alt="2018-02-16 16:09" src="https://user-images.githubusercontent.com/29790334/36297839-35047e18-1338-11e8-9dc9-2422ba2d8712.png"></br>

After downloading, unzip the package and you will see the included folders and files as Figure. The roles of files are introduced in Table 1.</br>

<img width="600" alt="2018-02-16 16:09" src="https://user-images.githubusercontent.com/29790334/36297631-259aa67e-1337-11e8-975a-551c1eda1620.png"></br>

The unzipped node.js files can be directly executed without any additional compiling operation. But there are several node.js modules which are not yet installed. To install the required additional node.js modules, open a Linux terminal window and go to the directory where the unzipped package and run command as shown as Figure. </br>

`npm install` </br>

 
