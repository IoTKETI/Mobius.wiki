*Installation Guide for Mobius_v2.0.0 with Linux (Korean)*
# Mobius 서버 플랫폼 설치 </br>

## 설치 개요 </br>

Mobius Platform은 MySQL DBMS를 사용한다. 먼저 MySQL을 설치하고 MQTT Broker, NodeJS 설치 순으로 설치를 하면 Mobius 서버 구동을 위한 환경이 완성 되고 이후 Mobius 서버를 설치하여 플랫폼 구축을 완료한다.

<div align="center">
<img width="800" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350223-0da21af0-14d8-11e8-8167-83893ef4b897.png"></br>
</div>

## Mobius 구동환경 구축 (Linux) </br>

### MySQL 설치 </br>

Mobius는 데이터 저장 및 관리를 위해 MySQL DB를 기반으로 동작한다. 여기서는 오픈소스 RDBMS인 MySQL을 다운로드 받고 설치하는 방법에 대해 설명한다. Linux 버전은 14.04버전으로 진행하였다. </br>

http://www.mysql.com </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350239-6c120bc2-14d8-11e8-8594-8976cd51fb35.png"></br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350246-972bec74-14d8-11e8-8b9a-9f41a244b225.png"></br>

MySQL 5.7 버전은 우분투 버전 16.04 이상은 추가 패키지설치없이 진행되기 때문에 </br>

`apt-get install mysql-server` </br>

라는 명령어만으로 설치 가능하다. 14.04 버전 우분투 버전은 MySQL 5.7버전 설치를 위해 deb파일를 서버로부터 직접 다운받아 패키지설치리스트에 추가해야 한다. 다운로드 명령어는 다음과 같다. </br>

`wget http://dev.mysql.com/get/mysql-apt-config_0.6.0-1_all.deb` </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350255-e033cf2c-14d8-11e8-8410-65995b7ab22c.png"></br>

다운받은 deb파일을 *dpkg* 명령어를 사용하여 설치합니다. 명령어를 입력하면 설치하려는 MySQL을 선택하는 화면이 나옵니다. *MySQL Server(mysql-5.7)*를 선택하고 ENTER를 눌러 5.7버전 선택한 후, Apply를 선택하여 ENTER을 누른다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350274-1e1e689c-14d9-11e8-8eb5-16a7b1063cc0.png"></br>

'sudo apt-get update' </br>

명령어를 통해 설치패키지리스트를 최신화한 후  </br>

`sudo apt-get install mysql-server' </br>

입력하여 설치를 진행한다. 설치 진행중에 루트 암호를 설정해야하는 화면이 나온다. 이 암호는 추후에 Mobius와 연동을 위해 필요한 암호이기 때문에 꼭 기억 할 수 있는 암호로 설정해야한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350279-46313d96-14d9-11e8-95e5-6a16556518dc.png"></br>

*mysql –version* 명령어를 통해 설치된 mysql 버전이 5.7버전인지 확인을 할 수 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350292-87b593de-14d9-11e8-87b6-9f061fded1a6.png"></br>

mysql 설치가 완료되면 mysql은 자동으로 실행이 된다. 하지만 실행이 정상으로 되고 있는지 확인을 위해 다음과 같은 명령어로 확인한다</br>

`sudo service mysql status` </br>

### MQTT 서버 설치 </br>

Mobius Platform은 디바이스와의 통신을 위해 MQTT 프로토콜을 지원하고 있으며 이를 위해서 오픈소스로 제공되는 MQTT broker Mosquitto 서버를 설치한다. </br>

http://mosquitto.org </br>

위의 사이트에서 버전을 확인 할 수 있으며 만약 MQTT를 지원하지 않는다면 설치를 하지 않아도 무방하다. 현재 Linux버전에서 지원하는 MQTT 버전으로 설치하면 된다. </br>

<img width="400" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350314-e78986b2-14d9-11e8-91de-60da2bde56d0.png"></br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350316-e9896f9a-14d9-11e8-8ca8-0c0d02ccd737.png"></br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350318-ec284406-14d9-11e8-9f05-ba19ff305973.png"></br>

Windows mosquitto는 홈페이지에서 하나만 다운로드하여 설치하면 되지만 Linux에서는 mosquitto와 mosquitto-clients 두가지를 각각 설치해야한다. 먼저 mosquitto 서버는 다음과 같은 명령어로 설치한다. </br>

`sudo apt-get install mosquitto` </br>

다음으로 mosquitto client는 다음과 같은 명령어로 설치한다.</br>

`sudo apt-get install mosquitto-clients` </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350351-6bbcd394-14da-11e8-818f-8163421f54e7.png"></br>

설치된 mosquito 버전을 *mosquitto -v* 명령어를 통해 확인한다. </br>

다음 과정을 통해 설치된 mosquitto를 동작테스트를 할 수 있다. </br>

`mosquitto_sub.exe -h localhost -t /mytopic/1` </br>

`mosquitto_pub.exe -h localhost -t /mytopic/1 -m "Hello MQTT test"` </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350402-9ec17056-14da-11e8-94bb-df84a0e86598.png"></br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350403-a084e18e-14da-11e8-8718-fe98a283437e.png"></br>

### Node JS 설치 </br>

Node.js는 고성능의 비동기 IO (Async/Non-blocking IO)를 지원하는 single thread 기반  네트워크 서버이다. 2009년 Ryan Dahl에 의해 개발이 시작되었고 현재 수많은 지원 모듈을 가지고 있는 오픈 소스 프로젝트 중 하나이다. Node.js는 Google Chrome V8 엔진으로 개발되어 있고 Event 기반의 프로그래밍 모델로써 프로그래밍 언어로는 Java script를 사용한다. 근래에 들어서 많은 인터넷 기업들이 Node.js를 도입하고 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350432-f19038d0-14da-11e8-98fb-2c6c4fbf4704.png"></br>

*sudo apt-get install nodejs* 명령어를 통해 v6.x 버전을 설치하는 것도 가능하지만 여기에서는 v8.x 버전을 설치 할 것이다. v8.x은 패키지에서 바로 설치하는 것이 불가능하기 때문에 데비안과 우분투 운영체제의 바이너리 배포판 저장소 Node source홈페이지에서 제공 하는 최신 v8 LTS을 </br> 

`curl –sL https://deb.nodesource.con/setup_8.x | sudo -E bash –` </br>

명령어를 통해 apt 저장소를 추가한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350444-29466902-14db-11e8-9276-ce0de486fdfe.png"></br>

그리고 다음과 같은 명령어를 통해 설치한다. </br>

`sudo apt-get install –y nodejs` </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350459-730ce9da-14db-11e8-8bd2-e013b078fc98.png"></br>

*node –v* 명령어를 통해 설치한 버전을 확인한다. </br>

## Mobius 설치 </br>

Mobius Platform은 GitHub를 통해 Mobius 서버 플랫폼 소스를 공개하고 있다. Mobius 서버 플랫폼 압축 파일을 다운로드 받은 후, 제공된 매뉴얼에 따라 Port 정보 등의 Configuration 정보를 설정한다. </br>

### 다운로드 및 모듈 설치  </br>

Mobius 설치 파일은 *OCEAN Alliance*에서 제공하는 GitHub (https://github.com/IoTKETI/Mobius) 접속하여 아래와 같이 Mobius 서버 파일을 다운로드한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350479-d5e2f040-14db-11e8-82c6-e2cd448e6bea.png"></br>

다운로드한 파일을 적당한 곳에서 압축을 풀면 다음과 같이 node.js 버전의 Mobius 파일들을 볼 수 있다. Node.js는 별도의 컴파일 과정이 필요하지 않으므로 바로 압축을 푼 후 실행할 수 있다. 이전의 MySQL과 Node.js가 제대로 설치가 되어 있다면 Mobius에 사용된 node.js 모듈을 설치하면 별도의 작업없이 실행이 가능하다. </br>

<div align="center">
<img width="300" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350488-f583dc84-14db-11e8-87a7-fb59ee44a6dd.png"></br>
</div>

mobius.js가 Mobius의 메인 코드를 실행하는 파일이다. app.js는 대문 역할과 라우팅 역할을 수행하는 메인 코드이다. mobius 디렉토리에 있는 파일들이 실제 패킷을 처리하고 DB 엑세스와 응답을 수행하는 코드들이다. 현재는 추가적인 node.js 모듈들이 설치가 되어있지 않아 에러가 날 것이다. 다음과 같이 명령 프롬프트를 실행시키고 npm 툴을 이용해 필요한 모듈을 설치해야 한다. package.json 파일에 필요한 모듈 리스트를 가지고 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350498-0d781cc4-14dc-11e8-9629-ba7b04300b7a.png"></br>

위와 같이 명령어를 입력하고 엔터를 치면 아래 그림 같이 필요한 모듈들이 설치가 된다. </br>

`npm install` </br>

만약 권한으로 오류가 발생하면 아래와 같은 명령어로 설치한다 </br>

`sudo npm install` </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350518-58cad6ee-14dc-11e8-8f88-92273839db39.png"></br>

설치가 완료되면 위의 그림과 같이 node_modules 폴더가 생긴 것을 볼 수 있다. 이제 모듈 설치가 끝났으니 다음과 같이 *node mobius.js*를 실행하면 Mobius 서버 플랫폼 설치가 완료된다 </br>

### mobiusdb 데이터베이스 생성(Linux) </br>

다운로드 받은 Mobius 소스코드 디렉토리안에 있는 Mobius 디렉토리에 mobiusdb.sql 파일이 있다 이 파일을 통해 데이터베이스를 구성한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350735-4907d6fe-14e0-11e8-86f4-3ae1edf5a73c.png"></br>

먼저 데이터베이스를 생성하기에 앞서 </br>

`sudo mysql –u root –p` </br>

명령어를 입력하여 root 으로 로그인을 한다. 입력하면 패스워드를 입력하라는 메시지를 볼 수 있는데 Mysql을 설치할 때 생성했던 패스워드를 입력한다. 접속이 되면 </br>

`CREATE DATABASE mobiusdb;`</br>

 를 입력하여 데이터베이스를 생성한다. 생성이 되었는지 </br>

`SHOW DATABASES;` </br>

를 입력하면 확인할 수 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350756-c9bffd30-14e0-11e8-8f1b-f2a31f462d51.png"></br>

다음으로 생성한 Mobius DB 테이블 생성을 위해 mobiusdb.sql 파일이 위치한 \mobius-2.0\mobius 디렉토리로 이동한 후에 </br>

`sudo mysql –u root –p mobiusdb < modiusdb.sql` </br>

명령어를 입력하면 mobiusdb에 테이블이 구성된다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350757-cb66e112-14e0-11e8-83ff-b874d57e83ad.png"></br>

DB에 정상적으로 테이블이 생성되었는지 확인을 위해 mysql에 로그인하여 </br>

`USE mobiusdb;` </br>

를 입력하여 DB를 선택한다. 선택된 mobiusdb안에 </br>

`SHOW TABLES;` </br>

를 통해 테이블이 구성되어있는 것을 확인 수 있다. </br>

***

# Mobius 서버 플랫폼 구동 </br>

Mobius 서버 설치까지 정상적으로 설치된 후 Mobius를 구동하기 전에 환경 설정을 해야 정상적으로 구동할 수 있다. </br>

## 환경설정 </br>

Mobius의 환경 설정은 *conf.json* 파일을 통해 설정을 변경할 수 있다. </br>

<img width="300" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350813-db587c42-14e1-11e8-8c51-d14c0431627f.png"></br>

Mobius 구동 시 필요한 설정은 위와 같이 Mobius가 오픈하는 포트 번호와 환경구축 시 설치한 MySQL 데이터베이스 접근 암호를 설정해줘야 한다. 위의 정보를 구축하고자 하는 설정 정보로 업데이트를 한 후 아래와 같이 설치된 폴더에서 **node mobius.js** 명령어를 실행하여 Mobius 서버 플랫폼을 구동할 수 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350823-11ba337a-14e2-11e8-88bf-4a55b51bce08.png"></br>

추가적으로 설정을 변경하고 싶다면 직접 소스를 변경하여야 한다. 추가적인 설정변경은mobius.js 파일을 통해 이루어 진다. mobius.js 파일에 보면 다음과 같다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350828-31f76252-14e2-11e8-8e87-a7b363200800.png"></br>

mobius.js 서버의 정보 설정 </br>
**o usecsetype: 서버 타입, Mobius는 IN-CSE로써 ‘in’으로 입력되어야 한다.** </br>

**o usecsebase: Mobius에 대한 CSEBase 이름을 나타낸다. 디폴트로 mobius-yt로 되어 있다.**</br>

**o usecseid: Mobius에 대한 cseid를 입력한다. cseid는 ‘/’로 시작하여야 하며, 디폴트로 csebase 이름 앞에 ‘/’를 붙여서 사용한다.**</br>

**o usedbhost: DB 서버 주소, 디폴트로 localhost를 사용한다.**</br>

**o usemqttbroker: mqtt broker 호스트 주소, 디폴트로 localhost를 사용한다.**</br>

## 테스트 </br>

### 리소스뷰어(oneM2M Browser) 활용 </br>

Mobius와 nCube를 통해 만들어진 디바이스가 제대로 동작하는지 테스트하기 위해 웹으로 제공하는 리소스뷰어를 사용할 수 있다. 리소스뷰어는 윈도우 파일 탐색기와 비슷하게 트리 구조의 리소스를 보여주고 리소스 생성, 삭제의 간단한 동작을 수행할 수 있다.
웹버전의 리소스뷰어는 아래의 url로 제공하고 있다. </br>

http://203.253.128.161:7575 </br>

웹버전의 리소스뷰어 Mobius의 리소스만을 볼 수 있는 도구이고 다른 oneM2M 플랫폼의 구조를 볼 수 있는 버전은 OCEAN의 GitHub에 윈도우 응용 프로그램 버전의 oneM2M Browser로 제공하고 있다. 위의 주소로 접속하면 아래와 같이 리소스뷰어 홈페이지가 출력된다. 메뉴의 Sesource Monitor를 선택하거나 표시된 부분을 선택하면 리소스뷰어로 전환된다.

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350882-4a602cf6-14e3-11e8-89fe-e7142230d49b.png"></br>

아래와 같이 리소스뷰어가 보이면 표신된 부분에 Mobius에 생성된 리소스의 url을 입력하고 Strat 버튼을 누르면 해당 url의 리소스 구조를 볼 수 있다. url 부분의 처음은 콤보박스로 되어 있고 이전 Mobius와 Mobius release 2를 선택할 수 있다. 이후 부분은 직접 입력해야 하고 여기에 생성한 AE의 name을 입력하면 된다.</br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350884-61ab444a-14e3-11e8-82bc-0d25fd469e1c.png"></br>

### Postman 활용 </br>

크롬 확장 프로그램인 Postman을 활용하여 직접 구축한 Mobius를 동작을 테스트 할 수 있다. 아래와 같이 크롬 브라우저에서 설정 메뉴를 선택하고 설정화면의 확장 프로그램 탭에서 **더 많은 확장 프로그램 다운로드**를 선택한다. 검색란에 **postman rest client**를 입력하고 Postman을 찾아 설치할 수 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350931-87486bc8-14e4-11e8-98df-d97d8f66fc03.png"></br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350938-a0d48554-14e4-11e8-856a-c01bba4f5baf.png"></br>

Postman을 설치하면 아래와 같이 실행이 된다. Mobius 테스트를 위해 OCEAN에서 미리 만들어 둔 스크립트를 다운받아 Import 한다. Import 하는 방법은 그림과 같이 Collections 탭을 선택하고 바로 오른쪽 위에 Import 메뉴를 선택한다. Import를 위한 창이 열리면 Upload files 탭의 파일 선택을 눌러 OCEAN에서 다운로드 받은 스크립트 파일을 선택하고 Import 한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350952-e41da5de-14e4-11e8-95ed-8b1c75a8f705.png"></br>

Import가 성공하면 아래 그림처럼 왼쪽에 Mobius-yt-release1 이라는 콜렉션 탭이 생성이 될 것이다. 이 테스트 스크립트는 현재 지원되는 리소스의 CRUD를 할 수 있도록 정리를 해 둔 것이고 xml 데이터 포맷으로 테스트 할 수 있도록 설정되어 있다. </br>

<img width="300" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36351031-76d1295e-14e6-11e8-8bc9-77cd2ad0a6d4.png"></br>

테스트를 위해 직접 구축한 서버 정보를 입력해야 하는데 아래 그림과 같이 주소창에서 {{mp_url}} 값을 설정해 주어야 한다. {{mp_url}} 대신에 **http://(직접구축한서버주소):포트번호**를 입력하여 사용할 수 있다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36351039-a61ad9ee-14e6-11e8-8429-38cdd585b7ba.png"></br>

그러면, {{mp_url}} 설정하는 방법은 아래와 같다. </br>

<img width="400" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36351046-cabd902a-14e6-11e8-9933-e024ecf4ba3e.png"></br>

포스트맨 창에서 오른쪽 위에 보면 설정할 수 있는 리스트박스가 있고 이를 선택하면 그림과 같이 리스트 메뉴가 나온다. 이 때 Manage Environments 를 선택한다. </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36351055-e7af8706-14e6-11e8-94d3-0cec00dd62c4.png"></br>

설정 창이 나오면 Add 버튼을 눌러 아래와 같이 {{mp_url}} 값을 입력한다. </br>

**○ 설정에 대한 이름을 입력한다. (mobius-yt:7579)** </br>

**○ mp_url 이라고 입력한다.** </br>

**○ 접속하고자 하는 서버 주소를 입력한다. (http://203.253.128.161:7579) 설정이 완료되면 Add 버튼을 눌러 추가하고 창을 닫는다.** </br>

<img width="600" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36351066-36110e7e-14e7-11e8-8c0f-a9b51a54f4c6.png"></br>

다시 포스트맨 창으로 돌아와서 리스트 박스에서 방금 추가한 설정을 선택하면 이후 매번 주소를 입력할 필요없이 배포한 스크립트를 사용할 수 있다. </br>






