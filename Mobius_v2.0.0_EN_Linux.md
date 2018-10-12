*Installation Guide for Mobius_v2.0.0 with Linux (English)*
# 1. Mobius
## 1.1. Introduction <br/>

Mobius platform is a oneM2M compliant IoT server platform designed to offer diverse IoT services and functionalities such as smart devices control and management, and user management etc. Users can experience the IoT services through user IoT applications. Figure 1 shows the architecture of Mobius platform structured with oneM2M entities and reference points through which any two entities can communicate with each other. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842646-af8bc380-ce09-11e8-97bc-705c65c43304.gif"></br>
Figure 1 oneM2M complied Mobius platform architecture
</div><br/><br/>

Mobius platform provides a series of REST APIs for protocol HTTP, MQTT, CoAP and WebSocket to connect IoT devices together and implements interaction between each other through Mobius as shown as Figure 2. APIs for creation and retrieval of oneM2M resources are also provided to simplify the procedures of data management. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842812-c2eb5e80-ce0a-11e8-8317-5c52e5f89173.gif"><br/>
Figure 2 Interconnection between Mobius and IoT devices
</div>


## 1.2. Mobius Platform <br/>
### 1.2.1. Introduction <br/>

Mobius is a middleware server platform that connects diverse IoT devices through physical communication media and creates virtual representations (oneM2M resources) for each IoT device to enable the interactions between each other as well as the communication between devices and IoT applications. In this way, Mobius provides an open environment and APIs for users to interconnect their own devices together and develop user-specific IoT services to build an IoT ecosystem. Figure 3 shows the components of Mobius platform i.e. IoT devices, Mobius server, and IoT applications. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843170-7739b480-ce0c-11e8-8bf8-b145c6ffef87.gif"><br/>
Figure 3 Mobius platform components
</div>
<br/>

The IoT server platform can be implemented using diverse programming languages and the Mobius server platform is developed using Node JS. In addition, Mobius server platform uses Node JS express modules which provides diverse modules for developers including HTTP, XML etc. instead of Node JS express framework.
The Mobius server platform is compliant to oneM2M standards and supports HTTP, CoAP, MQTT and WebSocket bindings specified in oneM2M standards. The Mobius server platform implements oneM2M Infrastructure Node Common Services Entity (IN-CSE) with structured resource architectures and provides IoT services through RESTful APIs. The Mobius server platform uses MySQL DBMS for resources storage. <br/>

### 1.2.2. Mobius Platform Functionalities <br/>

Mobius Platform works as the middle bridge to enable the communications and interactions between IoT devices and IoT applications as follows:<br/>
①	The Mobius server accepts the uploaded data from authenticated IoT devices and stores the data into the MySQL DB;
②	The authenticated IoT applications can retrieve the data stored in Mobius server using Mobius open APIs for monitoring purpose;
③	The authenticated IoT applications are able to control remotely IoT devices that have already registered with Mobius server by sending control commands included in <contentInstance> resource. The Mobius server then executes control commands to the target devices.
The call flows as shown as Figure 4 indicates the communications and interactions among devices, IoT applications and Mobius server.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843376-6a699080-ce0d-11e8-9d11-0becd38e9dd8.gif"></br>
Figure 4 Mobius interaction with IoT devices and applications
</div>
<br/>

### 1.2.3. Mobius Platform Components <br/>

Mobius server consists of HTTP, CoAP, MQTT, WebSocket server and MySQL DBMS while IoT applications implement HTTP, CoAP and/or MQTT clients in order to communicate with Mobius server.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843528-40649e00-ce0e-11e8-916a-f3c67819b51a.gif"><br/>
Figure 5 Mobius platform components
</div>

### 1.2.4. Mobius Platform S/W Architecture </br>

For protocol binding support, Mobius has MQTT broker, CoAP server, WebSocket server that is bound to HTTP server internally. For example, MQTT protocol binding is supported by implementing MQTT to HTTP proxy. CoAP and WebSocket are designed in the same way. Mainly it consists of requester and responder. The requester contains the DB access component. Every HTTP request is go through requester component, parser, actor and then create SQL query to data access (e.g. retrieval, discovery) with DB connector. When it gets access result, the responder creates the response in XML, JSON or CBOR serialization. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843567-7dc92b80-ce0e-11e8-8d03-c6181e9e422c.gif"></br>
Figure 6 Mobius platform S/W architecture
</div>

### 1.2.5. Mobius Platform S/W Architecture </br>
The figure below shows the Mobius Node JS source directory. For the detailed functions and roles for each Node JS file, please refer to the Table 1.
<br/>

<div align="center">
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843744-27102180-ce0f-11e8-8712-b5d1f7346566.GIF"><br/>

Figure 7 Mobius Node JS source code directory
</div>
<br/>

<div align="center">
Table 1 Function Reference Table for Node JS Files
</div>

|  <center>**Source File**</center> |  <center>**Role and Function**</center> |
|:--------|:--------|
|**mobius.js** | This file initiates Mobius server and helps loading main Node JS files. It also contains configuration parameters for Mobius server such as defaultbodytype indicating the serialization, usecsetype indicating CSE type (either IN-CSE, MN-CSE or ASN-CSE), usecsebase indicating CSEBase name, usecseid indicating CSEID, usedbhost indicating the host address, and usedbpass indicating the password for MySQL etc. Users can modify those configuration parameters. |
|**app.js** | This file acts as role of flow router and it is the main code running Mobius server. <br/> ①	It handles initial processing of received packets. <br/> ②	It initiates HTTP server with ‘listening’ mode to wait for HTTP requests target to the Mobius HTTP server. </br> ③	It handles the parsing of URL of packets and evaluate the correctness of the request body resulted of parsing. It then sends the request to resource.js to continue the processing if the request is valid one, otherwise throws exceptions. </br> This file also implements the server clustering algorithms to improve the performance of HTTP server.|
|**mobius/resource.js** | It is core file to process the CREATE, RETRIEVE, UPDATE, DELETE, NOTIFY and DISCOVERY operations for oneM2M resource primitives. This file undertakes the processing of parsed request URI and request body received from app.js according to the corresponding operation. It converts the data into a format to process the data and connect to mysql database. The mysql database is initialized and handled by db_action.js and sql_action.js module. |
|**mobius/responder.js** |It is responsible for handling the response process. It receives processing results from app.js and resource.js modules and generates responses from the processing results following the format requested by originator either XML or JSON serialization. |
|**mobius/db_action.js** | This file contains parameters used to connect and access to the database and parameters for returning response results from the database. |
|**mobius/sql_action.js** | This file contains functions to receive data and parameters required for a series of database operations and functions to call db_action.js module to return data from database. |
|**mobius/sgn.js** | This module file is responsible for checking the existence of <subscription> child resource under the requested target resource. If it exists, the module checks the event type and retrieves the field value of attribute notificationUril. Then it generates and sends a notification message to the address indicated by field value of attribute notificationUril.  |
|**mobius/security.js** | This file contains functions to check the access privileges of originators for a requested resource when the resource applies with <accessControlPolicy> resource. The originator ID is abstracted from request header field of X-M2M-Origin. The process checks the access right of current originator ID to a target resource and responds with ACESS_DENIED error when the originator ID has no privileges to access to the resource. |
|**mobius/fopt.js** | This file contains function to handle operations target to <fanOutPoint> virtual resource of a <group> resource. It transmits operation request to all group members contained in <group> resource and aggregates responses from all group members into an aggregated response. |
|**mobius/ts_agent.js** | This file contains functions to manage <timeSeriesInstance> resource. It monitors the missing data in the <timeSeriesInstance> resource and then stores the missing data. |
|**pxymqtt.js** | This file contains functions implementing mqtt proxying function to handle mqtt protocol messages with http protocol module as following procedures: ①	It creates a oneM2M mqtt topic with configuration information of Mobius server and then subscribe to the topic to receive mqtt requests targeted to this topic later; ②	 Whenever receiving mqtt protocol messages, it generates and sends a http request wrapping mqtt request message to Mobius server and waits for http response from Mobius server. It then abstracts http response and generates a mqtt response message correspondingly. ③	It responds with mqtt protocol message. |
|**pxy_coap.js** | This file contains functions implementing coap proxying function to handle coap protocol messages with http protocol module. |
|**pxy_ws.js** | This file contains functions implementing websocket proxying function to handle websocket protocol messages with http protocol module. |
|**mobius/acp.js** | It contains functions to parse accessControlPolicy request. The accessControlPolicy resource is used to manage the access control privileges to resources that apply with access control policy |
|**mobius/ae.js** | It contains functions to parse AE request |
|**mobius/cb.js** | It contains functions to parse CSEBase request. The CSEBase resource contains configuration information of Mobius server |
|**mobius/cin.js** | It contains functions to parse contentInstance request  |
|**mobius/cnt.js** | It contains functions to parse container request |
|**mobius/csr.js** | It contains functions to parse remoteCSE request |
|**mobius/grp.js** | It contains functions to parse group request |
|**mobius/lcp.js** | It contains functions to parse locationPolicy request |
|**mobius/mms.js** | It contains functions to parse multimediaSession request |
|**mobius/mn.js** | It contains functions to register this CSE to the other CSE. |
|**mobius/sd.js** | It contains functions to parse semanticDescriptor request |
|**mobius/sub.js** | It contains functions to parse subscription request. |
|**mobius/ts.js** | It contains functions to parse timeSeries request. |
|**mobius/tsi.js** | It contains functions to parse timeSeriesInstance request. |


# 2. Mobius Server Platform Installation
## 2.1.	Introduction </br>

Mobius Yellow Turtle server platform deploys MySQL DBMS as a database so MySQL is required to be installed as a basic and then MQTT server and Mobius server have to install one by one. Note that it is unnecessary to install MQTT server if MQTT protocol and MQTT related functions are not supported.
</br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845067-c08e0200-ce14-11e8-8789-f1b9c4a6e63c.jpg"></br>
Figure 8 Mobius server installation procedures
</div><br/>

## 2.2.	Pre-requisites Installation (Linux) <br/>
### 2.2.1. MySQL Installation <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845398-4fe7e500-ce16-11e8-980a-4cb07eb20e07.jpg"><br/>
Figure 9 MySQL Introduction
</div><br/><br/>

Mobius server platform stores the data uploaded from devices into MySQL database. MySQL is an open source RDBMS and the installation procedures are introduced as follows:
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845450-83c30a80-ce16-11e8-966d-0d37a741f219.jpg"></br>
Figure 10 Download MySQL deb File
</div><br/><br/>


Different versions of MySQL are provided for downloading at below link: 
http://dev.mysql.com/downloads/mysql.

MySQL 5.7 version can be installed with *"sudo apt-get install mysql-server"* command because Ubuntu version 16.04 or later is done without installing any additional package. Version 14.04 of Ubuntu requires that you download the deb file directly from the server and add it to the package installation list for MySQL 5.7 installation. The download will proceed through *"wget http://dev.mysql.com/get/mysql-apt-config_0.6.0-1_all.deb"*.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845608-18c60380-ce17-11e8-8124-ec7ca677a21d.jpg"></br>
Figure 11 Downloaded MySQL deb file Installation
</div><br/><br/>


The downloaded deb file is installed by using "dpkg" command. For the next step, select MySQL Server (mysql-5.7) in the Select MySQL Version screen, then select Apply to proceed.<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845824-1617de00-ce18-11e8-8de6-86c098700314.jpg"></br>
Figure 12 MySQL installation procedures
</div><br/><br/>

Updating the installation package list can be done by typing "sudo apt-get update" command. And type "sudo apt-get install mysql-server". The root password will be displayed when you proceed the installation. This password is necessary for interworking with Mobius in the future, so you must remember to set the password.<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845853-36479d00-ce18-11e8-9ba7-18fe260fcb5d.jpg"></br>
Figure 13 Check MySQL version
</div><br/><br/>

You can check whether the version of MySQL installed is version 5.7 or not by using *"mysql -version"* command.<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845929-7d359280-ce18-11e8-8f37-db49da2b79ff.jpg"></br>
Figure 14 Check the execution MySQL</div><br/><br/>

MySQL will run automatically when the installation is complete. However, you can check the execution of MySQL by typing the command *"sudo service mysql status"*.
<br/>

By this, we have installed MySQL successfully and then we have to configure the MySQL in terms of creation of a database for Mobius. In [OCEAN alliance](http://developers.iotocean.org/) website download page, the MySQL database file can be downloaded to use. How to download and import the file will be explained later.
</br>


### 2.2.2. MQTT Server Installation </br>
Mobius enables IoT devices to communicate with MQTT server through MQTT protocol. To use this function, an MQTT broker needs to be installed. We recommend using open source MQTT broker Mosquitto server. Note: MQTT protocol can optionally support, if users are not implement MQTT functionalities, “installation of MQTT server” step can be ignored. In addition, the installation process requires installing the version of MQTT supported by Linux.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846070-22e90180-ce19-11e8-90a5-e53b3032dee1.jpg"></br>
Figure 15 Mosquitto Introduction
</div>
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846102-46ac4780-ce19-11e8-9bb3-0efe94d01d80.jpg"></br>
Figure 16 Mosquitto installation
</div>
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846131-67749d00-ce19-11e8-8a99-09e006eefd98.jpg"></br>
Figure 17 Mosquitto-clients installation
</div>
<br/><br/>

Windows mosquitto can only be downloaded and installed from the homepage, but in Linux, mosquitto and mosquitto-clients must be installed separately.
It is installed through the command *"sudo apt-get install mosquitto"* and *"sudo apt-get install mosquitto-clients"*.
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846177-9ee34980-ce19-11e8-9602-358f29e899ae.jpg"></br>
Figure 18 Check Mosquitto version
</div>
<br/><br/>

Check the installed version of mosquito through the "mosquitto -v" command.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846214-c20df900-ce19-11e8-8e8d-e109476d283c.jpg"></br>
Figure 19 Mosquitto broker test
</div><br/><br/>

After installed Mosquitto broker, we can test whether the Mosquitto broker works properly or not as follows: <br/>
<br/>
Step -1: Subscription test <br/>
①	Open the Terminal Command and input command as below <br/>
*mosquitto_sub -h localhost -t /mytopic/1* <br/>
<br/>
Step -2: Notification test <br/>
②	Open the Terminal Command and input command as below <br/>
*mosquitto_pub -h localhost -t /mytopic/1 -m "Hello MQTT test"*<br/>
<br/>

### 2.2.3. Node JS Installation <br/>

Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. In contrast to multi-thread based servers, node.js operates on a single thread using non-blocking I/O calls and it allows to support tens of thousands of concurrent connections. With node.js, users don’t need to worry about the dead-locking of processes because almost no function in node.js directly performs I/O. So there is no locking problem at all and therefore, scalable systems can be reasonably developed through node.js. 
<br/><br/>
Node.js was originally written by developer Ryan Dahl in 2009 and distributed as an open source. Currently a diverse of modules developed from contributors are included such as covering file system I/O, networking, binary data (buffers), cryptography and data streams. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846627-5cbb0780-ce1b-11e8-907e-e1a9a7595afe.jpg"></br>
Figure 20 Node source homepage adds the apt repository
</div>
<br/>

It is possible to install v6.x version through *"sudo apt-get install nodejs"* command, but we will install v8.x version here. Users of Ubuntu OS 16.04 version can proceed as shown in Figure 21. Since Ubuntu OS14.04 users cannot install Node.js v8.x directly from the package, the latest v8 LTS provided from the Node source homepage adds the apt repository through the *"curl –sL https://deb.nodesource.con/setup_8.x | sudo -E bash –"* command.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848167-56308e00-ce23-11e8-9ef1-063bff4ebe39.jpg"></br>
Figure 21 Node js installation
</div>
<br/>

When the apt repository is complete, it is installed via the "sudo apt-get install -y nodejs" command.<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848195-80824b80-ce23-11e8-9958-0173c0bc1cab.jpg"></br>
Figure 22 Check Node js version
</div>
<br/>
The last version of Node.js installed is checked thought the "node -v" command.<br/>

## 2.3. Mobius Installation <br/>

Mobius server platform is distributed with the source code package in OCEAN alliance website (http://www.iotocean.org) or the Mobius GitHub (https://github.com/IoTKETI/Mobius ).
User can download the zipped package and configure the Mobius server in terms of communication port and CSE name etc.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848321-1918cb80-ce24-11e8-8cb8-c1132a1760c4.jpg"></br>
Figure 23 Download Mobius from GitHub
</div>
<br/>

After downloading, unzip the package and you will see the included folders and files as Figure 24. The roles of files are introduced in Table 1.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848358-46657980-ce24-11e8-9eb0-8b792b013aaf.jpg"></br>
Figure 24 Unzipped Mobius server package files
</div>
<br/>

The unzipped node.js files can be directly executed without any additional compiling operation. But there are several node.js modules which are not yet installed. To install the required additional node.js modules, open a Linux terminal window and go to the directory where the unzipped package and run *npm install* command as shown as Figure 25.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848376-6c8b1980-ce24-11e8-9d76-2d701a4cde0c.jpg"></br>
Figure 25 Run *npm install* command to install additional node.js modules
</div>
<br/>

After running the *npm install* command, all additional required node.js modules will be generated and stored in node_modules folder. You can see there is a node_modules folder in the unzipped Mobius source folder as shown as Figure 26. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848401-92182300-ce24-11e8-9072-a00c4d282735.jpg"></br>
Figure 26 A node_modules folder created in unzipped source folder
</div>
<br/>

By this, we have installed all required software and modules to run Mobius server. Users can run node mobius.js on the command line to activate the Mobius server. The installation of Mobius server is almost done and only a few configurations are left.
<br/>

# 3.	Running Mobius Server
## 3.1.	Runtime Environment Configuration </br>

A configuration file *conf.json* is included in the unzipped folder of Mobius package. User can customize the communication port *csebaseport* for CSEBase which is the root of all resources to be created in the hierarchical structure in Mobius server, and the MySQL database connection password *dbpass* as shown in Figure 27. These configurations are required to guarantee that the Mobius server is accessible from the CSEBase port and MySQL database with the configured password. In addition, there are configuration data included in *mobius.js* module file as shown in Figure 28. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848502-30a48400-ce25-11e8-9476-54a68caa2505.jpg"></br>
Figure 27 Mobius-YT server configuration file
</div>
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848538-69dcf400-ce25-11e8-9606-16c0eb255e64.jpg"></br>
Figure 28 Other configuration data in main code file
</div>
<br/>

By this, we have done all installation and configurations for the Mobius server platform. 
<br/>

## 3.2.	Running Mobius Server <br/>
Now users can run node *mobius.js* command to run Mobius server and it runs as shown in Figure 29. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848571-a1e43700-ce25-11e8-8ebc-d72b5d4c8db3.jpg"></br>
Figure 29 Running Mobius server platform
</div>
<br/>

## 3.3.	Test <br/>
### 3.3.1. oneM2MBrowser <br/>
Refer to the oneM2MBrowser manual from OCEAN webpage. 
<br/>
http://iotocean.org/archives/module/onem2mbrower
<br/>

### 3.3.2. Postman <br/>
The Mobius server accepts valid HTTP request in terms of POST, GET, PUT and DELETE request following oneM2M service primitives. In this session, we provide several examples to test against the installed Mobius server platform using Postman Rest Client (hereafter short for Postman). Postman is a Google Chrome extension which you can use to easily test Web API methods. It can also be used against 3rd party APIs. We use Postman to test Mobius APIs.
<br/>
Users can install Postman through Google Chrome web browser. Go to the Chrome Settings option and it brings you to the Chrome Extension (plugins) page where there is a ‘Get more extensions’ option through which more extensions can be downloaded as shown as Figure 30.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848646-043d3780-ce26-11e8-962c-182a1f85645f.JPG"></br>
Figure 30 Download Postman REST Client
</div>
<br/>

Postman provides an user interface to specify request headers and request body (if any). To simplify the test of Mobius API, we provide a collection of Postman script written for testing Mobius API. The Postman script is represented as a json file can be downloaded from OCEAN or GitHub. After download the Postman script, open the Postman and import the script as shown as Figure 31. 
<br/>

①	In ‘Collections’ view, a group of Postman scripts are listed<br/>
②	Click ‘Import’ button and <br/>
③	browse the downloaded script from the saved directory then the Postman script can be automatically added into the collections list.<br/>
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848696-45cde280-ce26-11e8-916c-3ce6c32608da.jpg"></br>
Figure 31 Import Postman Script
</div>
<br/>

If the Postman script is imported successfully, a new collection will be displayed at the top of collections list shown as Figure 32. The script is designed to test Mobius-YT API in terms of oneM2M CREATE, RETRIEVE, UPDATE, and DELETE operations for oneM2M primitives represented in XML and JSON serializations.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848715-672ece80-ce26-11e8-84a3-2043571d9b6b.jpg"></br>
Figure 32 A list of imported Postman Scripts
</div>
<br/>

To access to the Mobius-YT server, the access configurations in terms of host and port, as well as the CSEBase name for the Mobius server, need to be configured in Postman environment. To this end, go to the setting and select the ‘Manage Environments’ option in the options list then it pops a window where lists all existing configured environments as shown as Figure 33. A user can edit existing or add a new environment by clicking ‘Add’ at the right bottom and in the popped window input Mobius server access configurations in terms of host and CSEBase name as shown as Figure 35.
<br/>

①	Name the new environment, e.g. Mobius_config<br/>
②	{{mp_url}}: specify the host and port number of Mobius server<br/>
③	{{cb}}: specify CSEBase name of Mobius server<br/>
④	Apply the changes<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848778-bbd24980-ce26-11e8-9ac5-0303a62d8523.JPG"></br>
Figure 33 Manage Postman Environment
</div>
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848874-47e47100-ce27-11e8-9846-eb2cb6b3a809.JPG"></br>
Figure 34 Add a new Environment with host and CSEBase information
</div>
<br/>

Besides, there is another way to get the Postman environment, i.e. import directly an environment (POSTMAN Environment Script) that can be downloaded from OCEAN or GitHub.<br/>
After downloading the Postman environment script, import into Postman following steps as shown as Figure 35.<br/>
①	Click ‘Import’ and then pops up a window to choose files<br/>
②	Browse the downloaded Postman environment script from the saved directory<br/>
③	After imported successfully, you can see a new environment is added in the Manage Environments list<br/>

<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848912-8417d180-ce27-11e8-8d91-b5c7613ddaa9.jpg"></br>
Figure 35 Import Postman Environment Script
</div>
<br/>

To demonstrate how to use Postman to test Mobius API in case users don’t know how to use Postman. If you are familiar with Postman, just skip this.<br/><br/>

Here we demonstrate CSEBase RETRIEVE request which try to retrieve the CSEBase information from Mobius server. Mapping to REST request, <br/>
①	To use HTTP GET method<br/>
②	Specify the Mobius server access URL <br/>
③	Specify HTTP Headers (at least mandatory headers)<br/>
④	Send request to Mobius server<br/>
⑤	Check the response status code: 200 OK indicates request was accepted and response is returned successfully<br/>
⑥	Check the returned CSEBase information<br/>


<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848950-b3c6d980-ce27-11e8-8313-be6ea055a39f.jpg"></br>
Figure 36 Demo capture of CSEBase RETRIEVE Test
</div>
<br/>

Users can test other scripts to deep understand the Mobius server API and we recommend to refer to Mobius REST Reference API User Guide to use and extend Mobius to apply with user-customized services.<br/>











