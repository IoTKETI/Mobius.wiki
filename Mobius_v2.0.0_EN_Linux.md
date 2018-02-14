# Installation Guide for Mobius_v2.0.0 with Linux (English)
# 1. Pre-requisites Installation (Linux)
## 1.1. MySQL Installation </br>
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

Updating the installation package list can be done by typing command bleow. </br>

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

## 1.2. MQTT Server Installation </br>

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



