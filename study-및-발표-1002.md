모임 및 발표시간 : 10시 ~ 22시

발표를 위한 ppt 수정 및 강좌에서 요구하는 redmine spec 작성을 하였다.
추가로 실제 spec 발표를 하였다.
전반적으로 다른 조에 비해 교수님의 지적이 적은 편이였으나, 다소 수정할 부분이 있다.
chart library의 구조 등의 구체화가 부족한 것이 가장 큰 문제인데, 구체화를 위해서는 더 많은 사전 지식을 필요로 한다.
전체적인 구조를 잡기 위해서 open source library들을 분석하기로 하였는데, 대상 library는 
https://github.com/LeeHyunJae/CreativeIntegratedDesignProject/wiki/Libraries 에 정리 되어 있다.
library분석 및 구조적인 틀은 10월 10일까지 정하기로 하였다.
redmine 작성 내용은 아래와 같다.

h1. Stakeholder Requirements


p>. SK planet Interactive WEB Chart Library
프로젝트 Team E

p>. 컴퓨터공학부 2012-11268 이현재
컴퓨터공학부 2012-11264 이재동
컴퓨터공학부 2012-11259 유재민

{{toc}}


h2. 1. EXECUTIVE SUMMARY

# Introduction
조장 : 이재동
조원 : 유재민, 이현재

h2. 2. GOAL/PROBLEM & REQUIREMENT

본 프로젝트에서는 범용성을 가지는 웹 차트 라이브러리를 직접 구현하고 이를 웹 페이지에 시각화 한다.  


h2. 3. TECHNOLOGY ASSESSMENT

IoT의 발전과 더불어 스마트 케어에 대한 관심이 높아지고 있다. 삼성이나 애플 등에서도 다양한 기기에 신체 정보를 감지할 수 있는 센서를 포함하고 있으며 이를 통하여 사용자에게 다양한 신체정보를 제공한다. 앞으로 스마트 케어 분야의 발전은 계속될 전망이다. 이에 따라 스마트 케어를 뒷받침 해줄 다양한 도구들이 나올 것이며 이를 사용자에게 시각화 해줄 여러 tool들이 필연적으로 필요할 것이다. 해당 프로젝트에서는 그 시작점으로 센서 정보를 웹페이지에 표현해줄 수 있는 차트 라이브러리를 만들 것이다. 현재 이미 다양한 open source 차트 라이브러리가 있으나, 이는 스마트 케어 정보를 표현해주기에는 부족한 점이 많다. 예를 들어 심박수를 측정하여 이를 웹에 표시하려고 하면 단순히 그 변화에 따라 차트를 그려줄 뿐 위험 상태나 부가적인 정보에 대한 표시는 하지 못하는 것이다. 이에 따라 사용자 입장에서 스마트 케어에 대한 정보를 효율적으로 시각화 할 수 있는 웹차트 라이브러리를 만들어 배포하고, 간단하게 실제로 이를 이용하여 개인의 신체정보를 표현해주는 웹 페이지를 만들어 시연할 것이다.

h2. 4. APPROACH

본 프로젝트에서는 심박수, 수면주기, 체온에 대한 차트 라이브러리를 제공한다. 심박수 및 체온의 경우에는 실시간으로 변화를 감지하여 꺾은선 차트로 표현하고, 위험 범위 및 정상 범위 등을 색깔 및 애니메이션 등을 통해 시각적으로 사용자에게 표시해준다. 수면주기의 경우에는 특정 단위 시간마다 데이터를 전송하여 깊은 수면 구간 및 얕은 수면 구간 등을 막대 차트로 표시하여주고 이 또한 색깔 및 애니메이션 등으로 사용자에게 표시한다. 추가적으로 통계 및 알고리즘을 통한 신체 상태 경고 등을 해줄 것이다. 실제로 이를 데모 웹페이지에 구현하여서 실시간으로 신체 정보를 차트로 표시해주고 신체가 경고 상태에 이르게 되면 사용자 및 담당 의사에게 SMS를 전송하는 기능 등을 구현할 것이다. 


h2. 5. DEVELOPMENT ENVIRONMENT

*Server
  -AWS
  -CentOS
  -Node.js

*Client
  -bootstrap
  -html
  -css
  -paho (MQTT Client)

*Broker
  -mosquitto

*Chart Library
  -javascript
  -Canvas
  -WebGL

h2. 6. ARCHITECTURE

Sensor data를 실시간으로 server에 전송한다. 다만 회사 측에서 아두이노 등의 지원이 불가하여 shell file로 임의의 센서 data를 입력하여 가상의 센서처럼 작동할 것이다. server에 data를 넘겨줄 때에는 IoT 표준 protocol인 MQTT를 사용하여 전송한다. 이를 Broker에서 Server의 back-end에 전송하면 서버에서는 이를 web client가 읽을 수 있는 HTTP 형식으로 전송하여준다. 이를 client에서 chart library를 이용해 차트를 그려준다.

h2. 7. BASIC SPEC

•	실시간으로 DATA를 입력받는다.
               -MQTT를 이용하여 스마트기기의 센서값을 실시간으로 받는다.
•	3종류 이상의 스마트케어 전용 차트를 만들 수 있는 라이브러리를 만든다.
•	실시간의 데이터 변화를 차트로 나타낸다.
•	다양한 기기, 다양한 브라우저에서 작동가능 하도록 한다. 


h2. 8. CURRENT STATUS

•	프로젝트 진행에 필요한 지식들을 공부한다.
         -	MQTT 프로토콜에 대해서 공부한다.
         -	AWS SERVER 구축에 대해서 공부한다.
         -	웹 사이트 제작을 위해 HTML ,CSS, BOOTSTRAP을 공부한다.
         -	라이브러리 구현을 위해 JavaScript를 공부한다.
•	Back-end 부분
         -	MQTT를 구축하였다.
         -	AWS SERVER를 설치하였다.
•	Front-end 부분
         -	Web site의구상 및 제작
         -	Bootstrap을 적용

h2. 9. FURTHER PLAN

•	Back-end 파트
         -	MQTT의보완
         -	Data receiver & alarm 기능구현 (Node.js 사용)
•	Front-end 파트
         -	Web site 디자인 및 기능 보완
         -	Library 만들기
	심박수 chart
	수면주기 chart
	체온 chart


h2. 10. DIVISION AND ASSIGNMENT OF WORK

•	경고전송기능:유재민
•	프로토콜변환기능:유재민
•	MQTT 보완:이현재
•	데모 shell 파일작성:이현재
•	Web 디자인 :이재동
•	반응형웹구축 :이재동
•	심박수chart :유재민
•	체온chart :이현재
•	수면주기chart :이재동
•	Chart 애니메이션 :유재민
•	Chart 반응형기능추가 :이현재
•	위험감지알고리즘 :이재동

h2. 11. SCHEDULE

9월
-2주차 – study 및 server 구축
-3주차 –study 및 server 구축
-4주차 – study 및 server 구축, web 디자인

10월
-1주차 –web 디자인, MQTT 보완, 프로토콜변환기능
-2주차 –프로토콜변환기능
-3주차 – 위험감지알고리즘
-4주차 – 심박수 chart, 체온 chart, 수면주기 chart

11월
-1주차 –심박수 chart, 체온 chart, 수면주기 chart
-2주차 –심박수 chart, 체온 chart, 수면주기 chart
-3주차 –심박수 chart, 체온 chart, 수면주기 chart, chart 애니메이션, chart 반응형기능추가
-4주차 – chart 애니메이션, chart 반응형기능추가.

12월
-1주차-chart 애니메이션, chart 반응형기능추가
-2주차 – 경고전송기능, 반응형웹구축
-3주차–데모 shell 파일작성



h1. Stakeholder Requirements


p>. SK Planet Interactive Web Chart Library
프로젝트 Team B

p>. 컴퓨터공학부 2012-11264 이재동
컴퓨터공학부 2011-11268 이현재
컴퓨터공학부 2011-11259 유재민

{{toc}}


h2. 1. INTRODUCTION

1. Introduction
 본 프로젝트는 스마트기기로부터 수집되는 실시간 health data를 입력으로 받아서, 이를 목적에 맞는 스마트케어 전용 차트로 표현하여 웹 페이지에 시각화 하는 것이다. 특히, health data를 차트로 만들어주는 라이브러리를 직접 구현하는 것이 가장 큰 목표이다. MQTT 프로토콜을 이용해 다양한 스마트기기에서 수집되는 data를 입력 받을 것이며, 웹 페이지는 스마트기기의 다양한 디스플레이에서 모두 온전하게 볼 수 있도록 반응형으로 구현할 것이다.

2. Definitions
* MQTT : MQTT는 경량의 Publish/Subscribe(Pub/Sub) 메시징 프로토콜이다. M2M(machine-to-machine)와 IoT(Internet of things)에서의 사용을 목적으로 만들었다. 이를 위해서 낮은 전력, 낮은 대역폭 환경에서도 사용할 수 있도록 설계됐다.
* 반응형 웹 : 디바이스 종류에 따라 웹 페이지의 크기가 자동적으로 재조정 되는 것을 말한다. 어떠한 환경에서도 그에 맞게 사이즈가 변화되어 사용자가 보기 편리하게 만들며 오직 하나의 HTML소스 만으로 특정 장치에 최적화된 환경을 사용자에게 제공한다

3. Reference
* MQTT : http://www.joinc.co.kr/modules/moniwiki/wiki.php/man/12/MQTT/Tutorial
* 반응형 웹 : http://www.nextree.co.kr/p8622/


h2. 2. SYSTEM OVERVIEW
 시스템은 Sensor data를 MQTT를 통해 입력받는 INPUT 파트, 실시간으로 입력되는 input data를 이용해 웹에 차트로 나타낼 수 있도록 제공되는 LIBRARY파트, 만들어진 차트를 시각화하여 웹에 표현해주는 WEB파트 크게 3가지 파트로 구성된다.

1. INPUT
 INPUT파트는 스마트기기로 부터 sensing되는 data를 MQTT 프로토콜을 통해 server에 전송해준다. 본 프로젝트에서는 실제 health data를 제공하는 스마트기기의 역할을 simulation하기 위해 shell 파일로 작성하여 실시간으로 data를 보내주는 것으로 한다. 

2. LIBRARY
 LIBRARY파트는 본 프로젝트의 핵심 파트이며, 직접 범용성을 가지는 스마트케어 전용 웹 차트 라이브러리를 구현하는 것이다. 라이브러리는 최소 3가지 이상의 차트를 만들 수 있도록 해야하며, 여러 웹 브라우저에서 사용 가능해야 한다. 기본적으로 제공되는 3가지 차트는 심박수 차트, 수면주기 차트, 체온 차트이다. 각 차트는 실시간으로 입력되는 data에 반응해야 하며, 이용자의 편의를 위해 애니메이션 기능 등을 제공된다. 또한 실시간으로 입력되는 data값을 관찰하며 위험 감지 알고리즘을 이용해 건강상태의 위험, 보통 등을 판별할 수 있으며, 위험 상황시 이용자에게 경고, 알림 기능이 제공된다.

3. WEB
 WEB파트는 기본적으로 LIBRARY를 이용해 만든 스마트케어 전용 chart를 사용자가 볼 수 있도록 해준다. 다양한 스마트기기로 접속해도 chart가 온전하게 보일 수 있도록 반응형 웹으로 구현한다.   


h2. 3. SYSTEM FEATUERS

1. MQTT
 MQTT는 IoT 디바이스와 서버 사이의 통신에 사용하는 프로토콜이다.

2. SERVER
 MQTT 프로토콜을 이용하여 IoT 디바이스와 통신한다.
 IoT 디바이스에게 받은 데이터를 다른 형식으로 변환하여 라이브러리에 전달한다. 
 라이브러리에서 위험 상대 경고 요청이 오면 SMS 서버와 통신하여 사용자에게 SMS를 전송한다.
 주기적으로 데이터를 정리하여 사용자의 이메일로 전송한다.
 데이타베이스(MySQL)에 체계적으로 데이터를 정리한다.

3. LIBRARY
 최소한 세 가지 기능의 차트를 포함한다. (심박수, 체온, 수면주기)
 최소한 두세 가지의 브라우저와 사이트에서 동작한다.
 몇몇 차트는 애니메이션, 사용자 입력에 대한 동적 반응 등을 포함한다.
 모든 차트는 내부적으로 정의된 위험 상태 판단 알고리즘을 가지고 있으며 위험 상태에 다다랐다고 판단될 경우 서버에 요청을 보낸다.
 주기적으로 데이터를 서버에 보내 데이타베이스 저장 및 백업을 요청한다.
 모든 차트는 최소한 두세 가지의 커스터마이즈 기능을 포함한다. (사진, 애니메이션, 위치 조정 등)

4. WEB
 다양한 디바이스에서 동작할 수 있도록 브라우저 크기에 대한 동적 템플릿 변경을 지원한다.
 라이브러리의 특징을 잘 보여줄 수 있도록 간단한 모양을 지닌다.


h2. 4. EXTERNAL SYSTEM FEATURES¶

*Server
-AWS
-CentOS
-Node.js

*Client
-bootstrap
-html
-css
-paho (MQTT Client)

*Broker
-mosquitto

*Chart Library
-javascript
-Canvas
-WebGL


h2. 5. OTHER CONSIDERATIONS

1.Web Client Requirement
-최신 브라우저에서 동작한다.
-사용자의 입력에 동적으로 반응한다.

2.Web Chart Library Requirement
-애니메이션을 포함한다.
-다양한 종류의 차트를 제공한다.
-여러 웹사이트에서 재사용이 가능한 구조로 개발되어 있다.

3.IoT Requirement
-MQTT 프로토콜을 올바르게 이해하고 이를 올바르게 사용한다.
-웹 페이지가 실시간으로 데이터를 받아서 보여준다.

4.Software Engineering Requirement
-코드 계획, 데모, 리뷰, 회고의 과정을 올바르게 수행하며 개발을 진행한다.
-팀이 정한 룰을 잘 지키고 문제점을 꾸준히 개선한다.
-Sprint별로 업무를 나누고 매번 데모와 계획을 수립한다.

