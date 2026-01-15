# Cloud Service 보안 개론

## Cloud란?
### On-Demand
- 사용한 만큼만 비용 지불
클라우드 컴퓨팅은 네트워크를 통해 IT 리소스를 온디맨드로 제공하고 사용한 만큼만 비용을 지불함

### 서버 - 클라이언트 아키텍쳐
게임을 예로 유저 간의 캐릭터 상태를 공유하기 위해<br>
모든 클라이언트가 정보를 주고 받아야 하는데 유저가 많을 수록 통신도 많아져 지연이 생기게 됨.<br>
이를 효율적으로 해결하기 위해 서버를 두어 서버에서 유저 전체에게 데이터를 전달하는 방식으로<br>
통신의 수가 줄어들어 지연이 줄어든다.<br>

##### 서버의 수요 증가 -> 데이터 센터 설립

**데이터 센터** : 서버를 운영하는 실제 시설
  - 컴퓨팅 하드웨어
  - 네트워킹 장비
  - 전원공급
  - 전기 시스템
  - 비상 발전기
  - 환경 제어 장치 (에어컨, 냉각 장치 등)
  - 실제 운영 인력
  - 기타 모든 인프라
위 리스트는 초기 비용이 비쌈

#### 클라우드 컴퓨팅은 네트워크를 통해 IT 리소스를 온디맨드로 제공하고 사용한 만큼만 비용을 지불함

### 가상화
**물리적으로 1대인 컴퓨터를 소프트웨어 등을 통해 여러개의 논리적 컴퓨터로 만드는 기술**

### 클라우드 컴퓨팅 유형
- IaaS
  - 인프라만 제공
  - OS를 직접 설치하고 필요한 SW를 개발해서 사용
  - Amazon EC2
- PaaS
  - 코드만 올려서 돌릴 수 있도록 구성
  - Runtime같은 실행에 필요한 부분도 같이 제공
  - Firebase, Google App Engine
- SaaS
  - 서비스 자체를 제공
  - 별다른 설정 없이 사용
  - Gmail, Slack, Google Docs

## 클라우드의 특징
### 고가용성
- 장애 상황을 해결하고 서비스를 지속할 수 있는 능력
- 장애 상황을 대응할 준비가 되어있는 아키텍쳐 필요
**장애 상황을 해결할 수 있지만 서비스가 일시적으로 중지될 수 있음**

### 장애 내구성
- 장애 상황에도 서비스를 지속할 수 있는 능력
- 장애 상황에 영향을 받지 않는 아키텍쳐 필요
**장애 상황을 버텨낼 수 있지만 결과적으로 해결을 하진 못함**

- 한 개 이상의 예비 인프라 필요(비용 x2)
- 분산 처리 필요(알고리즘 복잡성 증가)

**고가용성과 장애 내구성 중 어떤 것을 확보할지 고민해야 함

## AWS
**Amazon Web Service**
- 아마존에서 제공하는 세계 최대의 클라우드 컴퓨팅 서비스
- 인터넷을 통해 서버, 스토리지, 데이터 베이스 등 다양한 IT 리소스를 빌려 쓰고, 사용한 만큼 비용을 지불

### 리전
**AWS 서비스가 제공되는 서버의 물리적 위치**
- 리전별로 가능한 서비스가 다름
- 각 리전마다의 고유 코드가 부여됨

#### 리전 선택 시 고려할 점
- 지연 속도
- 법률
- 사용 가능한 AWS 서비스
#### US-East-1 리전의 특징
- 모든 AWS 서비스가 최초로 공개 및 서비스 되는 리전
- 기타 글로벌 서비스의 서비스 리전

### AWS의 가용 영역
- 리전의 하부 단위
  - 하나의 리전은 최소 2개 이상의 가용 영역으로 구성
- AZ로 표기(Availability Zone)

- AZ의 구성
  - 하나 이상의 데이터 센터로 구성
  - AZ간의 연결은 매우 빠른 전용 네트워크로 연결
  - AZ간은 반드시 물리적으로 일정거리 이상 떨어져 있음

### AWS의 대표 서비스
- EC2(가상 컴퓨터 서비스)
- S3(스토리지 서비스)
- Lambda(서버 없이 코드를 실행하는 서비스)
- RDS(관리형 데이터 베이스)
- SNS(메시지 브로커 서비스 / Pub&Sub 방식의 교환)
- SQS(메시지 브로커 서비스 / Produce, Consume 방식의 교환)

### AWS CLI
- AWS 서비스를 터미널에서 제어
- 콘솔에서 하던 모든 작업을 터미널에서 가능
- 자동화에 유리

##### AWS Usage
> aws [option] < command > < subcommand > [parameters]
- option : 옵션
- command : 작업할 서비스 이름
  - S3, EC2 등
- Subcommand : 서비스 안에서 할 작업
  - S3의 버킷 탐색
- Parameters : 추가 파라미터

### EC2
- 인스턴스 목록 보기
  - aws ec2 describe-instances
- 인스턴스 시작
  - aws ec2 start-instances --instance-ids [ec2 id]
- 인스턴스 정지
  - Aws ec2 stop-instances --instance-ids [ec2 id]
- 인스턴스 재부팅
  - aws ec2 reboot-instances --instance-ids [ec2 id]

### S3
- 버킷 생성하기
  - aws s3 mb s3://[bucket name]
- 버킷 목록 조회
  - aws s3 ls
- 특정 버킷 안에 파일 목록
  - aws s3 ls [bucket name]
- 파일 업로드
  - aws s3 cp [file name] s3://[bucket name]
- 터미널에 파일 내용 출력
  - aws s3 cp s3://[bucket name]/[file name] -

### SQS
- 큐 생성
  - aws sqs create-queue --queue-name [Queue Name]
- 큐 목록 보기
  - aws sqs list-queues
- 메시지 보내기
  - aws sqs send-message --queue-url < URL > --message-body "전송할 내용"
- 메시지 받기
  - aws receive-message --queue-url < URL >

### SNS
- 토픽 생성하기
  - aws sns create-topic --name [topic name]
- 토픽 목록 보기
  - aws sqs list-queues
- 토픽 구독
  - aws sns subscribe --topic-arn < ARN > --protocol [protocol]
- 토픽 메시지 발행
  - aws sns publish --topic-arn < ARN > --message [message]

## ARN
**Amazon Resource Name**<br>
- AWS에서 리소스를 고유하게 식별하기 위한 이름
- AWS CLI, IAM 등에서 리소스를 명확하게 지정하기 위해 사용

> arn:partition:service:region:account-id:resource-id

- Partition : 리소스가 있는 파티션
- Service : AWS 서비스
- Region : 리전 코드
- Account-ID : 리소스를 소유한 계정의 ID
- Resource-ID : 리소스를 식별하는 고유 ID

## IAM이란?
**I**dentity and **A**ccess **M**anagement<br>
##### AWS의 주요 보안 및 관리를 담당하는 글로벌 서비스

주요 기능
- AWS 계정 관리 및 리소스/사용자/서비스의 권한 제어
  - 임시 권한 부여
  - 서비스 사용을 위한 인증 정보 부여
- 사용자의 생성, 관리, 계정의 보안
  - Multi-Factor Authentication
  - 사용자의 패스워드 관리
- 다른 계정과의 리소스 공유

### 사용자
실제 AWS를 사용하는 사람 혹은 어플리케이션

### 그룹
사용자의 집합<br>
그룹에 속한 사용자는 그룹에 부여된 권한을 행사함

### 정책
사용자와 그룹, 역할이 무엇을 할 수 있는지에 대한 문서<br>
JSON 형식으로 정의

### 역할
AWS 권한의 집합<br>
특정 사용자나 그룹에 연결되어 있지 않음<br>
다양한 어플리케이션, 서비스, IAM, 사용자가 역할을 받아 사용

## 사용자
- Root
  - 계정을 생성할 때 같이 생성되는 사용자
  - 계정이 모든 권한을 가지고 있으며, 계정 권한을 제한할 방법이 없음
    - 탈취 당했을 때 복구가 매우 어려움
  - 자격증명 부여 가능
- Root의 작업
  - AWS 계정 설정 변경
  - 요금 관련 설정
  - AWS Support Plan 구독, 변경, 취소
  - AWS 계정 삭제
- IAM 사용자
  - IAM을 통해 생성한 사용자
  - 생성 시 권한이 따로 부여되지 않음
  - 자격증명 부여 가능
  - 콘솔 로그인 가능
  - 사람 뿐만 아니라 어플리케이션 같은 다른 주체도 대표 가능

## 정책
**사용자와 그룹, 역할이 무엇을 할 수 있는지에 관한 문서<br>
JSON 형식으로 정의<br>
그룹, 역할, 유저 등에 부여되어 각 주체가 행동 가능한 권한을 정의<br>

- 구성
  - Resource : 어떤 AWS 리소스에 대해서
  - Principal : 누가
  - Action : 어떤 행동을
  - Effect : 허용하냐 / 거부하냐
  - Condition(선택) : 정책이 적용되는 조건

```json
{
  "Effect":"Allow", // 허용
  "Principal":"*", // 누가? -> 모두
  "Action":"s3:GetObject", // 다운로드/읽기 권한
  "Resource":"arn:aws:s3:::thebigiamchallenge-storage-9979f4b/*" // AWS 리소스
}
```
`모든 사용자가 arn:aws:s3:::thebigiamchallenge-storage-9979f4b/* 에 대하여 다운로드/읽기 권한을 가질 수 있다.`
<br>

### IAM Identify base
- 행위자에게 부여되는 정책
- 사용자나 그룹을 선택한 뒤, 해당 주체가 어떤 대상에게 무슨 작업을 할 수 있는 지 설정

```json
{
  "Effect":"Allow", // 허용
  "Action":"s3:List", // 리스트
  "Resource":"*" // AWS 리소스
}
```

`해당 사용자는 S3 전체에 대해 리스트할 수 있는 권한을 허용`
<br>

### Resource base policy
- 해당 리소스가 누구에게 어떤 작업을 허용해 줄 지 결정
- 행위자가 아닌 버킷 등 리소스에 직접 부여하는 정책
- 해당 정책에는 principal이 반드시 명시되어야 함
```json
{
  "Effect":"Allow", // 허용
  "Action":"s3:GetObject", // 리스트
  "Resource":"arn:aws:s3:::thebigiamchallenge-storage-9979f4b/*" // AWS 리소스
}
```
`해당 스토리지에 대해 모든 사용자가 GetObject작업(다운로드/읽기)을 수용`
