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




