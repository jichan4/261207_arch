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
