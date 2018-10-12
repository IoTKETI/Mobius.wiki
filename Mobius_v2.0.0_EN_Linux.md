*Installation Guide for Mobius_v2.0.0 with Linux (English)*
# 1. Mobius
## 1.1. Introduction </br>

Mobius platform is a oneM2M compliant IoT server platform designed to offer diverse IoT services and functionalities such as smart devices control and management, and user management etc. Users can experience the IoT services through user IoT applications. Figure 1 shows the architecture of Mobius platform structured with oneM2M entities and reference points through which any two entities can communicate with each other. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842646-af8bc380-ce09-11e8-97bc-705c65c43304.gif"></br>
Figure 1 oneM2M complied Mobius platform architecture
</div>

Mobius platform provides a series of REST APIs for protocol HTTP, MQTT, CoAP and WebSocket to connect IoT devices together and implements interaction between each other through Mobius as shown as Figure 2. APIs for the creation and retrieval of oneM2M resources are also provided to simplify the procedures of data management. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842812-c2eb5e80-ce0a-11e8-8317-5c52e5f89173.gif"></br>
Figure 2 Interconnection between Mobius and IoT devices
</div>

# 1. Mobius
## 1.1. Introduction </br>

## 1.2. Mobius Platform 
### 1.2.1. Introduction </br>

Mobius is a middleware server platform that connects diverse IoT devices through physical communication media and creates virtual representations (oneM2M resources) for each IoT device to enable the interactions between each other as well as the communication between devices and IoT applications. In this way, Mobius provides an open environment and APIs for users to interconnect their own devices together and develop user-specific IoT services to build an IoT ecosystem. Figure 3 shows the components of Mobius platform i.e. IoT devices, Mobius server, and IoT applications. </br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843170-7739b480-ce0c-11e8-8bf8-b145c6ffef87.gif"></br>
Figure 3 Mobius platform components
</div>
<br/>

The IoT server platform can be implemented using diverse programming languages and the Mobius server platform is developed using Node JS. In addition, Mobius server platform uses Node JS express modules which provides diverse modules for developers including HTTP, XML etc. instead of Node JS express framework.
The Mobius server platform is compliant to oneM2M standards and supports HTTP, CoAP, MQTT and WebSocket bindings specified in oneM2M standards. The Mobius server platform implements oneM2M Infrastructure Node Common Services Entity (IN-CSE) with structured resource architectures and provides IoT services through RESTful APIs. The Mobius server platform uses MySQL DBMS for resources storage. </br>

</br>
### 1.2.2. Mobius Platform Functionalities </br>



