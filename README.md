# AWS 웹 서비스 인프라 구축 (Cloud Infra Mission)

#### 이 프로젝트는 AWS를 활용하여 VPC, EC2, 보안 그룹 등 웹 서비스 인프라를 직접 설계하고 구축하는 실습입니다.컴퓨팅, 네트워크, 스토리지, 보안 요소를 조합해 외부에서 접속 가능한 안정적인 서비스 환경을 완성합니다.

---

<br><br>

>## 1. 실행 환경

- Cloud Provider: Amazon Web Services (AWS)
- Region: 서울 (ap-northeast-2)
- Account: IAM 사용자 (루트 계정 미사용)
- Instance: t3.micro
- OS: Amazon Linux 2023
- Storage: EBS 8GiB
- Web Server: Nginx

<br><br>

>## 2. 사전 준비: AWS 계정 생성

### ① AWS 계정 생성
- [https://signin.aws.amazon.com/signup?request_type=register]접속 
- 이메일 주소를 사용하여 AWS 계정 가입 진행
- 루트 사용자(Root user) 계정 생성 및 로그인
- AWS Management Console 접속 확인
- Management Account 생성 확인<br>
  _ 계정 이름: NextBigThing-Team Management Account<br>
  _ 계정 ID: 584310482982

### ② AWS Organizations 설정
- [https://console.aws.amazon.com/organizations/]접속 
- 조직(Organization) 및 Management Account 확인
- 조직에 연결된 계정 확인 <br>
  _ 계정 이름: NextBigThing-Team Management Account<br>
  _ 계정 ID: 584310482982
- 프로젝트용 계정 확인<br>
  _ 계정 이름: Next Big Thing<br>
  _ 계정 ID: 793820266164
- Organizations의 Advanced features 활성화 완료

### ③ 프로젝트 계정 접속
- AWS Settings 접속
- 왼쪽 메뉴에서 프로젝트(Projects) 선택
- 프로젝트 목록에서 Next Big Thing 확인
- AWS Console – 클라우드 인프라 생성 및 관리 버튼 클릭
- AWS Management Console 접속 확인<br>
  _ 계정 이름: Next Big Thing<br>
  _ 계정 ID: 793820266164<br>
  _ 접근 역할: AccountFullAccessRole

### ③ 서울 리전 설정
- AWS 콘솔의 리전 표시 설정에서 서울 리전 추가
- 상단 리전 선택 메뉴에서 아시아 태평양(서울) 선택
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
- **Root 사용자**: AWS 계정의 소유자
- **IAM User**: AWS 계정을 사용하는 개별 사용자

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

>## 4. IAM 사용자 및 최소 권한 설정

과제 요구사항에 따라 IAM 사용자를 생성하고 EC2/VPC 구성에 필요한 작업 중심으로 권한을 제한하였다. AdministratorAccess는 부여하지 않았으며, 서울 리전(ap-northeast-2)에서 작업하도록 정책에 리전 조건을 설정하였다.

### ① IAM 사용자 생성

| 항목 | 설정 내용 |
|---|---|
| IAM 사용자 | cloud-mission-user |
| 콘솔 액세스 | 활성화 |
| MFA | 가상 MFA 디바이스 등록 |
| 사용자 그룹 | dev-group |

사용자 로그인 시 MFA 인증을 사용하도록 설정하였다.

![IAM 사용자 상세](images/iam01-user.png)

![IAM MFA 등록 확인](images/iam02-mfa.png)

### ② 최소 권한 정책 생성

| 항목 | 설정 내용 |
|---|---|
| 정책 이름 | mission-ec2-vpc-least-privilege |
| 정책 유형 | 고객 관리형 정책 |
| 허용 서비스 | EC2 |
| 리전 제한 | ap-northeast-2 |
| 권한 범위 | EC2 및 VPC 인프라 구성·관리 작업 |

정책에는 EC2 인스턴스 조회 및 생성·시작·중지·종료, VPC·서브넷·인터넷 게이트웨이·라우팅 테이블·보안 그룹 구성, 키 페어 관리 등에 필요한 작업을 포함하였다.

aws:RequestedRegion 조건을 사용하여 서울 리전에서만 작업하도록 제한하였다. S3, RDS 등 과제와 무관한 서비스 권한은 포함하지 않았다.

![IAM 정책 요약](images/iam03-policy-summary.png)

![IAM 정책 JSON 앞부분](images/iam04-policy-json-01.png)

![IAM 정책 JSON 뒷부분](images/iam05-policy-json-02.png)

### ③ 사용자 권한 연결 확인

cloud-mission-user 사용자에게 다음 정책이 연결된 것을 확인하였다.

| 정책 | 연결 방식 |
|---|---|
| IAMUserChangePassword | 사용자에게 직접 연결 |
| mission-ec2-vpc-least-privilege | 사용자에게 직접 연결 및 dev-group을 통한 연결 |

![IAM 사용자 권한 확인](images/iam06-user-permissions.png.png)

### ④ 사용자 그룹 확인

cloud-mission-user가 dev-group에 소속되어 있으며, 해당 그룹에 mission-ec2-vpc-least-privilege 정책이 연결된 것을 확인하였다.

![IAM 사용자 그룹 확인](images/iam07-user-group.png.png)

### ⑤ IAM 설정 결과

- IAM 사용자 cloud-mission-user 생성 완료
- 콘솔 로그인 활성화 및 MFA 등록 완료
- 고객 관리형 최소 권한 정책 생성 완료
- 서울 리전(ap-northeast-2) 조건 적용
- 사용자 및 그룹에 정책 연결 확인
- AdministratorAccess 미부여
- S3(Simple Storage Service), RDS(Relational Database Service) 등 과제와 무관한 서비스 권한 제외

### 학습한 주요 용어
- **IAM (Identity and Access Management)**: AWS 리소스에 대한 접근 권한을 관리하는 서비스입니다.
- **최소권한 원칙**: 작업에 필요한 최소한의 권한만 부여하는 보안 원칙입니다.
- **고객 관리형 정책**: AWS에서 제공하는 관리형 정책과 달리, 직접 작성하여 세밀하게 제어하는 정책입니다.
- **IAM 사용자 그룹**: 여러 사용자에게 동일한 정책을 일괄 적용하기 위한 그룹입니다.
- **EC2**(Elastic Compute Cloud): AWS에서 가상 서버를 생성하고 관리하는 서비스
- **AdministratorAccess** = 관리자 전체 접근 권한


<br><br>

>## 5. VPC / Subnet / IGW / Route Table 구성

EC2 인스턴스를 외부에서 접속 가능하게 하려면 격리된 네트워크 환경을 직접 설계해야 합니다. VPC로 프라이빗 네트워크를 만들고, 인터넷 게이트웨이와 라우팅 테이블로 외부 통신 경로를 개통합니다.<br>
**땅(VPC) → 구획(Subnet) → 도로 연결(IGW, Route Table) → 경비실 규칙(SG) → 건물(EC2) → 입주(Nginx) → 방문 확인 → 철거(정리)**

### ① VPC 생성

- AWS 콘솔 → **VPC** → **VPC 생성**
- 설정값 입력

| 항목 | 값 |
|---|---|
| 이름 | assignment-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| 테넌시 | 기본값 |

![VPC 생성 완료](images/01-vpc-created.png)

### ② 퍼블릭 서브넷 (인터넷 통신 가능)
- VPC 내부에 EC2를 배치하고 외부 인터넷 접속을 지원하기 위해 퍼블릭 서브넷을 생성하였다.
- VPC: assignment-vpc
- 서브넷 이름: assignment-public-subnet
- 가용 영역: ap-northeast-2a
- IPv4 CIDR: 10.0.1.0/24
- EC2 배치 및 외부 HTTP 접속에 사용
- 퍼블릭 IPv4 주소 자동 할당 활성화

![서브넷 생성 완료](images/02-subnet-created.png)

### ③ 인터넷 게이트웨이(IGW) 생성 및 연결
- VPC → 인터넷 게이트웨이 → Internet Gateway 생성: assignment-igw
- 생성된 IGW 선택 → 작업 → 생성된 Internet Gateway를 assignment-vpc에 연결
- 연결 상태 Attached 확인
- 연결된 VPC ID 확인: vpc-0b46e0b14f21152a6

![IGW VPC 연결 완료](images/03-internet-gateway-attached.png)

### ④ 라우팅 테이블 설정

- **VPC** → **라우팅 테이블** → **라우팅 테이블 생성**<dr>
   - 이름: assignment-rt / VPC: assignment-vpc
- 생성된 라우팅 테이블 선택 → **라우팅** 탭 → **라우팅 편집**
- 라우팅 추가 (최종 라우팅 테이블 항목)

| 목적지(Destination) | 대상(Target) | 의미 |
|---|---|---|
| 10.0.0.0/16 | local | VPC 내부 통신 (서브넷 간 통신) |
| 0.0.0.0/0 | IGW | 인터넷 통신 (외부로 나가는 기본 경로) |

- **서브넷 연결** 탭 → **서브넷 연결 편집** → assignment-public-subnet 선택

> **서브넷 연결 (Route Table Association)**
라우팅 테이블과 서브넷을 연결하여, 해당 서브넷의 네트워크 트래픽이 지정된 라우팅 규칙을 따르도록 설정한다.<dr>  
   - assignment-rt를 assignment-public-subnet에 연결한다.
   - Public Subnet에 0.0.0.0/0 → Internet Gateway 경로를 적용하여 인터넷 통신이 가능하도록 한다.
   - 10.0.0.0/16 → local 경로를 통해 VPC 내부 통신을 지원한다.
   - Private Subnet은 Internet Gateway로 직접 향하는 경로를 설정하지 않는다. 외부 인터넷으로 나가는 통신이 필요한 경우 일반적으로 NAT Gateway를 사용한다.

![라우팅 테이블 설정 완료](images/04-assignment-route-table.png)

![퍼블릭 서브넷 연결 완료](images/05-assignment-public-subnet.png)

### 학습한 주요 용어
- **VPC(Virtual Private Cloud)**: AWS 클라우드 안에 격리된 가상 네트워크 환경입니다. CIDR 블록으로 IP 주소 범위를 정의합니다.
- **서브넷**: VPC를 더 작은 IP 범위로 나눈 단위입니다. 퍼블릭/프라이빗으로 구분해 접근을 제어합니다.
- **IGW (Internet Gateway)**: VPC와 인터넷 사이의 연결 통로입니다. 없으면 외부 통신이 불가능합니다.
- **라우팅 테이블**: 네트워크 트래픽이 어디로 향할지 규칙을 정의하는 테이블입니다. 0.0.0.0/0을 IGW로 향하게 설정해 인터넷을 개통합니다.
- **CIDR(Classless Inter-Domain Routing)**: IP 주소의 네트워크 범위를 표현하는 표기 방식입니다. /16은 총 65,536개, /24는 총 256개의 IPv4 주소를 의미합니다. AWS에서는 CIDR을 사용하여 VPC와 Subnet의 IP 주소 범위를 지정합니다.
- **EC2(Elastic Compute Cloud)**:	AWS에서 가상 서버를 생성하고 관리하는 서비스


<br><br>

>## 6. EC2 생성 + 보안 그룹 + SSH 접속

### ① EC2 인스턴스 생성

- 인스턴스 이름: assignment-ec2
- 리전: 서울 (ap-northeast-2)
- AMI: Amazon Linux 2023
- 인스턴스 유형: t3.micro
- 스토리지: EBS 8 GiB
- VPC: assignment-vpc
- 서브넷: assignment-public-subnet

![EC2 인스턴스 실행 완료](images/06-ec2-instance-launched.png)

### ② 보안 그룹 설정

보안 그룹 이름: **assignment-sg**

| 유형 | 프로토콜 | 포트 | 소스 |
|---|---|---:|---|
| SSH | TCP | 22 | 관리자 IP만 허용 (예: 121.135.181.44/32) |
| HTTP | TCP | 80 | Anywhere (0.0.0.0/0, 모든 IP 허용) |

SSH 접속은 관리자 IP만 허용하고, 웹 서비스 접속을 위해 HTTP 80번 포트를 외부에 개방했습니다.

### ③ SSH(Secure Shell) 접속

Mac 터미널에서 키 파일의 권한을 설정한 후 EC2에 접속했습니다.

```bash
chmod 400 assignment-key.pem
ssh -i assignment-key.pem ec2-user@13.125.60.206
```

접속 후 Amazon Linux 2023 로그인 화면과 ec2-user 프롬프트를 확인했습니다.

![EC2 SSH 접속 성공](images/07-ec2-ssh-connected.png)

### 학습한 주요 용어
- **보안 그룹**: EC2 인스턴스의 인바운드/아웃바운드 트래픽을 제어하는 가상 방화벽입니다.
- **키 페어**: EC2 인스턴스에 SSH 접속하기 위한 공개키/개인키 쌍입니다. .pem 파일은 외부에 절대 노출하지 않습니다.
- **퍼블릭 IP**: 인터넷에서 EC2 인스턴스에 접근할 수 있는 IP 주소입니다. 인스턴스를 중지하면 변경됩니다.

<br><br>

>## 7. Nginx 설치 및 외부 접속 검증

### ① Nginx 설치

```bash
sudo dnf install nginx -y
nginx -v
```

설치된 Nginx 버전: 1.30.8

![Nginx 설치 완료](images/08-nginx-installed.%20png.png)

### ② Nginx 실행 및 자동 시작 설정

```bash
sudo systemctl start nginx
sudo systemctl status nginx
sudo systemctl enable nginx
```

서비스 상태가 active (running)인지 확인하고, 서버 재시작 후에도 자동으로 실행되도록 설정했습니다.

![Nginx 실행 중](images/09-nginx-running.png)

### ③ 로컬 접속 확인

```bash
curl http://localhost
```

Nginx 기본 환영 페이지 HTML 응답을 확인했습니다.

![로컬 HTTP 응답 확인](images/10-nginx-http-200.png)

### ④ 외부 접속 확인 — 인바운드 통신 (검증 방식 A)

**검증 방식: (A) 브라우저에서 http://<퍼블릭IP> 접속**

| 항목 | 내용 |
|---|---|
| EC2 공인 IP | 13.125.60.206 |
| 접속 주소 | http://13.125.60.206 |
| 확인 결과 | 브라우저에서 Nginx 기본 환영 페이지(Welcome to nginx!) 정상 표시 |
| 확인 의미 | 외부 인터넷에서 EC2의 HTTP 서비스(TCP 80)에 접근 가능함을 확인 |

![외부 접속 검증 완료](images/11-nginx-external-test.png)

### ⑤ 아웃바운드 통신 확인

Public Subnet에 배치한 EC2 인스턴스의 외부 인터넷 아웃바운드 통신을 확인하였다.

| 항목 | 내용 |
|---|---|
| 확인 명령어 | curl -I https://example.com |
| 확인 목적 | EC2에서 외부 인터넷으로 HTTPS 통신이 가능한지 검증 |
| 확인 결과 | 해당 명령어의 실행 결과를 별도로 확보하지 못함 |

> ⚠️ 외부 브라우저에서 Nginx 페이지에 접속한 것은 인바운드 통신 확인이며, 아웃바운드 통신 성공의 증거로 대체할 수 없다. Nginx 패키지 설치(sudo dnf install nginx -y) 과정에서 EC2가 외부 dnf 저장소에 접근한 것이 아웃바운드 통신의 간접 증거이나, curl -I https://example.com 실행 결과 스크린샷은 별도로 확보하지 못하였다.

**EC2 통신 확인 (내부·인바운드·아웃바운드)**

![EC2 통신 확인](images/13-nginx-net-check.png)

**Overall Workflow**

![전체 작업 순서](images/12-nginx-Overall%20Workflow.png)

### 학습한 주요 용어
- **sudo**: '관리자 권한'으로 실행하겠다는 뜻입니다. 프로그램 설치처럼 시스템을 변경하는 작업에 꼭 필요합니다.
- **dnf**: 프로그램을 설치, 업데이트, 삭제하는 '패키지 매니저' 도구입니다.
- **-y**: 설치 과정에서 나오는 확인 질문에 모두 자동으로 'Yes'라고 답해서 설치를 중단 없이 완료하게 해줍니다.
- **Nginx**: 고성능 웹 서버 소프트웨어입니다. 정적 파일 서빙 및 리버스 프록시로 주로 사용됩니다.
- **systemctl**: Linux 서비스를 시작·중지·활성화하는 명령어입니다. enable은 부팅 시 자동 시작을 의미합니다.


<br><br>

>## 8. 트러블슈팅 기록 + 다이어그램 작성

트러블슈팅 보고서: [docs/troubleshooting.md](docs/troubleshooting.md)

| 케이스 | 제목 | 원인 |
|---|---|---|
| TS-001 | 서울 리전 설정 오류 | AWS 콘솔 리전 표시 설정에서 서울 리전 미추가 |
| TS-002 | SSH 접속 거부 — 키 파일 권한 오류 | .pem 파일 권한이 0644로 너무 열려 있어 SSH가 키 로드 거부 |

### 아키텍처 다이어그램

**AWS 웹 서비스 인프라 아키텍처 다이어그램 (네트워크 구성 및 통신 흐름)**

![아키텍처 다이어그램](docs/architecture.png)

### 통신 흐름 요약 (순서)

| 번호 | 흐름 | 경로 |
|---|---|---|
| ① | 인바운드 요청 (외부 → 내부) | 외부 사용자 → IGW → VPC 라우팅 경로(Route Table) → EC2 Public IP/Private IP 매핑 → Security Group 검사 → EC2(Nginx), TCP 80
| ② | 응답 (내부 → 외부) | EC2(Nginx) → Route Table (0.0.0.0/0 → IGW) → IGW → 외부 사용자 (Welcome 페이지 제공), HTTP TCP 80 |
| ③ | 아웃바운드 (내부 → 외부) | EC2 → Route Table (0.0.0.0/0 → IGW) → IGW → 외부 인터넷 (OS 업데이트, 패키지 다운로드, 외부 API 호출 등) |
| ④ | 내부 통신 (VPC 내부) | EC2 ← 내부 리소스, Route Table (10.0.0.0/16 → local), 서브넷 간 통신, 인터넷 미사용 |


<br><br>

>## 9. 리소스 정리 및 과금 방지 (Cleanup)

실습 종료 후 과금이 발생하지 않도록 이번 과제에서 생성한 AWS 리소스를 확인하고 종료 또는 삭제하였다.

리소스 정리 체크리스트: [docs/cleanup-checklist.md](docs/cleanup-checklist.md)

### ① 리소스 정리 결과

| 항목 | 리소스명 / 내용 | 최종 상태 |
|---|---|---|
| EC2 인스턴스 | assignment-ec2 (t3.micro) | 종료됨 (terminated) |
| EBS 볼륨 | 8 GiB | 삭제 완료 |
| Elastic IP | 미할당 | 해당 없음 (N/A) |
| Internet Gateway | assignment-igw | 삭제 완료 |
| 서브넷 | assignment-public-subnet | 삭제 완료 |
| 라우팅 테이블 | assignment-rt | 삭제 완료 |
| 보안 그룹 | assignment-sg | 삭제 완료 |
| VPC | assignment-vpc | 삭제 완료 |
| 키 페어 | assignment-key | 삭제 완료 |

**EC2 인스턴스 종료 확인**

![EC2 종료됨](images/cln01-ec2-terminated.png)

**EBS 볼륨 삭제 확인**

![EBS 볼륨 삭제](images/cln09-ebs-volume-deleted.png)

**Elastic IP 미할당 확인**

![Elastic IP 없음](images/cln10-elastic-ip-none.png)

**Internet Gateway 분리 및 삭제**

![IGW 삭제](images/cln02-igw-detached.png)

**서브넷 삭제**

![서브넷 삭제](images/cln03-subnet-deleted.png)

**라우팅 테이블 삭제**

![라우팅 테이블 삭제](images/cln04-route-table-deleted.png)

**보안 그룹 삭제**

![보안 그룹 삭제](images/cln05-security-group-deleted.png)

**VPC 삭제**

![VPC 삭제](images/cln06-vpc-deleted.png)

**키 페어 삭제**

![키 페어 삭제](images/cln07-key-pair-deleted.png)

### ② 정리 확인 사항

- EC2 인스턴스 assignment-ec2가 종료(terminated)된 것을 확인하였다.
- EBS 볼륨 목록에서 해당 리전의 볼륨이 남아 있지 않은 것을 확인하였다.
- Internet Gateway를 VPC에서 분리한 후 삭제하였다.
- 과제에서 생성한 서브넷과 사용자 지정 라우팅 테이블을 삭제하였다.
- 과제용 보안 그룹을 삭제하였다.
- assignment-vpc 삭제를 확인하였다.
- SSH 접속에 사용한 AWS 키 페어 assignment-key를 삭제하였다.
- AWS 계정, Organizations, IAM 로그인 사용자 및 MFA 설정은 유지하였다.

### ③ 청구서 및 비용 확인

AWS Billing의 2026년 12월 예상 청구서를 확인하였다.

- 예상 총계: USD 0.00
- 서울 리전의 EC2 및 EBS 사용 내역이 표시되었으며, AWS Free Tier 크레딧 항목도 확인하였다.
- 청구 데이터는 갱신 시점에 따라 변경될 수 있으므로, 리소스 정리 후에도 Billing을 다시 확인할 필요가 있다.

![청구서 USD 0.00 확인](images/cln08-billing-estimated-zero.png)

※ 청구서의 예상 총계 USD 0.00은 확인 당시 표시된 값이며, 모든 리소스의 삭제와 향후 추가 과금이 없음을 단독으로 증명하는 것은 아니다.

### ④ 최종 GitHub 반영

모든 문서와 증빙 자료를 확인한 뒤 최종 변경 사항을 GitHub에 반영합니다.

```bash
git status
git add README.md docs/ images/
git commit -m "docs: finalize cloud infrastructure mission"
git push
```

### ⑤ 최종 확인

과제용 주요 인프라 리소스의 종료 및 삭제를 진행하였다. Elastic IP는 목록 확인 후 삭제 대상이 없음을 확인하였다. 과제에서 사용하지 않은 AWS 계정 및 기본 리소스는 삭제하지 않았다.

- [x] EC2 인스턴스 terminated 상태 확인
- [x] EBS 볼륨 삭제 완료
- [x] Elastic IP 미할당 확인 (N/A)
- [x] Internet Gateway, Subnet, Route Table, Security Group, VPC 삭제 확인
- [x] 키 페어 삭제 완료
- [x] Billing Dashboard USD 0.00 확인
- [x] GitHub 최종 push 완료


>Billing에서 예상치 못한 비용이 발생하면 먼저 Bills와 Cost Explorer를 통해 어떤 서비스와 리전에서 비용이 발생했는지 확인하겠습니다.

>EC2 한 대에 트래픽이 집중되는 것이 병목입니다.(CPU와 메모리 사용량이 증가, 응답 속도가 느려짐, 웹서비스 전체가 중단) ALB (로드 밸런서)<dr>
Target Group: 요청을 전달할 EC2 서버들의 목록<dr>
Health Check: 서버가 정상적으로 응답하는지 검사하는 기능

>권한 부족 문제( 오류 메시지 확인, 어떤 권한이 필요한지 확인, IAM 정책 확인, 필요한 권한만 추가)

>- Security Group: 누가 네트워크를 통해 서버에 접속할 수 있는가?
 - IAM: 누가 AWS 서비스를 사용하고 어떤 작업을 할 수 있는가?