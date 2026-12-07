# 참조 아키텍처 도식

```mermaid
flowchart LR
    User["사용자"]
    R53["Route 53"]
    CF["CloudFront"]
    S3["S3 버킷"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷"]
            ALB["Application Load Balancer"]
        end

        subgraph PrivateA["프라이빗 서브넷 - AZ A"]
            EC2A["EC2 웹 서버 A"]
            RDSPrimary["RDS 주 DB"]
        end

        subgraph PrivateB["프라이빗 서브넷 - AZ B"]
            EC2B["EC2 웹 서버 B"]
            RDSStandby["RDS 대기 DB"]
        end
    end

    User -->|DNS 조회| R53
    User -->|정적 파일 요청| CF
    CF -->|정적 파일 조회| S3
    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| EC2A
    ALB -->|HTTPS 요청 전달| EC2B
    EC2A -->|읽기·쓰기| RDSPrimary
    EC2B -->|읽기·쓰기| RDSPrimary
    RDSPrimary -.->|동기 복제| RDSStandby
```


## Kubernetes 적용 아키텍처 (Amazon EKS)

```mermaid
flowchart LR
    U["사용자"]
    DNS["Route 53"]
    CF["CloudFront"]
    S3["S3 버킷"]
    CP["EKS 관리형 컨트롤 플레인"]

    subgraph VPC["VPC"]
        subgraph PUB["퍼블릭 서브넷 - AZ A·B"]
            ALB["Application Load Balancer"]
        end
        subgraph K8S["EKS 클러스터 - 논리적 구성"]
            ING["Ingress"]
            SVC["Service"]
            LBC["AWS Load Balancer Controller"]
            DEP["Deployment"]
            HPA["HPA"]
        end
        subgraph A["프라이빗 애플리케이션 서브넷 - AZ A"]
            subgraph NA["EC2 워커 노드 A"]
                PA["웹 애플리케이션 Pod A"]
            end
        end
        subgraph B["프라이빗 애플리케이션 서브넷 - AZ B"]
            subgraph NB["EC2 워커 노드 B"]
                PB["웹 애플리케이션 Pod B"]
            end
        end
        subgraph DA["프라이빗 DB 서브넷 - AZ A"]
            DB["RDS 주 DB"]
        end
        subgraph DBB["프라이빗 DB 서브넷 - AZ B"]
            ST["RDS 대기 DB"]
        end
    end

    U -->|DNS 조회| DNS
    U -->|정적 파일 요청| CF
    CF -->|정적 파일 조회| S3
    U -->|HTTPS 요청| ALB
    ALB -->|HTTPS 전달 - IP 타깃| PA
    ALB -->|HTTPS 전달 - IP 타깃| PB
    ING -.->|백엔드 지정| SVC
    LBC -.->|Ingress 설정 감시| ING
    LBC -.->|Service 및 엔드포인트 감시| SVC
    LBC -.->|ALB 및 타깃 구성| ALB
    SVC -.->|Pod 선택| PA
    SVC -.->|Pod 선택| PB
    CP -.->|노드 관리 및 스케줄링| NA
    CP -.->|노드 관리 및 스케줄링| NB
    DEP -.->|복제본 관리| PA
    DEP -.->|복제본 관리| PB
    HPA -.->|복제본 수 조절| DEP
    PA -->|읽기·쓰기| DB
    PB -->|읽기·쓰기| DB
    DB -.->|동기 복제| ST
```

- Amazon EKS 관리형 컨트롤 플레인과 EC2 워커 노드를 사용한다. 워커 노드 및 Pod는 두 AZ에 분산한다.
- ALB는 두 AZ의 퍼블릭 서브넷에 배치하며 AWS Load Balancer Controller가 Ingress 및 Service 설정을 바탕으로 구성한다. IP 타깃 모드에서는 ALB가 Pod에 직접 요청을 전달한다. Ingress와 Service는 논리적 설정이며 별도의 요청 경유 장비가 아니다.
- ALB에서 Pod까지 HTTPS를 사용하도록 백엔드 프로토콜과 애플리케이션 TLS를 구성하는 설계이다.
- Deployment는 Pod 복제본을 관리하고 HPA는 메트릭에 따라 복제본 수를 조절한다. 워커 노드 확장은 별도로 Cluster Autoscaler 또는 Karpenter 등을 구성한다.
- AZ 분산은 topology spread constraints 등으로 구성하며, HPA에는 메트릭 수집 환경이 필요하다.
- RDS는 Multi-AZ DB 인스턴스 구성으로 유지한다. 실선은 요청 및 데이터 접근, 점선은 제어 관계 또는 동기 복제를 나타낸다.
- Route 53 DNS 조회는 단순화한 표현이다. 이 도식은 설계 예시이며 실제 AWS 리소스를 생성하지 않는다.


## Draw.io 아키텍처 작성 프롬프트 — 사용자 원본

```text
draw.io로 AWS 아키텍처 도식을 그려 줘. draw.io의 AWS 공식 아이콘을 쓴다.

- 경계: AWS 클라우드 > 서울 리전 > VPC > 가용영역 A·B > 퍼블릭·프라이빗 서브넷
- Route 53과 CloudFront는 리전 밖, S3 버킷은 리전 안 VPC 밖에 둔다.
- 퍼블릭 서브넷: ALB / 프라이빗 서브넷: EC2 웹 서버 A·B, RDS 주 DB(A)·대기 DB(B)
- 화살표 라벨: DNS 조회, 정적 파일, 원본 요청, HTTPS 요청, 트래픽 분산, 읽기·쓰기, 동기 복제(점선)
- 왼쪽부터 엣지 → 퍼블릭 → 프라이빗 → 데이터 순으로 놓고, 아이콘과 글자가 겹치지 않게 한다.
- 관리형 서비스와 직접 패치하는 EC2를 아이콘 아래 라벨로 구분한다.
```

## Draw.io 아키텍처 작성 프롬프트 — 개선 버전

```text
draw.io를 사용하여 AWS 참조 아키텍처 도식을 작성해 줘. AWS 공식 아키텍처 아이콘을 사용하고, 생성 후 개별 요소를 편집할 수 있도록 구성해 줘.

### 1. 경계 및 리소스 배치

- AWS 클라우드 > 서울 리전(ap-northeast-2) > VPC > 가용 영역 A·B > 퍼블릭·프라이빗 서브넷 순으로 경계를 구성한다.
- 사용자는 AWS 클라우드 경계 외부에 배치한다.
- Route 53과 CloudFront는 AWS 클라우드 내부, 리전 외부에 배치한다.
- S3 버킷은 리전 내부, VPC 외부에 배치한다.
- ALB는 가용 영역 A·B의 퍼블릭 서브넷에 걸쳐 배치한다.
- EC2 웹 서버 A·B는 각 가용 영역의 프라이빗 애플리케이션 서브넷에 배치한다.
- RDS 주 DB는 가용 영역 A, 대기 DB는 가용 영역 B의 프라이빗 DB 서브넷에 배치한다.

### 2. 연결 관계 및 화살표 라벨

- 사용자 → Route 53: DNS 조회
- 사용자 → CloudFront: 정적 파일 요청
- CloudFront → S3 버킷: 원본 요청
- 사용자 → ALB: HTTPS 요청
- ALB → EC2 웹 서버 A: 트래픽 분산
- ALB → EC2 웹 서버 B: 트래픽 분산
- EC2 웹 서버 A → RDS 주 DB: 읽기·쓰기
- EC2 웹 서버 B → RDS 주 DB: 읽기·쓰기
- RDS 주 DB → RDS 대기 DB: 동기 복제(점선)

### 3. AWS 책임 공유 모델 표현

- Route 53, CloudFront, S3, ALB, RDS는 관리형 서비스로 표시한다.
- EC2는 사용자가 게스트 OS 및 애플리케이션의 보안 업데이트를 관리하는 서비스로 표시한다.
- 관리형 서비스도 데이터, 접근 권한 및 서비스 설정에 대한 사용자 책임이 존재한다는 설명을 추가한다.
- 각 서비스의 관리 책임은 아이콘 아래에 간결하게 표시한다.

### 4. 디자인 및 레이아웃

- 왼쪽부터 사용자 → 엣지 → 퍼블릭 → 프라이빗 애플리케이션 → 데이터 순으로 배치한다.
- AWS 공식 아키텍처 아이콘을 사용한다.
- 아이콘 크기와 글자 크기를 일관되게 유지한다.
- 아이콘, 텍스트, 화살표가 서로 겹치지 않도록 한다.
- 가용 영역과 서브넷의 경계를 명확하게 구분한다.
- 화살표의 교차를 최소화한다.
- 실선은 요청 및 데이터 접근, 점선은 동기 복제를 나타내도록 한다.
- 전체 도식은 한국어로 작성하되 AWS 서비스명과 기술 용어는 영문 명칭을 유지한다.

### 5. 최종 검증

- 요청한 리소스가 모두 포함되었는지 확인한다.
- 리소스 배치와 연결 관계가 올바른지 확인한다.
- 누락된 화살표 라벨이나 겹치는 요소가 없는지 확인한다.
- AWS 공식 아이콘을 사용할 수 없는 경우 임의의 아이콘으로 대체하지 말고 해당 사실을 알려 준다.
```
