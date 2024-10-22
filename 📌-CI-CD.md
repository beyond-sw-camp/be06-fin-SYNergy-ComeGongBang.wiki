<br/>

## ☑️ Overview
<br/>

frontend - Blue/Green<br/>
Backend - Blue/Green<br/><br/>
- #### Frontend Deployment ( Vue 3.x )
- #### Backend Deployment ( Spring boot 3.3.3 )
- #### Jenkins ( v2.473 )
- #### Docker ( v27.2.0 )
- #### Kubernetes ( v1.29.12 )
- #### Nodes ( Ubuntu 22.04 )
  - Master Node 1 ( `cpu` : 4 core , `memory` : 12GB )
  - Worker Node 4 ( `cpu` : 2 core , `memory` : 8GB )
- #### GitHub Webhook
- #### Docker Hub

---
<br/>

## ☑️ 무중단 배포 - Blue/Green
#### 서비스의 안정성 확보
사용자들이 쿠폰을 발급받고, 결제를 진행하는 시스템에서, 장애나 오류는 고객 경험에 직접적인 영향을 미칠 수 있다.<br/> 
블루/그린 배포 방식은 새로운 버전이 출시될 때 기존 버전을 그대로 유지하며, 모든 트래픽을 ***안전하게 새로운 버전(그린)*** 으로 전환한다.<br/> 
만약 오류가 발생할 경우, ***즉시 블루 버전으로 롤백*** 이 가능하여 ***서비스의 안정성과 가용성을 극대화*** 할 수 있다.

#### 데이터와 사용자 경험의 일관성 보장
데이터베이스나 API 변경이 필요한 경우, 변경된 데이터 구조나 API와 새로운 애플리케이션 버전이 동시에 배포됨으로써 상품의 재고, 주문 처리, 결제 내역 등의 중요한 데이터가 유실되거나 불일치하는 상황을 방지해야한다.<br/>
예를들어, 쇼핑몰의 쿠폰 발행, 결제 시스템과 같은 중요한 기능이 업데이트될 때, 업데이트된 기능이 일부 사용자에게만 제공되면 형평성에 어긋나거나 사용자에게 혼란을 초래할 수 있다.<br>
블루/그린 배포를 통해 한 번에 모든 사용자에게 새 기능을 제공하여, ***사용자 간의 경험 차이를 없애고 동일한 방식으로 기능을 이용*** 할 수 있도록 하였다.<br/><br/>

➡️ 따라서, 즉각적인 롤백을 통한 서비스 안정성 확보, 데이터와 사용자의 일관성 유지를 위해 Blue/Green 배포 방식을 채택하였다.

---
<br/>

## ☑️ 배포 자동화 - Jenkins
Jenkins를 통해 ***새로운 버전을 자동으로 배포하고 관리*** 하도록 하였다.<br/> 
이를 통해 수동 배포 과정에서 발생할 수 있는 사람의 실수를 줄일 수 있으며, 각 배포 시 발생하는 오류나 로그를 자동으로 수집하여 개발자가 빠르게 문제를 식별하고 대응할 수 있다.<br/> 
또한 시스템 가용성이 향상되고, 배포 작업에 필요한 시간과 리소스를 줄일 수 있다.
<br/><br/>

#### [backend pipeline]
![백엔드파이프라인2](https://github.com/user-attachments/assets/9e2c9d06-d135-4bab-b06a-35eeb6313ab8)
#### [frontend pipeline]
![프론트엔드 파이프라인](https://github.com/user-attachments/assets/9da0da0f-cf1d-43b8-bec9-7e35b9b7b6ca)

### 🚀 Blue-Green 배포 시나리오

#### 1. GitHub에서 Webhook 트리거
- 프로젝트 업데이트 및 변경사항을 git에 push
- label이 달린 pull request가 merge될 때 Webhook이 실행된다.
- ```head branch : develop``` 에서 ```base branch : main``` 로 ```merge```
- label : ```backend(frontend)```, ```operation```

#### 2. GitHub가 Webhook을 통해 Jenkins에 이벤트 발생을 전달한다.

#### 3. Jenkins 파이프라인 실행
- 젠킨스는 아래와 같은 파이프라인의 절차를 실행

#### &nbsp; a. 새로운 버전으로 업데이트된 main brnach를 clone

#### &nbsp; b. 프로젝트 빌드
- backend : `./gradlew bootjar`
- frontend : `npm run build`

#### &nbsp; c. Dockerfile Build
- 빌드파일을 docker image로 복사한 후 image push

#### &nbsp; d. ssh 접속
- ssh를 통해 Kubernetes 서버로 접속 후 deployment-green.yml 전송
- 새로운 버전(green)의 pod 실행
- service의 selector을 새로운 버전(green)으로 변경
- 구버전(blue)의 replica를 0으로 변경

#### 4. 무중단 배포 완료
- 최종적으로 Blue/Green 방식을 통해 유저는 중단 없이 서비스의 새로운 버전에 접근 가능

<br>