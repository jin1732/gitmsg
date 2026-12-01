# AWS 웹 서비스 인프라 구축 (Cloud Infra Mission)

"일단 서버에 올렸는데 외부에서 안 들어와요." 포트를 막아놓으셨습니까, 보안 그룹이 없는 겁니까. 클라우드는 그냥 빠른 컴퓨터가 아니라 네트워크, 보안, IAM이 묶인 환경입니다. 열린 포트 하나로 서버가 털리는 게 현실입니다. VPC로 격리된 네트워크를 직접 설계하고, 최소권한 원칙까지 적용한 서비스 환경을 완성합니다.

이번 미션에서는 웹 서비스 인프라를 직접 구축하며 컴퓨팅, 네트워크, 스토리지, 보안 요소를 조합해 안정적인 서비스 환경을 설계 및 구현합니다. VPC로 격리된 네트워크를 구성하고, 가상 서버에 애플리케이션을 배포해 외부에서 접속 가능한 웹 서비스를 완성합니다.



## 1. 실행 환경

- Cloud Provider: Amazon Web Services (AWS)
- Region: 서울 (ap-northeast-2)
- Account: IAM 사용자 (루트 계정 미사용)
- Instance: t2.micro (프리 티어)
- OS: Ubuntu LTS
- Storage: EBS 8GiB
- Web Server: Nginx



## 2. 로컬 폴더 + Git/GitHub 세팅

모든 결과물을 처음부터 버전 관리하기 위해 로컬 폴더 구조를 잡고 Git 저장소를 초기화합니다. 단계별로 커밋을 남겨 과제 진행 흔적을 GitHub에 기록합니다.

① 프로젝트 폴더 구조

제출 결과물 경로를 미리 잡아두어 단계가 진행될수록 채워나가는 구조로 설계했습니다.

```
aws-cloud-infra/
├── docs/
│   ├── architecture.png        # VPC · Subnet · IGW · EC2 · SG 아키텍처 다이어그램
│   ├── troubleshooting.md      # 트러블슈팅 보고서
│   └── cleanup-checklist.md    # 리소스 정리 체크리스트
├── screenshots/                # 외부 접속 검증 스크린샷
├── .gitignore
└── README.md
```

② Git 초기화 및 GitHub 연결

```bash
git init
git branch -m main
git add .
git commit -m "chore: 1단계 - 프로젝트 초기 세팅"

git remote add origin https://github.com/<본인ID>/aws-cloud-infra.git
git push -u origin main
```

③ .gitignore 설정

키페어(.pem)와 macOS 시스템 파일은 Git 추적에서 제외합니다.

```
.DS_Store
*.pem
*.key
```

학습한 주요 용어
- **Git**: 소스 코드의 변경 이력을 관리하는 버전 관리 시스템입니다. 언제, 누가, 무엇을 바꿨는지 추적할 수 있습니다.
- **GitHub**: Git 저장소를 원격으로 호스팅하는 플랫폼입니다. 협업과 결과물 제출에 활용합니다.
- **Branch(main)**: 작업의 흐름을 분기하는 단위입니다. 기본 브랜치를 `master` 대신 `main`으로 사용합니다.
- **.gitignore**: Git이 추적하지 않을 파일 목록을 정의하는 파일입니다. 키페어처럼 외부에 노출되면 안 되는 파일을 제외합니다.



## 3. 2단계: IAM 사용자 생성 + 최소권한 정책

> 추후 작성 예정



## 4. 3단계: VPC / Subnet / IGW / Route Table 구성

> 추후 작성 예정



## 5. 4단계: 보안 그룹 + EC2 생성 + SSH 접속

> 추후 작성 예정



## 6. 5단계: Nginx 설치 + /health 구성 + 외부 접속 검증

> 추후 작성 예정

**검증 방식: (B) `/health` 엔드포인트**

```
GET http://<퍼블릭IP>/health
```

- 응답: `200 OK` / `"OK"`
- 접속 정보: EC2 배포 완료 후 기재 예정



## 7. 6단계: 트러블슈팅 기록 + 다이어그램 작성

> 추후 작성 예정



## 8. 7단계: 리소스 정리 + 체크리스트 + 최종 push

> 추후 작성 예정
