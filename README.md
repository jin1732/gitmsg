# AWS 웹 서비스 인프라 구축 (Cloud Infra Mission)

#### 이 프로젝트는 AWS를 활용하여 VPC, EC2, 보안 그룹 등 웹 서비스 인프라를 직접 설계하고 구축하는 실습입니다.컴퓨팅, 네트워크, 스토리지, 보안 요소를 조합해 외부에서 접속 가능한 안정적인 서비스 환경을 완성합니다.

---

<br><br>

>## 1. 실행 환경

- Cloud Provider: Amazon Web Services (AWS)
- Region: 서울 (ap-northeast-2)
- Account: IAM 사용자 (루트 계정 미사용)
- Instance: t2.micro (프리 티어)
- OS: Ubuntu LTS
- Storage: EBS 8GiB
- Web Server: Nginx

<br><br>

>## 2. 사전 준비: AWS 계정 생성

### ① AWS 계정 생성
- [https://signin.aws.amazon.com/signup?request_type=register]접속 
- 이메일을 사용하여 AWS 계정 생성
- 루트 사용자 계정으로 로그인
- 계정 생성 및 기본 정보 설정 완료

### ② AWS Organizations 설정
- [https://console.aws.amazon.com/organizations/]접속 
- Management Account 생성 확인
- 프로젝트용 계정 Next Big Thing 생성 확인
- Organizations의 Advanced features 활성화 완료

### ③ 서울 리전 설정
- AWS 콘솔의 리전 표시 설정에서 서울 리전 추가
- 리전 코드: ap-northeast-2
- 서울 리전 선택 후 VPC 콘솔 접속 확인

### ④ 보안 설정

#### 루트 사용자 계정의 MFA 설정 진행
- AWS Root 사용자로 로그인
- MFA 장치 유형에서 Authenticator app 선택
- MFA 장치 이름: AWS-Root-MFA
- Microsoft Authenticator 앱으로 QR 코드 스캔
- 앱에서 생성된 연속된 6자리 인증 코드 2개 입력
- Register MFA를 눌러 등록 완료
- 등록 성공 메시지 확인
- IAM 대시보드에서 '루트 사용자에게 MFA 있음' 초록색 체크 표시 확인
![MFA 등록 성공](images/보안1_MFA등록.png)

#### AWS 보안 자격 증명에서 MFA 설정 확인
- AWS 보안 자격 증명 접속
- 멀티 팩터 인증(MFA) 항목에서 등록 상태 확인
- MFA 장치 유형: 가상(Virtual)
- MFA 장치 식별자: AWS-Root-MFA
- 등록된 MFA 장치 수: 1개
![MFA 등록 상태 확인](images/보안2_MFA등록확인.png)

### 학습한 주요 용어
- **루트 계정**: AWS 가입 시 생성되는 최고 권한 계정입니다. MFA 설정 후 평소에는 사용하지 않습니다.
- **가상MFA (Virtual Multi-Factor Authentication)**: 스마트폰의 인증 앱을 이용해 일회용 인증 코드를 생성하는 비밀번호 외에 추가 인증 수단을 요구하는 보안 방식입니다.
- **Authenticator app**: Microsoft Authenticator와 같은 인증 앱으로, AWS 로그인 시 추가 인증 코드를 제공합니다.

<br><br>

>## 3. 로컬 폴더 + Git/GitHub 세팅

### ① 프로젝트 폴더 구조

제출 결과물 경로를 미리 잡아두어 단계가 진행될수록 채워나가는 구조로 설계했습니다.

```
gitmsg
├── docs/
│   ├── architecture.png        # VPC · Subnet · IGW · EC2 · SG 아키텍처 다이어그램
│   ├── troubleshooting.md      # 트러블슈팅 보고서
│   └── cleanup-checklist.md    # 리소스 정리 체크리스트
├── images/                     # 외부 접속 검증 스크린샷
├── .gitignore
└── README.md
```

### ② Git 초기화 및 GitHub 연결

```bash
git init
git branch -m main
git add .
git commit -m "로컬 폴더 + Git/GitHub 세팅"

git remote add origin https://github.com/<본인ID>/gitmsg.git
git push -u origin main
```

### ③ .gitignore 설정

키페어(.pem)와 macOS 시스템 파일은 Git 추적에서 제외합니다.

```
.DS_Store
*.pem
*.key
# 인증 정보
.env
.aws/
credentials
```

### 학습한 주요 용어
- **.gitignore**: Git이 추적하지 않을 파일 목록을 정의하는 파일입니다. 키페어처럼 외부에 노출되면 안 되는 파일을 제외합니다.

<br><br>

>## 4. IAM 사용자 생성 + 최소권한 정책

루트 계정은 모든 권한을 가지므로 일상적인 작업에 사용하면 보안 위협이 큽니다. IAM 사용자를 별도로 생성하고 필요한 권한만 부여하는 최소권한 원칙을 적용합니다.

### ① IAM 사용자 생성

1. AWS 콘솔 → **IAM** → **사용자** → **사용자 생성**
2. 사용자 이름 입력 (예: `dev-user`)
3. **AWS Management Console 액세스** 활성화
4. 콘솔 비밀번호 설정 → 사용자 생성 완료

### ② 커스텀 인라인 정책 생성 및 연결

관리형 정책(`AmazonEC2FullAccess` 등)은 실습에 불필요한 권한까지 포함되어 최소권한 원칙에 맞지 않습니다.
EC2·VPC의 생성, 조회, 태그, 연결 작업만 허용하는 직접 정책을 작성합니다.

1. **IAM** → **정책** → **정책 생성** → **JSON** 탭 선택
2. 아래 정책 입력 후 저장 (정책 이름: `dev-ec2-vpc-policy`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EC2Actions",
      "Effect": "Allow",
      "Action": [
        "ec2:RunInstances",
        "ec2:TerminateInstances",
        "ec2:DescribeInstances",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeImages",
        "ec2:CreateKeyPair",
        "ec2:DeleteKeyPair",
        "ec2:DescribeKeyPairs",
        "ec2:CreateTags",
        "ec2:DescribeTags"
      ],
      "Resource": "*"
    },
    {
      "Sid": "VPCActions",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc",
        "ec2:DeleteVpc",
        "ec2:DescribeVpcs",
        "ec2:CreateSubnet",
        "ec2:DeleteSubnet",
        "ec2:DescribeSubnets",
        "ec2:ModifySubnetAttribute",
        "ec2:CreateInternetGateway",
        "ec2:DeleteInternetGateway",
        "ec2:AttachInternetGateway",
        "ec2:DetachInternetGateway",
        "ec2:DescribeInternetGateways",
        "ec2:CreateRouteTable",
        "ec2:DeleteRouteTable",
        "ec2:CreateRoute",
        "ec2:DeleteRoute",
        "ec2:AssociateRouteTable",
        "ec2:DisassociateRouteTable",
        "ec2:DescribeRouteTables",
        "ec2:CreateSecurityGroup",
        "ec2:DeleteSecurityGroup",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    }
  ]
}
```

3. **IAM** → **사용자 그룹** → **그룹 생성** (이름: `dev-group`)
4. 그룹에 `dev-ec2-vpc-policy` 연결 → `dev-user` 추가

### ③ 액세스 키 발급 (CLI용)

```bash
# AWS CLI 설치 후 자격증명 설정
aws configure

# 입력값
AWS Access Key ID: <발급받은 키>
AWS Secret Access Key: <발급받은 시크릿>
Default region name: ap-northeast-2
Default output format: json
```

> ⚠️ 액세스 키는 `.pem`과 마찬가지로 절대 GitHub에 올리지 않습니다.

### 학습한 주요 용어
- **IAM (Identity and Access Management)**: AWS 리소스에 대한 접근 권한을 관리하는 서비스입니다.
- **루트 계정**: AWS 계정 생성 시 만들어지는 최고 권한 계정입니다. 일상적인 작업에는 사용하지 않습니다.
- **최소권한 원칙**: 작업에 필요한 최소한의 권한만 부여하는 보안 원칙입니다.
- **IAM 정책**: 어떤 AWS 서비스에 어떤 행동을 허용·거부할지 JSON으로 정의한 규칙입니다.
- **액세스 키**: CLI나 SDK에서 AWS에 인증할 때 사용하는 키 쌍입니다. 유출 시 즉시 비활성화해야 합니다.


<br><br>

>## 5. VPC / Subnet / IGW / Route Table 구성

EC2 인스턴스를 외부에서 접속 가능하게 하려면 격리된 네트워크 환경을 직접 설계해야 합니다. VPC로 프라이빗 네트워크를 만들고, 인터넷 게이트웨이와 라우팅 테이블로 외부 통신 경로를 개통합니다.

### ① VPC 생성

1. AWS 콘솔 → **VPC** → **VPC 생성**
2. 설정값 입력

| 항목 | 값 |
|---|---|
| 이름 | `my-vpc` |
| IPv4 CIDR | `10.0.0.0/16` |
| 테넌시 | 기본값 |

### ② 퍼블릭 서브넷 생성

1. **VPC** → **서브넷** → **서브넷 생성**
2. 설정값 입력

| 항목 | 값 |
|---|---|
| VPC | `my-vpc` |
| 서브넷 이름 | `public-subnet` |
| 가용 영역 | `ap-northeast-2a` |
| IPv4 CIDR | `10.0.1.0/24` |

3. 생성 후 서브넷 선택 → **작업** → **퍼블릭 IPv4 주소 자동 할당 활성화**

### ③ 인터넷 게이트웨이(IGW) 생성 및 연결

```
VPC → 인터넷 게이트웨이 → 인터넷 게이트웨이 생성
  이름: my-igw → 생성

생성된 IGW 선택 → 작업 → VPC에 연결 → my-vpc 선택
```

### ④ 라우팅 테이블 설정

1. **VPC** → **라우팅 테이블** → **라우팅 테이블 생성**
   - 이름: `public-rt` / VPC: `my-vpc`
2. 생성된 라우팅 테이블 선택 → **라우팅** 탭 → **라우팅 편집**
3. 라우팅 추가

| 대상 | 타깃 |
|---|---|
| `0.0.0.0/0` | `my-igw` (인터넷 게이트웨이) |

4. **서브넷 연결** 탭 → **서브넷 연결 편집** → `public-subnet` 선택

### 학습한 주요 용어
- **VPC (Virtual Private Cloud)**: AWS 클라우드 안에 격리된 가상 네트워크 환경입니다. CIDR 블록으로 IP 주소 범위를 정의합니다.
- **서브넷**: VPC를 더 작은 IP 범위로 나눈 단위입니다. 퍼블릭/프라이빗으로 구분해 접근을 제어합니다.
- **IGW (Internet Gateway)**: VPC와 인터넷 사이의 연결 통로입니다. 없으면 외부 통신이 불가능합니다.
- **라우팅 테이블**: 네트워크 트래픽이 어디로 향할지 규칙을 정의하는 테이블입니다. `0.0.0.0/0`을 IGW로 향하게 설정해 인터넷을 개통합니다.
- **CIDR**: IP 주소 범위를 표기하는 방식입니다. `/16`은 65,536개, `/24`는 256개의 IP를 의미합니다.


<br><br>

>## 6. 보안 그룹 + EC2 생성 + SSH 접속

> 추후 작성 예정


<br><br>

>## 7. Nginx 설치 + /health 구성 + 외부 접속 검증

> 추후 작성 예정

**검증 방식: (B) `/health` 엔드포인트**

```
GET http://<퍼블릭IP>/health
```

- 응답: `200 OK` / `"OK"`
- 접속 정보: EC2 배포 완료 후 기재 예정


<br><br>

>## 8. 트러블슈팅 기록 + 다이어그램 작성

> 추후 작성 예정


<br><br>

>## 9. 리소스 정리 + 체크리스트 + 최종 push

> 추후 작성 예정
