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

MySQL에 들어가 보면 MySQL의 다양한 버전이 있는데 위 링크를 클릭해서 들어가면 무료로 사용할 수 있는 GPL버전인 MySQL Community Server를 다운받을 수 있다. 여기서는 윈도우에 MySQL을 설치하기 위해 Windows (x86, 64-bit), MySQL Installer MSI라고 적힌 Download 버튼을 클릭한다. (MySQL에는 MySQL Enterprise Edition이나 MySQL Cluster CGE처럼 유로로 사용해야 하는(commercial) 것도 있으니 참고하길 바란다.) </br>

웹 설치가 아닌, 설치파일 전부를 다운로드 받아 설치하기 위해서는 Zip Archive 다운로드 버튼을 클릭한다. 이 버전은 웹 설치가 어려운 곳에서 MySQL을 설치할 때 이 버전을 활용할 수 있다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352128-b388d444-14f7-11e8-807b-ea81459eeec7.png"></br>

로그인 화면이 나오면 회원가입을 하거나 아래에 있는 **No thanks, just start my download** 링크를 클릭해서 다운로드 받는다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352246-4a2ebe44-14f9-11e8-8256-71b1c193ce9a.png"></br>

MySQL 설치파일을 다운받아서 실행시켜보면 위와 같은 화면이 나오면 라이선스에 동의를 하고 Next 버튼을 누른다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352249-4e6b0166-14f9-11e8-8869-1faac8479d9b.png"></br>

설치 스타일에는 Developer Default, Server only, Client only, Full, Custom 이렇게 5가지가 있는데, Mobius를 위해서는 **MySQL Server와 MySQL Workbench**가 필요하다. 여기서 **Custom**을 선택하고 **Next 버튼**을 누르면서 설치를 진행한다. </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352248-4c169c9a-14f9-11e8-8fd0-0ec4be6d8329.png"></br>

설치가 완료되었으면 **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352260-993c0d20-14f9-11e8-9b4c-adaefe54e3e3.png"></br>

MySQL 환경설정 작업을 위해 **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352261-9aed1812-14f9-11e8-99d4-60632aa90f93.png"></br>

환경설정 타입에는 Development Machine, Server Machine, Dedicated Machine이 있는데 필요한 것을 선택하면 되고 여기서는 개발자라고 가정하고 **Development Machine**을 선택한다. **Next** </br>

<img width="600" alt="2018-02-18 22:02" src="https://user-images.githubusercontent.com/29790334/36352262-9db161b6-14f9-11e8-9fc0-46299406fe7a.png"></br>

**루트암호(Root Password)**를 지정한다. </br>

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

