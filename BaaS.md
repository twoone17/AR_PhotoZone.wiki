### BaaS

본 페이지에서는 Pic AR가 채택한 인프라 구조인 BaaS에 대해서 기술한다.

***

### BaaS란?
Backend As A Service 의 약자로, 애플리케이션이 백엔드 서버를 별개로 구축 및 관리하지 않고도 서비스할 수 있는 Infra Strcuture의 일종이다.
BaaS의 종류로는 다음과 같은 서비스들이 존재한다.

+ Firebase
+ AWS Amplify
+ Game Spark
+ BackendLess

이외에도 다양한 서비스가 존재한다.

***

### Pic_AR과 BaaS

Pic_AR은 백엔드 서버를 따로 두지 않고 BaaS Infra Strcuture를 활용하였다.  
![image](https://github.com/twoone17/AR_PhotoZone/assets/82303989/584329af-f2ea-4da2-add0-7307853436f1)

위의 예시 중 Firebase를 채택하여 사용자 인증, 데이터베이스, Disaster Recovery 등의 기능들을 제공받아 이를 활용하였다.
