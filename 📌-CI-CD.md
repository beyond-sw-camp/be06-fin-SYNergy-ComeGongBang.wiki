## 💿 CI/CD

### 🧐 Blue/Green 방식을 사용한 이유 
우리 프로젝트는 소비자에게 일관된 서비스를 제공하는 것을 최우선으로 생각했다. 때문에 배포를 하면서 서비스의 중단이 없는 무중단 배포방식을 선택하기로했다. 그중에서도 카나리 배포가 아닌 Blue/Green 방식을 택한 이유는 우리프로젝트에서 제공하는 선착순 쿠폰서비스는 소비자에게 일관성있고, 동일하게 제공되어야한다. 어느 일부 사용자에게만 적용될 수 있는 가능성을 배제해야했기 때문에 Blue/Green방식을 사용하게 되었다. 

### CI/CD: Jenkins
Jenkins가 GitHub에서 코드를 받아와서 자동 빌드를 시작하고 generic-webhook-trigger를 사용해 특정 브랜치에 코드가 푸시될 때 자동으로 트리거된다. Docker를 사용해 환경을 격리하고, 애플리케이션을 Docker 이미지로 빌드한다. 빌드가 성공하면 해당 이미지는 배포 준비상태가 된다. 빌드가 성공적으로 완료되면, Jenkins는Kubernetes 클러스터에 새로운 이미지를 배포한다.

### 📚구성요소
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

### 🚀 Blue-Green 배포 시나리오

#### 1. 코드 변경 및 Push
- 프로젝트 업데이트 및 변경사항을 git에 push

#### 2. GitHub에서 Webhook 트리거
- 깃허브(원격 저장소) 각 branch 에 최신 버전의 프로젝트가 "push"

#### 3. GitHub는 Jenkins와 연동된 Webhook을 통해 변경된 프로젝트에 대한 HTTP 요청 전송

#### 4. Jenkins 파이프라인 실행
- 젠킨스는 아래와 같은 파이프라인의 절차를 실행

#### &nbsp;　 a. Git 프로젝트 clone 
- Jenkins 서버는 HTTP 요청이 감지되면, 깃허브에 있는 프로젝트 clone. (git clone)

#### &nbsp;　 b. 빌드 실행
- 백엔드 프로젝트의 경우 `./gradlew bootjar` 명령어를 사용해 빌드.
- 프론트엔드 프로젝트의 경우 `npm run build` 명령어를 사용해 빌드.

#### &nbsp;　 c. Docker 이미지 생성
- 생성된 빌드 파일로 Docker image 를 생성 ( ".jar" || "dist 폴더"  )

#### &nbsp;　 d. Docker 이미지 push
- 생성된 Docker image를 Docker Hub에 "push"

#### &nbsp;　 e. Kubernetes 배포 파일 전송
- Jenkins 서버는 Kubernetes 마스터 노드로 배포에 필요한 YAML 파일을 전송

#### &nbsp;　 f. Kubernetes 배포 적용
- ssh를 통해 Kubernetes  master 서버로 접속 후, Kubernetes 마스터 노드는 전송된 .yml 파일을 사용해 변경사항을 적용 (kubectl apply)

#### &nbsp;　 g. Blue/Green 배포 적용
- 새 버전 연결: 변경된 버전의 Deployment를 새로운 라벨(Green)에 따라 서비스와 연결
- 구 버전 종료: 이전 버전(Blue)의 Deployment의 파드 수를 0으로 줄이고, 서비스 연결 제거

#### 5. 무중단 배포 완료
- 최종적으로 Blue/Green 방식을 통해 유저는 중단 없이 서비스의 새로운 버전에 접근 가능

<br>