*Installation Guide for Mobius_v2.0.0 with Windows (Korean)*
# Mobius 서버 플랫폼 설치 </br>

## 설치 개요 </br>

Mobius Platform은 MySQL DBMS를 사용한다. 먼저 MySQL을 설치하고 MQTT Broker, NodeJS 설치 순으로 설치를 하면 Mobius 서버 구동을 위한 환경이 완성 되고 이후 Mobius 서버를 설치하여 플랫폼 구축을 완료한다.

<div align="center">
<img width="800" alt="2018-02-18 18:18" src="https://user-images.githubusercontent.com/29790334/36350223-0da21af0-14d8-11e8-8167-83893ef4b897.png"></br>
</div>

## Mobius 구동환경 구축 (Windows) </br>

### MySQL 설치 </br>

Mobius는 데이터 저장 및 관리를 위해 MySQL DB를 기반으로 동작한다. 여기서는 오픈소스 RDBMS인 MySQL을 다운로드 받고 설치하는 방법에 대해 설명한다. </br>

http://www.mysql.com </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352104-5c313bc8-14f7-11e8-984f-802275d9dbb4.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352106-5fc4c386-14f7-11e8-976e-a234ef1f417b.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352107-61a87738-14f7-11e8-89cc-fcfbce5536fa.png"></br>

http://dev.mysql.com/downloads/mysql </br>

MySQL에 들어가 보면 MySQL의 다양한 버전이 있는데 위 링크를 클릭해서 들어가면 무료로 사용할 수 있는 GPL버전인 MySQL Community Server를 다운받을 수 있다. 여기서는 윈도우에 MySQL을 설치하기 위해 **Windows (x86, 64-bit), MySQL Installer MSI라고 적힌 Download 버튼** 을 클릭한다. (MySQL에는 MySQL Enterprise Edition이나 MySQL Cluster CGE처럼 유로로 사용해야 하는(commercial) 것도 있으니 참고하길 바란다.) </br>

웹 설치가 아닌, 설치파일 전부를 다운로드 받아 설치하기 위해서는 Zip Archive 다운로드 버튼을 클릭한다. 이 버전은 웹 설치가 어려운 곳에서 MySQL을 설치할 때 이 버전을 활용할 수 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352128-b388d444-14f7-11e8-807b-ea81459eeec7.png"></br>

로그인 화면이 나오면 회원가입을 하거나 아래에 있는 **No thanks, just start my download** 링크를 클릭해서 다운로드 받는다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352246-4a2ebe44-14f9-11e8-8256-71b1c193ce9a.png"></br>

MySQL 설치파일을 다운받아서 실행시켜보면 위와 같은 화면이 나오면 라이선스에 동의를 하고 **Next 버튼**을 누른다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352249-4e6b0166-14f9-11e8-8869-1faac8479d9b.png"></br>

설치 스타일에는 Developer Default, Server only, Client only, Full, Custom 이렇게 5가지가 있는데, Mobius를 위해서는 **MySQL Server와 MySQL Workbench**가 필요하다. 여기서 **Custom**을 선택하고 **Next 버튼**을 누르면서 설치를 진행한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352248-4c169c9a-14f9-11e8-8fd0-0ec4be6d8329.png"></br>

설치가 완료되었으면 **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352260-993c0d20-14f9-11e8-9b4c-adaefe54e3e3.png"></br>

MySQL 환경설정 작업을 위해 **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352261-9aed1812-14f9-11e8-99d4-60632aa90f93.png"></br>

환경설정 타입에는 Development Machine, Server Machine, Dedicated Machine이 있는데 필요한 것을 선택하면 되고 여기서는 개발자라고 가정하고 **Development Machine**을 선택한다. **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352262-9db161b6-14f9-11e8-9fc0-46299406fe7a.png"></br>

**루트암호(Root Password)** 를 지정한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352263-9f57fafc-14f9-11e8-876e-ead3a6a052d3.png"></br>

윈도우 부팅시 MySQL 자동 실행 옵션을 설정 할 수 있는 화면으로 윈도우 서비스 이름 지정한다. **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352286-ec0eac6a-14f9-11e8-9c13-2e6849647d97.png"></br>

**Execute**를 누르고 MySQL Server 환경설정이 제대로 설정된 것을 확인하고 **Finish**를 누른다.

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352288-ee70b142-14f9-11e8-8e9c-d26b8e6f3a1a.png"></br>

기타 환경설정을 위해 **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352289-f0c7a694-14f9-11e8-83e2-80bb57380472.png"></br>

루트 ID와 암호를 입력하고 체크 후 계속 **Next, Execute, Finish 버튼**을 누른다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352290-f2fef282-14f9-11e8-8217-741021815660.png"></br>

MySQL 설치가 완료되었다. 마지막 **Finish 버튼**을 누른다. </br>

### MQTT 서버 설치 </br>

Mobius Platform은 디바이스와의 통신을 위해 MQTT 프로토콜을 지원하고 있으며 이를 위해서 오픈소스로 제공되는 MQTT broker Mosquitto 서버를 설치한다. </br>

http://mosquitto.org </br>

위의 사이트에서 다운로드 받을 수 있다. MQTT 서버는 만약 MQTT를 지원하지 않는다면 설치를 하지 않아도 무방하다. 사이트에서 **다운로드 메뉴**를 누르고 **Binary Installation** 의 **Windows 설치파일 ( mosquitto-1.4.3-install-win32.exe )** 을 선택하여 mosquito 설치파일을 다운로드 하여 설치한다. 현재 버전은 추가로 작업해야 하는 작업이 있는데 이에 대한 설치 방법은 “mosquitto 설치” 인터넷으로 검색하면 쉽게 찾을 수 있고 그대로 따라해서 설치할 수 있다. 본 문서는 추가 작업 없는 이전 버전을 설치하는 방법에 대해 설명한다.

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352366-35af193a-14fb-11e8-870e-45608a86a54b.png"></br>

mosquitto 사이트의 download 사이트에서 **Older downloads are available** 을 선택한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352380-63494730-14fb-11e8-8580-8d47dafc9c89.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352369-3b609e08-14fb-11e8-817b-189caf9b420f.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352371-3d3f1c04-14fb-11e8-99b6-11ce04af272e.png"></br>

파일 목록이 보이면 표시된 순서대로 클릭하여 다운로드 하면 mosquitto mqtt broker를 설치할 수 있다. 다운로드한 설치파일을 실행하면 다음과 같이 설치가 진행된다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352389-8b740ca4-14fb-11e8-8f1c-d07b329f2c24.png"></br>

설치 중에 아래의 그림처럼 윈도우 서비스로 mosquito 서버를 시작하는 옵션이 나오는데 아래와 같이 **디폴트**로 두고 **Next**를 누른다. 설치 후 별도의 작업 없이 윈도우 서비스로 등록되어 mosquito 서버가 자동을 시작되는 옵션이다.

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352390-8d9389a6-14fb-11e8-854b-d2e222f40a78.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352392-90982b2a-14fb-11e8-94f2-3166935e3591.png"></br>

설치가 완료되면 정상적으로 설치가 되었겠지만 아래와 같이 MQTT broker mosquito 서버의 정상 동작을 확인할 수 있다. 설치가 완료되면 윈도우 서비스로 등록한 mosquitto를 시작해 주어야 한다. 다음 그림과같이 **윈도우 작업관리자**를 열면 서비스 탭에서 mosquitto를 찾을 수 있다. 처음 설치된 후에 **mosquitto는 중지됨으로 되어있을 것이고 마우스 오른쪽 버튼을 눌러 시작을 눌러 서비스를 시작**할 수 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352395-9fbefa84-14fb-11e8-80b6-a7064aabd126.png"></br>

mosquitto가 제대로 설치되었는지 테스트하기 위해 명령 프롬프트를 실행시키고 아래와 같이 mosquito 서버가 설치된 폴더로 이동하여 다음의 명령어를 실행한다. </br>

`mosquitto_sub.exe -h localhost -t /mytopic/1` </br>

`mosquitto_pub.exe -h localhost -t /mytopic/1 -m "Hello MQTT test"` </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352419-0849bd3c-14fc-11e8-92da-d82f520c15ae.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352420-0a13e61a-14fc-11e8-88a4-521c3e6efd4f.png"></br>


### Node JS 설치  </br>

node.js는 고성능의 비동기 IO (Async/Non-blocking IO)를 지원하는 single thread 기반 네트워크 서버이다. 2009년 Ryan Dahl에 의해 개발이 시작되었고 현재 수많은 지원 모듈을 가지고 있는 오픈 소스 프로젝트 중 하나이다. Node.js는 Google Chrome V8 엔진으로 개발되어 있고 Event 기반의 프로그래밍 모델로써 프로그래밍 언어로는 Java script를 사용한다. 근래에 들어서 많은 인터넷 기업들이 node.js를 도입하고 있다 </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352435-6c233dce-14fc-11e8-9927-5ded1e7eeb21.png"></br>

http://www.nodejs.org 페이지에서 **Install 버튼**을 누르면 OS에 맞는 **인스톨러를 다운로드** 해준다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352438-6f1b2974-14fc-11e8-808f-890d251a7c48.png"></br>

다음으로 위와 같이 다운로드한 인스톨러를 실행한다. **디폴트** 로 **Next 버튼** 을 누르면 설치가 완료되고, 설치가 되었으면 설치된 디렉토리를 **PATH** 에 추가한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352441-7262dc12-14fc-11e8-856f-bce8c71fb4f6.png"></br>

**Path를 선택** 하고 아래와 같이 **C:\Program Files (x86)\nodejs\** 를 추가하고 **확인** 버튼을 누른다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352442-74928ed8-14fc-11e8-8e92-81c3a6231244.png"></br>

노드가 제대로 설치가 되었는지 확인한다. Node.js는 대화형 cli를 제공한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352443-763fe762-14fc-11e8-9450-cc8758180526.png"></br>

위와 같이 실행이 되면 node.js가 제대로 설치가 된 것이다. </br>

## Mobius 설치 </br>

Mobius Platform은 GitHub를 통해 Mobius 서버 플랫폼 소스를 공개하고 있다. Mobius 서버 플랫폼 압축 파일을 다운로드 받은 후, 제공된 매뉴얼에 따라 Port 정보 등의 Configuration 정보를 설정한다. </br>

### 다운로드 및 모듈 설치  </br>

Mobius 설치 파일은 **OCEAN Alliance**에서 제공하는 **GitHub (https://github.com/IoTKETI/Mobius)** 접속하여 아래와 같이 Mobius 서버 파일을 다운로드한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352484-170ca84c-14fd-11e8-915d-9291831f09c1.png"></br>

다운로드한 파일을 적당한 곳에서 압축을 풀면 다음과 같이 node.js 버전의 Mobius 파일들을 볼 수 있다. Node.js는 별도의 컴파일 과정이 필요하지 않으므로 바로 압축을 푼 후 실행할 수 있다. 이전의 MySQL과 Node.js가 제대로 설치가 되어 있다면 Mobius에 사용된 node.js 모듈을 설치하면 별도의 작업없이 실행이 가능하다. </br>

<img width="300" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352498-4b738be6-14fd-11e8-8a5c-856866e23339.png"></br>

mobius.js가 Mobius의 메인 코드를 실행하는 파일이다. app.js는 대문역할과 라우팅 역할을 수행하는 메인 코드이다. mobius 폴더에 있는 파일들이 실제 패킷을 처리하고 DB 엑세스와 응답을 수행하는 코드들이다. 현재는 추가적인 node.js 모듈들이 설치가 되어있지 않아 에러가 날 것이다. 다음과 같이 명령 프롬프트를 실행시키고 npm 툴을 이용해 필요한 모듈을 설치해야 한다. package.json 파일에 필요한 모듈 리스트를 가지고 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352508-65f3e376-14fd-11e8-9020-3831624f2817.png"></br>

위와 같이 **npm install** 을 입력하고 엔터를 치면 아래와 같이 필요한 모듈들이 설치가 된다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352509-67e40bca-14fd-11e8-8003-47ac87560971.png"></br>

<img width="200" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352512-6aa619a2-14fd-11e8-91a9-c664cb74b9e7.png"></br>

이렇게 설치가 되면 다음 그림과 같이 node_modules 폴더가 생긴 것을 볼 수 있다. 이제 모듈 설치가 끝났으니 다음과 같이 node mobius.js를 실행하면 Mobius 서버 플랫폼 설치가 완료된다. </br>

### mobiusdb 데이터베이스 생성 </br>

위의 Mobius 구동 개발환경에서 MySQL을 설치했으므로 MySQL Workbench가 설치가 되어 있을 것이다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352562-2094d28a-14fe-11e8-8f23-ace8caab7e93.png"></br>

MySQL Workbench를 실행하고 **Connections** 를 선택한다. </br>

<img width="200" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352563-233a091a-14fe-11e8-92c0-60a28fbb75fa.png"></br>

MySQL을 설치할 때 설정한 암호를 입력하면 사용할 수 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352565-2738724a-14fe-11e8-8111-8a54ab5e131e.png"></br>

Workbench는 GUI환경에서 MySQL을 다룰 수 있는 프로그램으로 SQL 쿼리를 날릴 수 있는 것은 물론 데이터베이스, 테이블 생성, Import, Export 등 다양한 MySQL 관리 작업을 할 수 있다.  </br>

** 데이터베이스 생성 ** </br>

<img width="200" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352588-80b25fde-14fe-11e8-8e96-efaa99d0f3b3.png"></br>

위의 그림처럼 SCHEMAS 빈 곳에서 **마우스 오른쪽 버튼을 클릭** 하면 뜨는 메뉴에서 **Create Schema…** 선택한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352589-838c800e-14fe-11e8-91a0-b4a8ab4646a7.png"></br>

스키마 생성 창이 뜨면 데이터베이스 이름을 **mobiusdb** 입력하고 **Apply 버튼** 을 누르면 데이터베이스가 생성된다. </br>

<img width="400" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352590-87915fd0-14fe-11e8-9ce6-12ab4d3a7fb5.png"></br>

**mobiusdb** 데이터가 생성이 되면 위의 그림과 같이 왼쪽 창에 데이터베이스가 생성됨을 확인할 수 있고 마우스 오른쪽 버튼을 눌러 **Set as Default Schema** 로 설정을 해 준다. </br>

**mobiusdb로 테이블 가져오기** </br>

Import할 Mobius DB 테이블에 대한 sql 파일은 앞서 다운로드한 Mobius가 설치된 폴더내의 mobius폴더에 위치해 있다. </br>

<img width="200" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352619-03b1d982-14ff-11e8-814c-3b5fea4461c9.png"></br>

mobiusdb로 테이블을 가져오기 위해 Workbench의 Server 메뉴에서 **Data Import** 를 선택한다. Data Import 창에서 **Import from Self-Contained File** 을 선택하고 위의 그림에 있는 **mobiusdb.sql** 파일을 선택한다. 이후 **Default Target Schema** 로 앞서 만든 **mobiusdb를 선택** 하고 **Start Import** 를 누르면 다음 그림과 같이 Mobius에서 사용되는 테이블이 생성된다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352620-06b10658-14ff-11e8-9cdf-ef377f5503e8.png"></br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352621-08d65e74-14ff-11e8-9c4a-148e99a48015.png"></br>

Data Import를 수행한 후에는 테이블이 보이지 않으면 위에 있는 **새로고침 아이콘** 을 클릭해야 Import 된 테이블들을 볼 수 있다. </br>


***


# Mobius 서버 플랫폼 구동 </br>

Mobius 서버 설치까지 정상적으로 설치된 후 Mobius를 구동하기 전에 환경 설정을 해야 정상적으로 구동할 수 있다 </br>

## 환경설정 </br>

Mobius의 환경 설정은 **conf.json** 파일을 통해 설정을 변경할 수 있다. 

<img width="200" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352653-8df4ebca-14ff-11e8-9935-ca51e4ef7170.png"></br>

Mobius 구동 시 필요한 설정은 위와 같이 Mobius가 오픈하는 포트 번호와 환경구축 시 설치한 MySQL 데이터베이스 접근 암호를 설정해줘야 한다. </br>

위의 정보를 구축하고자 하는 설정 정보로 업데이트를 한 후 아래와 같이 설치된 폴더에서 ‘node mobius.js’ 명령어를 실행하여 Mobius 서버 플랫폼을 구동할 수 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352662-ab7a3d30-14ff-11e8-81d9-aad6efab6f1b.png"></br>

추가적으로 설정을 변경하고 싶다면 직접 소스를 변경하여야 한다. 추가적인 설정변경은mobius.js 파일을 통해 이루어 진다. mobius.js 파일에 보면 다음과 같다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352664-bbce7228-14ff-11e8-8b86-72e1d23fcb12.png"></br>

mobius.js 서버의 정보 설정 </br>

**o usecsetype: 서버 타입, Mobius는 IN-CSE로써 ‘in’으로 입력되어야 한다.** </br>

**o usecsebase: Mobius에 대한 CSEBase 이름을 나타낸다. 디폴트로 mobius-yt로 되어 있다.** </br>

**o usecseid: Mobius에 대한 cseid를 입력한다. cseid는 ‘/’로 시작하여야 하며, 디폴트로 csebase 이름 앞에 ‘/’를 붙여서 사용한다.**</br>

**o usedbhost: DB 서버 주소, 디폴트로 localhost를 사용한다.** </br>

**o usemqttbroker: mqtt broker 호스트 주소, 디폴트로 localhost를 사용한다. ** </br>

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



