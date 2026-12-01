# 리소스 정리 체크리스트

실습 종료 후 아래 항목을 순서대로 삭제합니다.

| 순서 | 리소스 | 확인 방법 | 상태 |
|------|--------|-----------|------|
| 1 | EC2 인스턴스 종료 | 콘솔 → Instances → Instance State: Terminated | ☐ |
| 2 | Elastic IP Release | 콘솔 → Elastic IPs → Release | ☐ |
| 3 | EBS 볼륨 삭제 | 콘솔 → Volumes → 미연결 볼륨 Delete | ☐ |
| 4 | NAT Gateway 삭제 | 콘솔 → NAT Gateways → Delete (생성했다면) | ☐ |
| 5 | Internet Gateway 분리 및 삭제 | VPC에서 Detach → Delete IGW | ☐ |
| 6 | Subnet 삭제 | 콘솔 → Subnets → Delete | ☐ |
| 7 | Route Table 삭제 | 콘솔 → Route Tables → Delete (기본 RT 제외) | ☐ |
| 8 | Security Group 삭제 | 콘솔 → Security Groups → Delete (default 제외) | ☐ |
| 9 | VPC 삭제 | 콘솔 → Your VPCs → Delete VPC | ☐ |
| 10 | Billing Dashboard 확인 | AWS Console → Billing → 과금 항목 없음 확인 | ☐ |

> 삭제 순서 주의: 의존성이 있으므로 반드시 위 순서대로 진행합니다.
> EC2 종료 → EIP 해제 → EBS → IGW → VPC 순으로 삭제해야 오류가 발생하지 않습니다.
