*Installation Guide for Mobius_v2.0.0 with Linux (English)*
# 1. Mobius
## 1.1. Introduction </br>

Mobius platform is a oneM2M compliant IoT server platform designed to offer diverse IoT services and functionalities such as smart devices control and management, and user management etc. Users can experience the IoT services through user IoT applications. Figure 1 shows the architecture of Mobius platform structured with oneM2M entities and reference points through which any two entities can communicate with each other. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842646-af8bc380-ce09-11e8-97bc-705c65c43304.gif"></br>
Figure 1 oneM2M complied Mobius platform architecture
</div>

</br>
Mobius platform provides a series of REST APIs for protocol HTTP, MQTT, CoAP and WebSocket to connect IoT devices together and implements interaction between each other through Mobius as shown as Figure 2. APIs for creation and retrieval of oneM2M resources are also provided to simplify the procedures of data management. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842812-c2eb5e80-ce0a-11e8-8317-5c52e5f89173.gif"></br>
Figure 2 Interconnection between Mobius and IoT devices
</div>


## 1.2. Mobius Platform </br>
### 1.2.1. Introduction </br>

Mobius is a middleware server platform that connects diverse IoT devices through physical communication media and creates virtual representations (oneM2M resources) for each IoT device to enable the interactions between each other as well as the communication between devices and IoT applications. In this way, Mobius provides an open environment and APIs for users to interconnect their own devices together and develop user-specific IoT services to build an IoT ecosystem. Figure 3 shows the components of Mobius platform i.e. IoT devices, Mobius server, and IoT applications. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843170-7739b480-ce0c-11e8-8bf8-b145c6ffef87.gif"></br>
Figure 3 Mobius platform components
</div>
<br/>

The IoT server platform can be implemented using diverse programming languages and the Mobius server platform is developed using Node JS. In addition, Mobius server platform uses Node JS express modules which provides diverse modules for developers including HTTP, XML etc. instead of Node JS express framework.
The Mobius server platform is compliant to oneM2M standards and supports HTTP, CoAP, MQTT and WebSocket bindings specified in oneM2M standards. The Mobius server platform implements oneM2M Infrastructure Node Common Services Entity (IN-CSE) with structured resource architectures and provides IoT services through RESTful APIs. The Mobius server platform uses MySQL DBMS for resources storage. </br>

### 1.2.2. Mobius Platform Functionalities </br>

Mobius Platform works as the middle bridge to enable the communications and interactions between IoT devices and IoT applications as follows:
①	The Mobius server accepts the uploaded data from authenticated IoT devices and stores the data into the MySQL DB;
②	The authenticated IoT applications can retrieve the data stored in Mobius server using Mobius open APIs for monitoring purpose;
③	The authenticated IoT applications are able to control remotely IoT devices that have already registered with Mobius server by sending control commands included in <contentInstance> resource. The Mobius server then executes control commands to the target devices.
The call flows as shown as Figure 4 indicates the communications and interactions among devices, IoT applications and Mobius server.
</br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843376-6a699080-ce0d-11e8-9d11-0becd38e9dd8.gif"></br>
Figure 4 Mobius interaction with IoT devices and applications
</div>
</br>

### 1.2.3. Mobius Platform Components </br>

Mobius server consists of HTTP, CoAP, MQTT, WebSocket server and MySQL DBMS while IoT applications implement HTTP, CoAP and/or MQTT clients in order to communicate with Mobius server.
</br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843528-40649e00-ce0e-11e8-916a-f3c67819b51a.gif"></br>
Figure 5 Mobius platform components
</div>

### 1.2.4. Mobius Platform S/W Architecture </br>

For protocol binding support, Mobius has MQTT broker, CoAP server, WebSocket server that is bound to HTTP server internally. For example, MQTT protocol binding is supported by implementing MQTT to HTTP proxy. CoAP and WebSocket are designed in the same way. Mainly it consists of requester and responder. The requester contains the DB access component. Every HTTP request is go through requester component, parser, actor and then create SQL query to data access (e.g. retrieval, discovery) with DB connector. When it gets access result, the responder creates the response in XML, JSON or CBOR serialization. 
</br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843567-7dc92b80-ce0e-11e8-8d03-c6181e9e422c.gif"></br>
Figure 6 Mobius platform S/W architecture
</div>

### 1.2.5. Mobius Platform S/W Architecture </br>
The figure below shows the Mobius Node JS source directory. For the detailed functions and roles for each Node JS file, please refer to the Table 1.
</br>

<div align="center">
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843744-27102180-ce0f-11e8-8712-b5d1f7346566.GIF"></br>

Figure 7 Mobius Node JS source code directory
</div>
</br>

<div align="center">
Table 1 Function Reference Table for Node JS Files
</div>

|  <center>**Source File**</center> |  <center>**Role and Function**</center> |
|:--------|:--------|
|**mobius.js** | This file initiates Mobius server and helps loading main Node JS files. It also contains configuration parameters for Mobius server such as defaultbodytype indicating the serialization, usecsetype indicating CSE type (either IN-CSE, MN-CSE or ASN-CSE), usecsebase indicating CSEBase name, usecseid indicating CSEID, usedbhost indicating the host address, and usedbpass indicating the password for MySQL etc. Users can modify those configuration parameters. |
|**app.js** | This file acts as role of flow router and it is the main code running Mobius server. <br/> ①	It handles initial processing of received packets. </br> ②	It initiates HTTP server with ‘listening’ mode to wait for HTTP requests target to the Mobius HTTP server. </br> ③	It handles the parsing of URL of packets and evaluate the correctness of the request body resulted of parsing. It then sends the request to resource.js to continue the processing if the request is valid one, otherwise throws exceptions. </br> This file also implements the server clustering algorithms to improve the performance of HTTP server.|
|**mobius/resource.js** | It is core file to process the CREATE, RETRIEVE, UPDATE, DELETE, NOTIFY and DISCOVERY operations for oneM2M resource primitives. This file undertakes the processing of parsed request URI and request body received from app.js according to the corresponding operation. It converts the data into a format to process the data and connect to mysql database. The mysql database is initialized and handled by db_action.js and sql_action.js module. |
|**mobius/responder.js** |It is responsible for handling the response process. It receives processing results from app.js and resource.js modules and generates responses from the processing results following the format requested by originator either XML or JSON serialization. |
|**mobius/db_action.js** | This file contains parameters used to connect and access to the database and parameters for returning response results from the database. |
|**mobius/sql_action.js** | This file contains functions to receive data and parameters required for a series of database operations and functions to call db_action.js module to return data from database. |
|**.js** |  |
|**.js** |  |
|**.js** |  |





