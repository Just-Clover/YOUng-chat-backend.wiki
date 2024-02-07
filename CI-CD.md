##  🍀CI/CD Tool 결정

### 1. CI / CD 도입 이유

* 채팅 서비스를 개발하며, 지속적인 통합(CI)과 지속적인 배포(CD)의 필요성을 인지했습니다.
* 코드의 통합을 자동화하여 개발 초기 단계부터 문제를 발견하고자 했고, 
* 배포 자동화를 통해 배포 사이클을 빠르고 효율적으로 개선하고자 했습니다.


### 2. Jenkins vs GitHub Action

우리팀은 CI/CD Tool로 자주 언급되는 Jenkins와 GihubActions를 비교해봤습니다.


> **Jenkins**
> 
| 장점                                     | 단점                                                 |
|----------------------------------------|----------------------------------------------------|
| • 다양한 플러그인의 활용이 가능하여 확장성이 높음           | • 비동기 파이프라인이 없어 동기적으로 배포하기 때문에<br/> 배포에 많은 시간이 소요됨 |
| • 캐싱 플러그인을 지원하여 별도 캐싱 메커니즘 작성이 필요하지 않음 | • 별도 서버 설치 필요                                      |
|                                        | • 환경 호환성을 위해 도커 이미지에서 실행해야 함                       |

> **Github Actions**

| 장점                                         | 단점                         |
|--------------------------------------------|----------------------------|
| • GitHub 저장소에 내장되어 있어, 손쉽게 CI/CD를 구성할 수 있음 |• 캐싱 플러그인이 없어 별도 캐싱 메커니즘 작성 필요 |
| • Github 내부 모든 이벤트와 연동 가능                  | 
| • 모든 환경과 호환됨                               |
| • 비동기로 배포됨                                 |                              
| • 클라우드가 있어 서버 별도 설치 필요 없음                  |                            |


### 3. GitHub Actions를 선택한 이유
1. **Github과의 통합성**
   - `Github Actions`는 Github 내부 모든 이벤트와 연동 가능하다는 장점이 존재함
   - 또한 이미 프로젝트 Repository로 Github을 사용 중이었기에, 추가 연동 작업 없이 CI/CD 파이프라인을 구성하고 실행하기 수월함
2. **사용 용이성**
   - 단기간 프로젝트인 만큼 CI/CD 환경을 빠르게 구성해야 했기에 비교적 사용자 친화적인 UI와 학습 커버리지가 적어 팀에게 적합하다고 판단함

## ⭐ CI 파이프라인
- PR이 올라오면 프로젝트를 Build 하고, `SpringBoot` 내의 `TestCode` 실행
- Build 성공하면 Merge 될 수 있도록 하고, 실패하면 Merge 될 수 없도록 `Git branch 보호 전략` 실행

## ⭐ CD 적용 과정

### 1. RabbitMQ 적용 전 CD 구성
#### 1-1. 단일 인스턴스 사용
> RabbitMQ와 같은 외부 Message Broker를 사용하지 않았을 경우, 단일 인스턴스로 띄워도
> 데이터 정합성 문제 없이 서비스가 정상 동작할 것이라고 판단하여 진행하였음
- EC2 인스턴스에 `Redis`, `Docker` 직접 설치
- `Docker Container`로 `SpringBoot Service` 실행하는 로직
- `Github Actions`로 배포 자동화
#### 1-2. 예상 문제점
- 대용량 트래픽 처리를 위한 `AutoScaling`, `LoadBalancer` 적용 시 데이터 정합성 이슈 발생 우려
- 같은 맥락으로, 확장성이 전혀 고려되지 않았으며 안정적인 서비스를 제공할 수 없는 환경이라고 판단

---

### 2. RabbitMQ 적용 후 CD 구성
> RabbitMQ 적용 후, **데이터 정합성**에 대해 고민하며 진행하였음
> 대용량 트래픽 처리를 위해 Scale-Up과 Scale-Out 중 고민하였고, 비용 문제상 Scale-Out으로 결정
#### 2-1. 대용량 트래픽 처리 문제 고민
- 단일 인스턴스로 UT(User Test) 진행 중 적은 수의 요청에도 서버가 다운되는 현상 발견
- `Scale-Out` 도입을 고려하면서, 여러 대의 서버와 여러 명의 클라이언트에 대해 고민
- 클라이언트의 요청은 `LoadBalancer`를 통해 부하 분산 되도록 처리
- 클라이언트의 요청이 한 서버에 간다는 보장이 없어, 다른 서버에 요청이 도달했을 때의 데이터 정합성 문제 고려

#### 2-2. RabbitMQ 인스턴스 생성 및 분리
- `RabbitMQ` 단일 인스턴스를 생성하고, `RabbitMQ:3.12.12-management` Docker Image를 pull 받아 `Docker Container`로 실행
- `Docker`를 사용하면 훨씬 더 안정적으로 서비스를 실행할 수 있다는 장점이 있음
- `SpringBoot Service` 인스턴스도 따로 생성하여 `RabbitMQ` 인스턴스와 통신하도록 구현

#### 2-3. ElastiCache for Redis 적용
- `Redis` 또한 데이터 정합성 이슈가 우려되어 Amazon ElastiCache for Redis를 적용
---

### 3. ⭐ 최종 CD 파이프라인
#### 3-1. ECR, S3, Code Deploy를 이용한 배포 자동화
- `Github Actions` 내 배포 자동화 파이프라인 구현

**`Docker Image` build 후 `ECR`에 push 및 배포 파일 세팅**
```yaml
   - name: Build Docker Image and Push to Amazon ECR
     env:
       REGISTRY: ${{ steps.login-ecr.outputs.registry }}
       REPOSITORY: ${{ secrets.ECR_REPO }}
       IMAGE_TAG: ${{ github.sha }}
     run: |
       aws ecr get-login-password --region ${{ secrets.AWS_REGION }} | sudo docker login -u AWS --password-stdin $REGISTRY
       sudo docker build -t $REGISTRY/$REPOSITORY:$IMAGE_TAG .
       sudo docker push $REGISTRY/$REPOSITORY:$IMAGE_TAG
       mkdir scripts
       touch scripts/deploy.sh
       echo "aws ecr get-login-password --region ${{ secrets.AWS_REGION }} | sudo docker login --username AWS --password-stdin $REGISTRY" >> scripts/deploy.sh
       echo "sudo docker pull $REGISTRY/$REPOSITORY:$IMAGE_TAG" >> scripts/deploy.sh
       echo "sudo docker run -p 8080:8080 -e PROFILE=prod -d --restart always --name ${{ secrets.CONTAINER_NAME }} $REGISTRY/$REPOSITORY:$IMAGE_TAG" >> scripts/deploy.sh

```
<br>

**`S3`에 `appspec.yml`과 `deploy.sh`를 포함한 프로젝트 소스들을 `.zip` 형태로 전송**
```yaml
   - name: upload to s3
     env:
       IMAGE_TAG: ${{ github.sha }}
     run: |
       zip -r deploy-$IMAGE_TAG.zip ./scripts appspec.yml
       aws s3 cp --region ${{ secrets.AWS_REGION }} --acl private ./deploy-$IMAGE_TAG.zip s3://${{ secrets.S3_BUCKETNAME }}
```
<br>

**`Code Deploy`에 배포 명령 전달**
```yaml
   - name: start deploy
     env:
       IMAGE_TAG: ${{ github.sha }}
     run: |
       aws deploy create-deployment --application-name ${{ secrets.APPLICATION_NAME }} \
       --deployment-config-name CodeDeployDefault.OneAtATime \
       --deployment-group-name ${{ secrets.DEPLOY_GROUP }} \
       --s3-location bucket=${{ secrets.S3_BUCKETNAME }},bundleType=zip,key=deploy-$IMAGE_TAG.zip
```

#### 3-2. Zero Downtime Deployment(무중단 배포 - Blue/Green), AutoScaling 적용
- `Scale-Out` 도입에 따른 `AutoScaling` 적용
  - 프로젝트 환경으로 Setting된 EC2 인스턴스를 `AMI`로 만들어서 시작 템플릿 작성
  - `AutoScaling Group`에 시작 템플릿 설정

- `Deploy Group`에 `AutoScaling Group` 설정 및 Blue/Green 배포 진행
  - 설정된 `AutoScaling Group`에 `deploy.sh` 실행
  - 기존 방식과는 다르게, 재배포 시 운영 서버가 중단되고 새롭게 생성된 인스턴스에 연결되는 딜레이 시간이 사라짐
  - 따라서, 조금 더 안정적으로 서비스를 제공할 수 있음
