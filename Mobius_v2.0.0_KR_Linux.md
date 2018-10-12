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

위의 Mobius SW 아키텍처는 컴포넌트 개념의 기능 아키텍처를 나타낸다. Mobius 플랫폼은 기본적으로 http 서버를 중심으로 MQTT Broker, COAP Server, WebSocket Server가 구축된다. 위의 그림처럼 MQTT의 경우 내부적으로 MQTT  HTTP로 변환하는 proxy를 구현하여 MQTT를 지원하고 있고 COAP과 WebSocket도 같은 구조로 구현되어 있다. <br/><br/>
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
Figure 8 Mobius 서버 플랫폼 설치 개요
</div><br/>

## 2.2.	Mobius 구동환경 구축 (Linux) <br/>
### 2.2.1. MySQL 설치 <br/>

Mobius는 데이터 저장 및 관리를 위해 MySQL DB를 기반으로 동작한다. 여기서는 오픈소스 RDBMS인 MySQL을 다운로드 받고 설치하는 방법에 대해 설명한다. Linux 버전은 14.04버전으로 진행하였다.
<br/><br/>
http://www.mysql.com
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845398-4fe7e500-ce16-11e8-980a-4cb07eb20e07.jpg"><br/>
Figure 9 MySQL 소개
</div><br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845450-83c30a80-ce16-11e8-966d-0d37a741f219.jpg"></br>
Figure 10 MySQL deb 파일 다운로드
</div><br/><br/>

MySQL 5.7 버전은 우분투 버전 16.04 이상은 추가 패키지설치없이 진행되기 때문에 “apt-get install mysql-server”라는 명령어만으로 설치 가능하다. 14.04 버전 우분투 버전은 MySQL 5.7버전 설치를 위해 deb파일를 서버로부터 직접 다운받아 패키지설치리스트에 추가해야 한다. “wget http://dev.mysql.com/get/mysql-apt-config_0.6.0-1_all.deb” 다음과 같은 명령어를 통해 다운로드한다. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845608-18c60380-ce17-11e8-8124-ec7ca677a21d.jpg"></br>
Figure 11 MySQL deb 파일 설치 및 다운로드
</div><br/><br/>


다운받은 deb파일을 “dpkg” 명령어를 사용하여 설치합니다. 명령어를 입력하면 설치하려는 MySQL을 선택하는 화면이 나옵니다. MySQL Server(mysql-5.7)를 선택하고 ENTER를 눌러 5.7버전 선택한 후, Apply를 선택하여 ENTER을 누른다. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845824-1617de00-ce18-11e8-8de6-86c098700314.jpg"></br>
Figure 12 MySQL 설치 과정
</div><br/><br/>

*“sudo apt-get update”* 명령어를 통해 설치패키지리스트를 최신화한 후 *“sudo apt-get install mysql-server”* 입력하여 설치를 진행한다. 설치 진행중에 루트 암호를 설정해야하는 화면이 나온다. 이 암호는 추후에 Mobius와 연동을 위해 필요한 암호이기 때문에 꼭 기억 할 수 있는 암호로 설정해야한다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845853-36479d00-ce18-11e8-9ba7-18fe260fcb5d.jpg"></br>
Figure 13 MySQL 버전 확인
</div><br/><br/>

*“mysql –version”* 명령어를 통해 설치된 mysql 버전이 5.7버전인지 확인을 할 수 있다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46845929-7d359280-ce18-11e8-8f37-db49da2b79ff.jpg"></br>
Figure 14 MySQL 실행 확인 </div><br/><br/>

mysql 설치가 완료되면 mysql은 자동으로 실행이 된다. 하지만 실행이 정상으로 되고 있는지 확인을 위해 *“sudo service mysql status”* 를 입력하여 확인한다.
<br/>

### 2.2.2. MQTT 서버 설치 </br>
Mobius Platform은 디바이스와의 통신을 위해 MQTT 프로토콜을 지원하고 있으며 이를 위해서 오픈소스로 제공되는 MQTT broker Mosquitto 서버를 설치한다.
<br/><br/>
http://mosquitto.org
<br/><br/>
위의 사이트에서 버전을 확인 할 수 있으며 만약 MQTT를 지원하지 않는다면 설치를 하지 않아도 무방하다. 현재 Linux버전에서 지원하는 MQTT 버전으로 설치하면 된다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846070-22e90180-ce19-11e8-90a5-e53b3032dee1.jpg"></br>
Figure 15 Mosquitto 소개
</div>
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846102-46ac4780-ce19-11e8-9bb3-0efe94d01d80.jpg"></br>
Figure 16 Mosquitto 설치
</div>
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846131-67749d00-ce19-11e8-8a99-09e006eefd98.jpg"></br>
Figure 17 Mosquitto-clients 설치
</div>
<br/><br/>

Windows mosquitto는 홈페이지에서 하나만 다운로드하여 설치하면 되지만 Linux에서는 mosquitto와 mosquitto-clients 두가지를 각각 설치해야한다. 먼저 mosquitto 서버는 *“sudo apt-get install mosquitto”* 명령어를 통해서 설치한다. 다음으로 mosquitto client는 *“sudo apt-get install mosquitto-clients”* 명령어를 통해 설치한다.
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846177-9ee34980-ce19-11e8-9602-358f29e899ae.jpg"></br>
Figure 18 Mosquitto 버전 확인
</div>
<br/><br/>

설치된 mosquito 버전을 *“mosquitto -v”* 명령어를 통해 확인한다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846214-c20df900-ce19-11e8-8e8d-e109476d283c.jpg"></br>
Figure 19 Mosquitto broker 테스트
</div><br/><br/>

다음 과정을 통해 설치된 mosquitto를 동작테스트를 할 수 있다.
<br/><br/>
mosquitto_sub.exe -h localhost -t /mytopic/1
<br/>
mosquitto_pub.exe -h localhost -t /mytopic/1 -m "Hello MQTT test"
<br/>


### 2.2.3. Node JS 설치 <br/>

Node.js는 고성능의 비동기 IO (Async/Non-blocking IO)를 지원하는 single thread 기반  네트워크 서버이다. 2009년 Ryan Dahl에 의해 개발이 시작되었고 현재 수많은 지원 모듈을 가지고 있는 오픈 소스 프로젝트 중 하나이다. Node.js는 Google Chrome V8 엔진으로 개발되어 있고 Event 기반의 프로그래밍 모델로써 프로그래밍 언어로는 Java script를 사용한다. 근래에 들어서 많은 인터넷 기업들이 Node.js를 도입하고 있다. 
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46846627-5cbb0780-ce1b-11e8-907e-e1a9a7595afe.jpg"></br>
Figure 20 apt repository 추가 
</div>
<br/>

*“sudo apt-get install nodejs”* 명령어를 통해 v6.x 버전을 설치하는 것도 가능하지만 여기에서는 v8.x 버전을 설치 할 것이다. v8.x은 패키지에서 바로 설치하는 것이 불가능하기 때문에 데비안과 우분투 운영체제의 바이너리 배포판 저장소 Node source홈페이지에서 제공 하는 최신 v8 LTS을 *“curl –sL https://deb.nodesource.con/setup_8.x | sudo -E bash –“* 명령어를 통해 apt 저장소를 추가한다. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848167-56308e00-ce23-11e8-9ef1-063bff4ebe39.jpg"></br>
Figure 21 Node js 설치
</div>
<br/>

*“sudo apt-get install –y nodejs”* 명령어를 통해 설치한다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848195-80824b80-ce23-11e8-9958-0173c0bc1cab.jpg"></br>
Figure 22 Node js 버전 확인
</div>
<br/>
 *“node –v”* 명령어를 통해 설치한 버전을 확인한다.
<br/>

## 2.3. Mobius 설치 <br/>

Mobius Platform은 GitHub를 통해 Mobius 서버 플랫폼 소스를 공개하고 있다. Mobius 서버 플랫폼 압축 파일을 다운로드 받은 후, 제공된 매뉴얼에 따라 Port 정보 등의 Configuration 정보를 설정한다.
<br/>

### 2.3.1. 다운로드 및 모듈 설치 <br/>

Mobius 설치 파일은 OCEAN Alliance에서 제공하는 GitHub에 접속하여 아래와 같이 Mobius 서버 파일을 다운로드한다. 
<br/><br/>
https://github.com/IoTKETI/Mobius
<br/><br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848321-1918cb80-ce24-11e8-8cb8-c1132a1760c4.jpg"></br>
Figure 23 GitHub에서 Mobius 다운로드
</div>
<br/>

다운로드한 파일을 적당한 곳에서 압축을 풀면 다음과 같이 node.js 버전의 Mobius 파일들을 볼 수 있다. Node.js는 별도의 컴파일 과정이 필요하지 않으므로 바로 압축을 푼 후 실행할 수 있다. 이전의 MySQL과 Node.js가 제대로 설치가 되어 있다면 Mobius에 사용된 node.js 모듈을 설치하면 별도의 작업없이 실행이 가능하다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858704-dcaa9700-ce46-11e8-9d59-cc3d48c070ec.jpg"></br>
Figure 24 Mobius server package 파일 압축 해제
</div>
<br/>

mobius.js가 Mobius의 메인 코드를 실행하는 파일이다. app.js는 대문 역할과 라우팅 역할을 수행하는 메인 코드이다. mobius 디렉토리에 있는 파일들이 실제 패킷을 처리하고 DB 엑세스와 응답을 수행하는 코드들이다. 현재는 추가적인 node.js 모듈들이 설치가 되어있지 않아 에러가 날 것이다. 다음과 같이 명령 프롬프트를 실행시키고 npm 툴을 이용해 필요한 모듈을 설치해야 한다. package.json 파일에 필요한 모듈 리스트를 가지고 있다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858711-de745a80-ce46-11e8-92f5-d0ba1fbd3c95.jpg"></br>
Figure 25 *npm install* 커맨드 실행 - 추가 node.js 모듈 설치
</div>
<br/>

위와 같이 *“npm install”* 을 입력하고 엔터를 치면 아래와 같이 필요한 모듈들이 설치가 된다. 만약 권한으로 오류가 발생하면 *“sudo npm install”* 로 설치한다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858715-e03e1e00-ce46-11e8-8f9b-0ddeab8de873.jpg"></br>
Figure 26 압축 해제한 소스 폴더에 생성된 node_modules 폴더
</div>
<br/><br/>

이렇게 설치가 되면 다음 그림과 같이 node_modules 폴더가 생긴 것을 볼 수 있다.
이제 모듈 설치가 끝났으니 다음과 같이 “node mobius.js”를 실행하면 Mobius 서버 플랫폼 설치가 완료된다.
<br/>

### 2.3.2. mobiusdb 데이터베이스 생성(Linux) <br/>

다운로드 받은 Mobius 소스코드 디렉토리안에 있는 Mobius 디렉토리에 mobiusdb.sql 파일이 있다 이 파일을 통해 데이터베이스를 구성한다.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858515-673ec680-ce46-11e8-9a95-9833012242da.jpg"></br>
Figure 27 mobiusdb 데이터 베이스 생성
</div>
<br/>

먼저 데이터베이스를 생성하기에 앞서 “sudo mysql –u root –p” 명령어를 입력하여 root 으로 로그인을 한다. 입력하면 패스워드를 입력하라는 메시지를 볼 수 있는데 Mysql을 설치할 때 생성했던 패스워드를 입력한다. 접속이 되면 “CREATE DATABASE mobiusdb;” 를 입력하여 데이터베이스를 생성한다. 생성이 되었는지 “SHOW DATABASES;”를 입력하면 확인할 수 있다. 
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858831-2abf9a80-ce47-11e8-9d70-14be2a682ba4.jpg"></br>
Figure 28 mobiusdb에 테이블 구성
</div>
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46858913-517dd100-ce47-11e8-9f7c-a2d2a416fab6.jpg"></br>
Figure 29 DB 테이블 생성 확인
</div>
<br/>

DB에 정상적으로 테이블이 생성되었는지 확인을 위해 mysql에 로그인하여 “USE mobiusdb;” 를 입력하여 DB를 선택한다. 선택된 mobiusdb안에 “SHOW TABLES;”를 통해 테이블이 구성되어있는 것을 확인 수 있다. 
<br/><br/>


# 3.    Mobius 서버 플랫폼 구동

Mobius 서버 설치까지 정상적으로 설치된 후 Mobius를 구동하기 전에 환경 설정을 해야 정상적으로 구동할 수 있다.
<br/>
<br/>

## 3.1. 환경설정 </br>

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

## 3.2.    Running Mobius Server <br/>
Now users can run node *mobius.js* command to run Mobius server and it runs as shown in Figure 29.
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848571-a1e43700-ce25-11e8-8ebc-d72b5d4c8db3.jpg"></br>
Figure 29 Running Mobius server platform
</div>
<br/>

## 3.3.    Test <br/>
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

①    In ‘Collections’ view, a group of Postman scripts are listed<br/>
②    Click ‘Import’ button and <br/>
③    browse the downloaded script from the saved directory then the Postman script can be automatically added into the collections list.<br/>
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

①    Name the new environment, e.g. Mobius_config<br/>
②    {{mp_url}}: specify the host and port number of Mobius server<br/>
③    {{cb}}: specify CSEBase name of Mobius server<br/>
④    Apply the changes<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848778-bbd24980-ce26-11e8-9ac5-0303a62d8523.JPG"></br>
Figure 33 Manage Postman Environment
</div>
<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46849055-6ac35500-ce28-11e8-9c2c-4d4ec8f2c534.JPG"></br>
Figure 34 Add a new Environment with host and CSEBase information
</div>
<br/>

Besides, there is another way to get the Postman environment, i.e. import directly an environment (POSTMAN Environment Script) that can be downloaded from OCEAN or GitHub.<br/>
After downloading the Postman environment script, import into Postman following steps as shown as Figure 35.<br/>
①    Click ‘Import’ and then pops up a window to choose files<br/>
②    Browse the downloaded Postman environment script from the saved directory<br/>
③    After imported successfully, you can see a new environment is added in the Manage Environments list<br/>

<br/>

<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848912-8417d180-ce27-11e8-8d91-b5c7613ddaa9.jpg"></br>
Figure 35 Import Postman Environment Script
</div>
<br/>

To demonstrate how to use Postman to test Mobius API in case users don’t know how to use Postman. If you are familiar with Postman, just skip this.<br/><br/>

Here we demonstrate CSEBase RETRIEVE request which try to retrieve the CSEBase information from Mobius server. Mapping to REST request, <br/>
①    To use HTTP GET method<br/>
②    Specify the Mobius server access URL <br/>
③    Specify HTTP Headers (at least mandatory headers)<br/>
④    Send request to Mobius server<br/>
⑤    Check the response status code: 200 OK indicates request was accepted and response is returned successfully<br/>
⑥    Check the returned CSEBase information<br/>


<div align="center">
<img width="800" alt="2018-02-14 16:53" src="https://user-images.githubusercontent.com/29790334/46848950-b3c6d980-ce27-11e8-8313-be6ea055a39f.jpg"></br>
Figure 36 Demo capture of CSEBase RETRIEVE Test
</div>
<br/>

Users can test other scripts to deep understand the Mobius server API and we recommend to refer to Mobius REST Reference API User Guide to use and extend Mobius to apply with user-customized services.<br/>