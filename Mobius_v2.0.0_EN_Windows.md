*Installation Guide for Mobius_v2.0.0 with Windows (English)*
# Mobius Server Platform Installation </br>

## Introduction </br>

Mobius Yellow Turtle server platform deploys MySQL DBMS as a database so MySQL is required to be installed as a basic and then MQTT server and Mobius server have to install one by one. Note that it is unnecessary to install MQTT server if MQTT protocol and MQTT related functions are not supported. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36298285-b8b19712-133a-11e8-9b10-c153cdd61cc8.png"></br>
</div>

## Pre-requisites Installation (Windows) </br>

### MySQL Installation </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36193022-80cc8666-11a7-11e8-9f84-df67a645b6b7.png"></br>

Mobius server platform stores the data uploaded from devices into MySQL database. MySQL is an open source RDBMS and the installation procedures are introduced as follows:

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351177-4b73b38c-14e9-11e8-9db4-c0c774e7c823.png"></br>

Different versions of MySQL are provided for downloading at below link: </br>

http://dev.mysql.com/downloads/mysql.</br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351188-87758fe0-14e9-11e8-9584-32c19c02bbbb.png"></br>

There is a MySQL community server version for free downloading. Users could also select to download MySQL Enterprise Edition or MySQL Cluster CGE version which need to buy licenses before starting use. User can choose to install a light MSI installer which installs all required MySQL packages online or a standalone version that contains all required packages. If users prefer to install using zip archive, you can download and install as shown as Figure. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351315-2e77e422-14eb-11e8-80fd-8dbe6cdc7a41.png"></br>

Here we demonstrate downloading the free version MySQL community server and you can find it from the top ‘Downloads’ menu tab and we select to install a Windows 64bit version MySQL through MySQL installer as shown as Figure. </br>

The MySQL can be easily installed following the procedures as depicted as Figure. </br>

**① Read and accept the license agreement, then**</br>

**② Choose a Setup type: A list of setup types “Developer Default, Server only, Client only, Full or Custom” are available to install. Here we recommend to select “Custom” and then select only two packages “MySQL Server” and “MySQL Workbench” to install.** </br>
 
**③Install automatically the selected packages and after successful installation, then** </br>

**④Configure the MySQL runtime environment shown as Figure.** </br>

**i. Configure the machine type to either ‘Development Machine’, ‘Server Machine’, or ‘Dedicated Machine’. Here we select option ‘Development Machine’ to configure.** </br>

**ii. Set ‘root’ account passwords and optionally create users with different privileges to access to the MySQL.** </br>

**iii. Configure MySQL server as a Window Service and finally apply the user configurations to MySQL server.**</br>

**iv. Input the root password and check the connection status to the configured MySQL as shown as Figure.**</br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351345-bb409d9a-14eb-11e8-9e25-f10587281304.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351347-c3e32a44-14eb-11e8-8e22-d1a747fa59d1.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351351-dd2a73e0-14eb-11e8-9136-1188392b2594.png"></br>

Run MySQL workbench and create a MySQL connection and then connect to MySQL server with root password as shown as Figure. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351352-ea24bad8-14eb-11e8-8151-95443bff0893.png"></br>

MySQL workbench provides both a graphical user interface (GUI) and command line to manage the database, data tables, import and output existing database as well as execution of queries. If users are familiar with MySQL commands, you can choose command line to input commands to control MySQL database. Here we demonstrate how to configure MySQL database through workbench GUI. </br>

Until this step, we have installed MySQL successfully and then we have to configure the MySQL in terms of creation of a database for Mobius. In **OCEAN alliance** website download page, a MySQL database file can be downloaded to use. How to download and import that file will be explained later. </br>
 
**Step 1: Create a Mobiusdb Schema** </br>
 
After the MySQL is connected properly, right click the mouse at the workbench GUI as depicted as Figure and create a schema using popped tab. Name the new schema as **mobiusdb** and apply the schema creation. Then you can see the new created **mobiusdb** schema at the SCHEMA column at the left down side of GUI, select the **mobiusdb** schema and right click to select **Set as Default Schema** to set the current schema as default. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351547-200688fe-14ef-11e8-9024-9566905bd5a3.png"></br>

**Step 2: Import Mobiusdb database** </br>

All we need regarding for configuring Mobius database are bundled into a sql script file (**mobiusdb.sql**). Users can download freely the .sql scipt file from OCEAN alliance website Mobius page. 
As depicted as Figure, import the downloaded .sql script file through **Data Import** popped window. In **Import from Disk tab**, select option **Import from Self-Contained File** and browse to the downloaded .sql script and select **the default schema to be imported** to as created **mobiusdb** schema. Finally click the **Start Import** to apply the change.
After the .sql file is imported, refresh the mobiusdb schema and you can see the mobiusdb schema is updated with empty tables are updated.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351573-7d0b0192-14ef-11e8-99f6-ead66e92bb36.png"></br>

### MQTT Server Installation </br>

Mobius enables IoT devices to communicate with MQTT server through MQTT protocol. To this end, a MQTT broker needs to be installed. We prefer to use open source MQTT broker Mosquitto server. Note: MQTT protocol can optionally be supported, if users will not implement MQTT functionalities, step “installation of MQTT server” can be ignored.
The Mosquitto server can be freely downloaded from **Mosquitto Downloads** page as shown as Figure. You can see the source and binary versions of Mosquitto with latest and older versions in the download page. Here we prefer to download an older version as highlighted in Figure. If users prefer to use latest functionalities of Mosquitto broker, latest version is recommended.</br>

We download a Mosquitto from http://mosquitto.org/files/ as shown as Figure 21 and install it just following set up wizard as shown as Figure.

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351616-2a68b294-14f0-11e8-87ed-9f661b515dad.png"></br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351626-595fef9a-14f0-11e8-996d-c65670016be3.png"></br>

After installed Mosquitto broker, we can test whether the Mosquitto broker works properly or not as following: </br>

**Step -1: Subscription test** </br>

**⑤ Open a Windows Command Prompt (window-A), go to Mosquitto installation directory (default installation directory is C:\Program Files (x86)\mosquitto) and input command as below** </br>

`mosquitto_sub.exe -h localhost -t /mytopic/1`</br>

**Step -2: Notification test**</br>

**⑥Open a new Windows Command Prompt (window-B), go to Mosquitto installation directory (default installation directory is C:\Program Files (x86)\mosquitto) and input command as below** </br>

`mosquitto_pub.exe -h localhost -t /mytopic/1 -m "Hello MQTT test"`</br>

**Step -3: Check whether there is ‘Hello MQTT test’ received in window-B as shown as Figure.**</br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351683-f0535b94-14f0-11e8-8bb7-ea8b1a857f02.PNG"></br>

### Node JS Installation </br>

Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. In contrast to multi-thread based servers, node.js operating on a single thread using non-blocking I/O calls allows it to support tens of thousands of concurrent connections. With node.js, users don’t need worry about the dead-locking of processes because almost no function in node.js directly performs I/O so there is no locks problem at all and therefore, scalable systems can be reasonably developed through node.js. </br>

Node.js was originally written by developer Ryan Dahl in 2009 and distributed as an open source and currently a diverse of modules developed from contributors are included covering file system I/O, networking, binary data (buffers), cryptography and data streams etc. </br>

For more details about Node.js, please visit Node.js homepage as show as Figure. </br>

<img width="400" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351700-27c7715a-14f1-11e8-9cf9-5edf646e1fbb.png"></br> 

A number of versions (binary/source) support for different platforms are provided in NodeJs Downloads page as shown as Figure. Users can download a preferred version from here and install it following set up wizard. </br>

<img width="400" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351708-435c5840-14f1-11e8-8f1e-4621472e1627.png"></br> 

After installation of Node.js, check the system environment variables table (here taking Windows system as an example) to ensure that the installation path of node.js (default is C:\Program File\nodejs) is already added automatically in PATH environment variable and if there is no node.js path, update the PATH with node.js path as shown as Figure. </br>

To test whether Node.js is installed properly, open a Windows Command Prompt window and under the user directory, run node command to enable node.js mode. In the node.js mode, input **console.log("hello node.js");** if receives response **hello node.js** then it indicates the Node.JS are installed and works properly.</br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351780-1a7a35fe-14f2-11e8-875a-fe6253c80c37.png"></br> 

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351782-1cb43720-14f2-11e8-9193-a21ff88efc22.png"></br> 

## Mobius Installation </br>

Mobius server platform is distributed with the source code package in OCEAN alliance website (http://www.iotocean.org) or the Mobius GitHub (https://github.com/IoTKETI/Mobius ). </br>

User can download the zipped package and configure the Mobius server in terms of communication port and CSE name etc. following this Mobius user guide. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351831-81462a36-14f2-11e8-9155-e7147e618bc0.png"></br> 

After downloading, unzip the package and you will see the included folders and files as Figure 30. The roles of files are introduced in Table. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351832-841cc9ae-14f2-11e8-8e06-c6edf10f3687.png"></br> 

The unzipped node.js files can be directly executed without any additional compiling operation. But there are several node.js modules are not yet installed. To installed the required additional node.js modules, open a Windows command prompt window and go to the directory where the unzipped package and run **npm install** command as shown as Figure Run **npm install** command to install additional node.js modules. <.br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351834-87764fbc-14f2-11e8-857b-08389b38f305.png"></br> 

After running the **npm install** command, all additional required node.js modules will be generated and stores in node_modules folder as shown as Figure 32 Installation of additional node.js modules You can see there is a node_modules folder in the unzipped mobius source folder as shown as Figure. </br>

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351835-89a82ed6-14f2-11e8-835f-c9d20fddec69.png"></br> 

<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/36351836-8ee9358e-14f2-11e8-8ead-365214e2a200.png"></br> 

Until this step, we have installed all required software and modules to run Mobius server. Users can run node mobius.js in the command line to activate the Mobius server. The installation of Mobius server is almost done and only a few configurations are left. </br>

