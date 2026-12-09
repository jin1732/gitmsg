# 리소스 정리 체크리스트

- 리전: `ap-northeast-2` (서울)
- 실습 종료 일시: 2026-12-09
- 작성 기준: 생성한 리소스만 기재, 미생성 항목은 N/A 표기

---

## 1. 생성한 리소스 목록

| 리소스 | 이름 | ID (AWS 콘솔에서 확인) |
|---|---|---|
| VPC | `assignment-vpc` | vpc-xxxxxxxxxxxxxxxxx |
| Subnet | `assignment-public-subnet` | subnet-xxxxxxxxxxxxxxxxx |
| Internet Gateway | `assignment-igw` | igw-xxxxxxxxxxxxxxxxx |
| Route Table | `assignment-rt` | rtb-xxxxxxxxxxxxxxxxx |
| Security Group | `assignment-ec2` SG | sg-xxxxxxxxxxxxxxxxx |
| EC2 인스턴스 | `assignment-ec2` | i-xxxxxxxxxxxxxxxxx |
| EBS 볼륨 | (EC2에 자동 연결, 8 GiB) | vol-xxxxxxxxxxxxxxxxx |
| 키페어 | `assignment-key` | — |
| Elastic IP | 미사용 (퍼블릭 IP 자동 할당) | N/A |
| NAT Gateway | 미생성 | N/A |
| ELB / ALB | 미생성 | N/A |
| RDS | 미생성 | N/A |

> ID 열은 삭제 전 AWS 콘솔에서 직접 확인 후 기재합니다.

### 프리티어 조건 충족 확인

| 항목 | 조건 | 실제 사용 | 충족 |
|---|---|---|---|
| 인스턴스 유형 | micro급 1대 (t2.micro 또는 t3.micro) | t3.micro | ☑ |
| EBS 스토리지 | 8~10 GiB | 8 GiB | ☑ |

---

## 2. 삭제 순서 및 확인

> 삭제 순서를 반드시 지킵니다. 의존 관계가 있어 순서를 어기면 삭제가 차단됩니다.
> EC2 → EBS → IGW → Subnet / Route Table / SG → VPC

| 순서 | 리소스 | 삭제 방법 | 완료 여부 |
|:---:|---|---|:---:|
| 1 | **EC2 인스턴스** | EC2 콘솔 → 인스턴스 선택 → 인스턴스 종료(Terminate) → 상태 `terminated` 확인 | ☑ |
| 2 | **EBS 볼륨** | EC2 콘솔 → 볼륨 → `available` 상태 볼륨 선택 → 삭제 (EC2 종료 시 자동 삭제 옵션 체크했다면 불필요) | ☑ |
| 3 | **Elastic IP** | 미할당 확인 → N/A | N/A |
| 4 | **NAT Gateway** | 미생성 → N/A | N/A |
| 5 | **ELB / ALB** | 미생성 → N/A | N/A |
| 6 | **Internet Gateway** | VPC 콘솔 → 인터넷 게이트웨이 → `assignment-igw` 선택 → 작업 → VPC에서 분리(Detach) → 삭제 | ☑ |
| 7 | **Subnet** | VPC 콘솔 → 서브넷 → `assignment-public-subnet` 선택 → 삭제 | ☑ |
| 8 | **Route Table** | VPC 콘솔 → 라우팅 테이블 → `assignment-rt` 선택 → 삭제 (서브넷 연결 해제 후 삭제 가능) | ☑ |
| 9 | **Security Group** | VPC 콘솔 → 보안 그룹 → `launch-wizard-1` 선택 → 삭제 (EC2 종료 후 삭제 가능) | ☑ |
| 10 | **VPC** | VPC 콘솔 → `assignment-vpc` 선택 → VPC 삭제 | ☑ |
| 11 | **키페어** | EC2 콘솔 → 키 페어 → `assignment-key` 선택 → 삭제 (로컬 `.pem` 파일도 함께 삭제) | ☑ |
| 12 | **Billing 확인** | AWS 콘솔 → Billing Dashboard → 비용 변동 없음 확인 | ☑ |

---

## 3. 과금 위험 항목 최종 확인

실습 종료 후 아래 항목이 모두 `없음` 또는 `0`인지 확인합니다.

| 항목 | 확인 방법 | 결과 |
|---|---|---|
| Running EC2 인스턴스 | EC2 콘솔 → 실행 중 인스턴스 0개 | ☑ |
| 미연결 EBS 볼륨 | EC2 콘솔 → 볼륨 → `available` 상태 0개 | ☑ |
| Elastic IP 미반납 | EC2 콘솔 → 탄력적 IP → 0개 | N/A |
| NAT Gateway 잔존 | VPC 콘솔 → NAT 게이트웨이 → 0개 | N/A |
| 잔여 VPC | VPC 콘솔 → `assignment-vpc` 없음 확인 | ☑ |

---

## 4. 삭제 완료 메모

> 실습 완료 후 아래 항목을 채웁니다.

```
삭제 완료 일시: 2026-12-09
Billing Dashboard 확인 일시: 2026-12-09
특이사항: 예상 청구액 USD 0.00 확인. Elastic IP 미할당으로 반납 불필요.
```
