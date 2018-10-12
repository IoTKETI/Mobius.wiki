*Installation Guide for Mobius_v2.0.0 with Linux (Korean)*
# 1. Mobius 소개
## 1.1.	Mobius란? <br/>

Mobius 플랫폼은 oneM2M 국제 표준을 기반으로 IoT(Internet of Things) 서비스 제공을 위해 다양한 IoT Device 정보를 관리하고, 이들 IoT Device의 접근 제어, 인증, 사용자 관리, 복수의 IoT 서비스 조합을 제공하여 어플리케이션을 통해 서비스하기 위한 플랫폼이다. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842646-af8bc380-ce09-11e8-97bc-705c65c43304.gif"></br>
Figure 1 oneM2M 기반 Mobius 플랫폼 개념도
</div><br/><br/>

Mobius 플랫폼은 IoT 디바이스와 연동하기 위해 다음 그림과 같이 REST API (http, mqtt, coap, websocket)를 통해 연동된다. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46842812-c2eb5e80-ce0a-11e8-8317-5c52e5f89173.gif"><br/>
Figure 2 Mobius 와 IoT 디바이스 연동
</div>
<br/>

Mobius 플랫폼은 리소스를 생성하면 자동으로 해당 리소스를 접근할 수 있는 API가 자동으로 생성되며 이를 위한 인터페이스로 REST API인 OPEN API를 제공한다.
<br/>

## 1.2. Mobius 플랫폼 <br/>
### 1.2.1. Mobius 서버 플랫폼 개요 <br/>

Mobius Platform은 물리적 기반인 통신 수단을 사용하여 인터넷에 연결된 사물들이 원활하게 작동하도록 관리하고 사물들의 데이터를 저장하는 서버 소프트웨어 플랫폼으로 일종의 미들웨어라고 말할 수 있다. Mobius Server Platform은 디바이스와 어플리케이션의 통신 연결을 쉽고 편리하게 하며, 개방형 개발 환경에서 누구든지 IoT 서비스를 만들어서 사용할 수 있는 생태계를 구축할 수 있도록 지원한다. <br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843170-7739b480-ce0c-11e8-8bf8-b145c6ffef87.gif"><br/>
Figure 3 Mobius Platform 개요
</div>
<br/>

Mobius는 node js 를 사용하여 JavaScript 언어로 개발된 Mobius 서버 플랫폼으로 국제표준인 oneM2M 표준에 따라 개발되었다. Mobius 개발은 node js의 express framework을 사용하지 않고 express 모듈을 사용하여 개발되었고, http, mqtt, express 등 다양한 node js 모듈을 사용하고 있다. 
<br/><br/>
Mobius Platform은 oneM2M 표준을 준수하여 Http, MQTT, COAP, WebSocket 프로토콜과 Open API를 제공한다. oneM2M 표준에 따라 모비우스의 데이터 구조는 계층적인 리소스 구조를 가지고 있으며, 기본적으로 REST API 방식을 제공합니다. Mobius Platform은 Http Open API를 위한 Http 서버와 MQTT 지원을 위한 MQTT 서버, COAP을 위한 COAP 서버, WebSocket 지원을 위한 WebSocket 서버로 구성되어 있으며, 리소스 저장을 위한 DB는 MySQL DBMS를 사용한다.
<br/><br/>

### 1.2.2. Mobius 서버 플랫폼 주요 기능 <br/>

Mobius Platform은 디바이스와 어플리케이션을 연결하는 중간 매개체로써 디바이스는 서버 플랫폼으로 데이터를 전송하고, 플랫폼은 데이터를 저장한다. 어플리케이션은 Open API를 통해 플랫폼에 저장된 데이터를 조회하고 플랫폼으로 제어 요청을 전송한다. 플랫폼은 설정된 디바이스에 따라 어플리케이션의 제어요청을 다시 디바이스로 전달한다. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843376-6a699080-ce0d-11e8-9d11-0becd38e9dd8.gif"></br>
Figure 4 Mobius 서버 플랫폼 주요 기능
</div>
<br/>

### 1.2.3. Mobius 서버 플랫폼 구성 <br/>

Mobius Platform은 디바이스와 어플리케이션을 연결하며, 디바이스와의 연결을 위해 HTTP, CoAP, MQTT, WebSocket 프로토콜을 지원하며, 리소스 저장을 위한 DB는 MySQL을 사용하여 구성된다.
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843528-40649e00-ce0e-11e8-916a-f3c67819b51a.gif"><br/>
Figure 5 Mobius 서버 플랫폼 시스템 구성
</div>
<br/>

### 1.2.4. Mobius 서버 플랫폼 S/W 아키텍처 </br>

Mobius는 Node JS를 기반으로 JavaScript 언어로 개발되었다. DB는 MySQL을 지원하고 있으며 통신 프로토콜은 HTTP, MQTT, CoAP, WebSocket을 지원한다. 아래는 Mobius의 소프트웨어 아키텍처를 나타낸다.
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843567-7dc92b80-ce0e-11e8-8d03-c6181e9e422c.gif"></br>
Figure 6 Mobius S/W 아키텍처
</div>
<br/>

위의 Mobius SW 아키텍처는 컴포넌트 개념의 기능 아키텍처를 나타낸다. Mobius 플랫폼은 기본적으로 http 서버를 중심으로 MQTT Broker, COAP Server, WebSocket Server가 구축된다. 위의 그림처럼 MQTT의 경우 내부적으로 MQTT  HTTP로 변환하는 proxy를 구현하여 MQTT를 지원하고 있고 COAP과 WebSocket도 같은 구조로 구현되어 있다. <br/>
Mobius는 requester와 responder크게 두 부분으로 구성되고 requester는 DB 엑세스를 위한 컴포넌트를 포함하고 있다. 모든 HTTP request 요청은 requestor 컴포넌트로 전달되고 parser – actor를 거쳐 실제 데이터베이스에 데이터를 엑세스하는 sql문을 만들고 db connector를 통해 데이터를 생성하거나 조회, 검색을 수행한다. DB 데이터 엑세스 결과가 나오면 request에 대한 응답으로 xml, json, cbor의 데이터 포맷을 결정하고 responder에 의해 처리된다.
<br/><br/>
Mobius는 윈도우 파일 탐색기와 같은 트리 형태의 리소스 체계를 가지고 이를 지원하고 있다. 리소스 체계는 파일 탐색기의 폴더를 접근하는 것처럼 각 Resource는 Resource 를 접근할 수 있는 URI와 그대로 매핑된다. 예를 들어 IN-CSE 밑에, AE 밑에, container 밑의 데이터를 접근하는 URL은 아래와 같다.
<br/><br/>
http://hostname:port/IN-CSE_name/AE_name/container_name/contentInstance_name
<br/><br/>

이처럼 모든 리소스는 위와 같은 방법으로 접근할 수 있으며 POST, GET, PUT, DELETE http method를 통해 생성, 조회, 업데이트, 삭제 동작을 수행할 수 있다. (OCEAN의 API 문서 참조) Container 밑에 container를 생성할 수 있고 현재 URL의 깊이는 제한하고 있지 않다.
<br/><br/>


### 1.2.5. Mobius 서버 디렉토리 구조 </br>
다음 그림은 Mobius 플랫폼의 디렉토리 구조를 나타낸다.
<br/>

<div align="center">
<img width="600" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46843744-27102180-ce0f-11e8-8712-b5d1f7346566.GIF"><br/>

</div>
<br/>

Mobius 폴더 구조는 크게 mobius 폴더와 mobius.js, app.js, pxy_mqtt.js, pxy_coap.js, pxy_ws.js, wdt.js, conf.json, package.json, openssl key files로 구성된다. mobius 폴더에는 다시 여러 개의 소스 파일로 구성되어 있고 이중에서 특정 역할을 수행하는 db_action.js, fopt.js, resource.js, responder.js, security.js, sgn.js, sql_action.js, ts_agent.js 소스 파일과 단순 리소스 관련 기능을 수행하는 소스파일로 구성되어 있다. 각 파일에 대한 구체적 기능 및 역할은 아래 표와 같다.
<br/>

<div align="center">
Table 1 Mobius 폴더 구조의 구체적 기능 및 역할
</div>

|  <center>**소스파일**</center> |  <center>**기능 및 역할**</center> |
|:--------|:--------|
|**mobius.js** | mobius를 실행하는 파일로써 Mobius 구동을 위한 설정 값들을 수정할 수 있다. 이 파일을 통해 Mobius의 메인 코드를 로드한다.|
|**app.js** | Mobius의 main 역할을 수행하는 파일로 Mobius로 들어오는 모든 패킷은 이 파일에서 제일 처음 처리한다. 이 파일에서 http 서버를 실행하고 Listen 하고 대기 한다. 이후 패킷이 들어오면 패킷의 타겟 url을 파싱하고 패킷의 body를 분석하여 정상적인 패킷인지 아닌지를 판단하고, 정상적인 패킷으로 판단되면 해당 동작을 수행하는 resource.js로 전달한다. 오류 패킷일 경우 responder.js를 통해 오류를 리턴한다. <br/>이 파일에서 http 서버는 서버가 실행될 때 서버 성능을 개선하기 위해 클러스터링을 통해 서버를 실행하도록 구현한 것이다.|
|**mobius/resource.js** | 이 파일은 mobius가 지원하는 모든 리소스에 대해 create, retrieve, update, delete, notify, discovery를 수행하는 코어 파일이다. app.js에서 검증된 url, body에 대해 해당되는 method에 따라 내부적으로 처리하는 포맷으로 변환하고 실제 데이터베이스 연동작업을 수행한다. 데이터 베이스 동작은 db_action.js와 sql_action.js를 통해 수행된다. |
|**mobius/responder.js** |이 파일은 요청받은 request 패킷에 대해 app.js, resource.js 에 의해 처리된 결과를 response 하는 역할을 수행한다. response 할 때 응답할 데이터를 json, xml 포맷에 맞게 변형한 후 response 한다. |
|**mobius/db_action.js** | 실제 데이터베이스와 연결하고 데이터베이스에 접근하여 결과를 리턴하는 함수를 포함하는 파일이다. |
|**mobius/sql_action.js** | 이 파일은 데이터베이스를 Mobius 동작에 필요한 데이터를 얻기위한 sql문을 만들고 이를 db_action.js의 함수를 통해 데이터베데이터부터 데이터를 리턴받아 전달하는 역할을 수행한다.  |
|**mobius/sgn.js** | 이 파일은 타겟 리소스에 subscription이 차일드로 존재하는지 체크하고 subscription이 존재하면 해당 이벤트를 체크하고 subscription의 notificationUri attribute 정보를 바탕으로 request 메시지를 만들어 전송하는 (notification 전송) 역할을 수행한다.  |
|**mobius/security.js** | 이 파일은 타겟 리소스에 대한 accessControlPolicy를 체킹하여 request 요청에 대해 reject를 할 것인지 허용할 것인지를 판단한다. request 패킷의 X-M2M-Origin 헤더에 포함되어 있는 id 값을 가지고 타겟 리소스에 연결되어 있는 accessControlPolicy 리소스를 확인하여 이 id에 접근 권한이 있는지 확인한다. |
|**mobius/fopt.js** | group 리소스에 대한 fanOutPoint 리소스에 대한 처리를 담당한다. fanOutPoint 리소스는 virtual 리소스로써 group 리소스에 포함된 멤버들 모두에게 요청받은 패킷을 전달하고 그 결과를 모아서 요청자에게 response 한다. |
|**mobius/ts_agent.js** | 이 파일은 timeSeriesInstance 리소스를 관리하는 역할로써 timeSeriesInstance 중에서 missing 되는 데이터들을 주기적으로 모니터링하여 missing 데이터들을 저장한다. |
|**pxymqtt.js** | 이 파일은 websocket to http binding 하는 파일로써 websocket 데이터를 처리하는 파일이다. 시작될 때 websocket 서버를 생성하고 이후 websocket 데이터가 수신되면 이를 http 패킷으로 변환해서 Mobius로 전달하고 Mobius로부터 response을 받으면 이를 다시 websocket 패킷으로 만들어 websocket으로 response 한다. |
|**pxy_coap.js** | 이 파일은 coap to http binding 하는 파일로써 coap 데이터를 처리하는 파일이다. 시작될 때 coap 서버를 생성하고 이후 coap 데이터가 수신되면 이를 http 패킷으로 만들어서 Mobius로 전달하고 response을 받으면 이를 다시 coap 패킷으로 만들어 coap 으로 response 한다. |
|**pxy_ws.js** | 이 파일은 websocket to http binding 하는 파일로써 websocket 데이터를 처리하는 파일이다. 시작될 때 websocket 서버를 생성하고 이후 websocket 데이터가 수신되면 이를 http 패킷으로 변환해서 Mobius로 전달하고 Mobius로부터 response을 받으면 이를 다시 websocket 패킷으로 만들어 websocket으로 response 한다. |
|**mobius/acp.js** | accessControlPolicy 리소스 파일 – 접근제어 관련 리소스 |
|**mobius/ae.js** | AE 리소스 파일 |
|**mobius/cb.js** | CSEBase 리소스 파일 - Mobius 자신의 정보 |
|**mobius/cin.js** | contentInstance 리소스 파일 – 실제 데이터가 저장 |
|**mobius/cnt.js** | container 리소스 파일 |
|**mobius/csr.js** | remoteCSE 리소스 파일 |
|**mobius/grp.js** | group 리소스 파일 |
|**mobius/lcp.js** | locationPolicy 리소스 파일 |
|**mobius/mms.js** | multimediaSession 리소스 파일 |
|**mobius/sd.js** | semanticDescriptor 리소스 파일 |
|**mobius/sub.js** | subscription 리소스 파일 |
|**mobius/ts.js** | timeSeries 리소스 파일 |
|**mobius/tsi.js** | timeSeriesInstance 리소스 파일 |
|**mobius/req.js** | request 리소스 파일 – nonblocking 기능 지원 |
|**mobius/nod.js** | node 리소스 파일 |
|**mobius/mgo.js** | mgmtObj 리소스 파일 |
<br/>

# 2. Mobius 서버 플랫폼 설치
## 2.1. 설치개요 </br>

Mobius Platform은 MySQL DBMS를 사용한다. 먼저 MySQL을 설치하고 MQTT Broker, NodeJS 설치 순으로 설치를 하면 Mobius 서버 구동을 위한 환경이 완성 되고 이후 Mobius 서버를 설치하여 플랫폼 구축을 완료한다.
</br>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845067-c08e0200-ce14-11e8-8789-f1b9c4a6e63c.jpg"></br>
Figure 8 Mobius server installation procedures
</div><br/>

## 2.2.    Pre-requisites Installation (Linux) <br/>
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
①    Open the Terminal Command and input command as below <br/>
*mosquitto_sub -h localhost -t /mytopic/1* <br/>
<br/>
Step -2: Notification test <br/>
②    Open the Terminal Command and input command as below <br/>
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

