## 구조

본 페이지에서는 Pic_AR의 구조에 대해서 설명한다.

![image](https://github.com/twoone17/AR_PhotoZone/assets/82303989/7d3c5190-3150-42aa-84bf-7779a668e348) | ![image](https://github.com/twoone17/AR_PhotoZone/assets/82303989/8ca54a83-eaa9-46a4-a5be-3393611a2fc0)
-- | -- |

대략적인 시스템의 구조도는 다음과 같다.

+ firebase를 활용하여 보안, 데이터베이스, 네트워크, 메시징 등을 일관적으로 편리하게 관리한다.  
+ AR의 구현에 ARCore의 Geospatial API를 활용하여 지리적 앵커 기반 AR 서비스를 구축하였다.
+ TMap RESTful API를 활용하여 도보 경로 안내 데이터를 얻는다.
+ 구글맵 API를 활용하여 포토존 등과 같은 지형 데이터를 시각화 및 활용한다.

Pic_AR은 BaaS Infra structure를 활용했기 때문에, 백엔드 인프라 구조는 따로 존재하지 않는다.
자세한 내용은 [BaaS](https://github.com/twoone17/AR_PhotoZone/wiki/BaaS) 문서 참조