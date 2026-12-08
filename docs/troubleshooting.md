# 트러블슈팅 보고서

> 실습 중 발생한 오류를 아래 형식으로 기록합니다.

---

## [TS-001] 서울 리전 설정 오류

### 증상
- AWS 콘솔에서 서울 리전(ap-northeast-2)으로 이동하거나 VPC 관련 작업을 진행할 때 리전 제한 오류가 발생함.

### 가설
- AWS Organizations의 리전 제한 정책에 의해 서울 리전 사용이 제한되었을 가능성이 있음.
- AWS 콘솔의 리전 표시 설정에서 서울 리전이 제외되어 있을 가능성이 있음.

### 검증
- AWS Organizations에서 적용된 리전 제한 정책을 확인함.
- 정책의 허용 리전 목록에 서울 리전(ap-northeast-2)이 포함되어 있는 것을 확인함.
- AWS 콘솔의 리전 표시 설정에서 서울 리전이 추가되어 있는지 확인함.

### 조치
- AWS 콘솔의 리전 표시 설정에서 서울 리전을 추가함.
- 변경 사항을 저장한 후 리전 선택 메뉴에서 서울 리전을 선택함.

### 결과
- 서울 리전(ap-northeast-2)을 선택할 수 있었음.
- 서울 리전의 VPC 콘솔에 정상적으로 접근할 수 있음을 확인함.

### 재발방지
- AWS 실습 시작 전 작업 대상 리전이 서울(ap-northeast-2)로 설정되어 있는지 확인함.
- 리전 오류 발생 시 Organizations의 리전 제한 정책과 콘솔의 리전 표시 설정을 구분하여 점검함.

---

## [TS-002] SSH 접속 거부 — 키 파일 권한 오류

### 증상
- 다운로드한 `.pem` 키 파일로 EC2에 SSH 접속을 시도했을 때 아래 경고와 함께 접속이 거부됨.

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for 'assignment-key.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "assignment-key.pem": bad permissions
ec2-user@13.125.60.206: Permission denied (publickey).
```

### 가설
- AWS 콘솔에서 다운로드한 `.pem` 파일의 기본 권한이 `0644`(소유자 외 읽기 가능)로 설정되어 있음.
- SSH는 개인키 파일이 소유자 외에 읽기 가능하면 보안상 위험하다고 판단해 키 로드 자체를 거부함.

### 검증
- `ls -l assignment-key.pem` 명령으로 현재 파일 권한을 확인함.

```
-rw-r--r--@ 1 son1732321732  son1732321732  1678 12  8 14:57 assignment-key.pem
```

- 권한이 `0644`임을 확인 → SSH가 "too open"으로 판단해 키를 무시하는 것이 원인임.

### 조치
- `chmod 400` 명령으로 파일 권한을 소유자 읽기 전용(`-r--------`)으로 변경함.

```bash
chmod 400 assignment-key.pem
```

- 변경 후 권한 재확인.

```
-r--------@ 1 son1732321732  son1732321732  1678 12  8 14:57 assignment-key.pem
```

### 결과
- SSH 접속 성공. Amazon Linux 2023 로그인 화면과 `ec2-user` 프롬프트 진입 확인.

```
[ec2-user@ip-10-0-1-19 ~]$
```

### 재발방지
- `.pem` 파일을 다운로드한 직후 `chmod 400 <키파일>.pem`을 습관적으로 실행한다.
- 키 파일을 다른 디렉터리로 복사할 때도 권한이 초기화될 수 있으므로, 이동/복사 후 권한을 다시 확인한다.
- `.gitignore`에 `*.pem`을 등록해 실수로 GitHub에 올리지 않도록 한다.
