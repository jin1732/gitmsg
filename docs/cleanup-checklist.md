# 리소스 정리 체크리스트

리전: ap-northeast-2 (서울)
실습 종료 일시: YYYY-MM-DD HH:MM

## 1. 생성 기록 (만들 때마다 작성)

| 리소스 | 이름 / ID | 생성 시각 |
|---|---|---|
| VPC | | |
| Subnet | | |
| Internet Gateway | | |
| Route Table | | |
| Security Group | | |
| EC2 인스턴스 | | |
| EBS 볼륨 | | |
| 키페어 | | |
| Elastic IP | 사용 안 함 | |

## 2. 삭제 확인 (삭제 순서대로)

| 순서 | 리소스 | 확인 방법 | 확인 시각 | 근거 | 상태 |
|---|---|---|---|---|---|
| 1 | EC2 인스턴스 | Instances에서 `terminated` | | images/ | ☐ |
| 2 | EBS 볼륨 | Volumes 0개 (`available` 없음) | | images/ | ☐ |
| 3 | ELB/ALB, RDS | 생성했다면 삭제 | | | ☐ / N/A |
| 4 | NAT Gateway | 생성했다면 삭제 (EIP보다 먼저) | | | ☐ / N/A |
| 5 | Elastic IP | Release 완료 | | | ☐ / N/A |
| 6 | Internet Gateway | VPC에서 Detach 후 Delete | | | ☐ |
| 7 | Subnet, Route Table, Security Group | 기본(default) 제외 삭제 | | | ☐ |
| 8 | VPC | Delete VPC | | | ☐ |
| 9 | 키페어 | 삭제 (선택) | | | ☐ |
| 10 | Billing 확인 | 비용과 크레딧 변화 없음 | | images/ | ☐ |

> 삭제 순서: 의존 관계 때문에 위 순서를 지킵니다.
> (서버 → 디스크 → NAT → EIP → IGW → 서브넷 등 → VPC)