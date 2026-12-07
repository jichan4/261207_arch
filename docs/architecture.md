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

## Draw.io 아키텍처 도식 결과

### 원본 요청 결과

- [draw.io 편집기에서 열기](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fjichan4%2F261207_arch%2Fmain%2Fdocs%2Farchitecture-original.drawio)
- [GitHub 원본 파일](https://github.com/jichan4/261207_arch/blob/main/docs/architecture-original.drawio)

### 개선 요청 결과

- [draw.io 편집기에서 열기](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fjichan4%2F261207_arch%2Fmain%2Fdocs%2Farchitecture-improved.drawio)
- [GitHub 원본 파일](https://github.com/jichan4/261207_arch/blob/main/docs/architecture-improved.drawio)

두 파일은 draw.io에서 편집할 수 있는 XML 도식이다. 개선 버전은 애플리케이션 및 DB 서브넷을 분리하고 관리 책임 설명을 추가한다.

### Kubernetes (Amazon EKS) 적용 결과

- [draw.io 편집기에서 열기](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fjichan4%2F261207_arch%2Fmain%2Fdocs%2Farchitecture-eks.drawio)
- [GitHub 원본 파일](https://github.com/jichan4/261207_arch/blob/main/docs/architecture-eks.drawio)

기존 AWS4 아이콘과 Kubernetes 논리 구성 요소를 사용한 설계 예시이다. AWS 2026 Kit 적용은 확인되지 않아 보류한다. ALB는 IP 타깃 모드이며 두 AZ의 퍼블릭 서브넷에 연결된다. 점선은 제어 관계 또는 동기 복제이다.
