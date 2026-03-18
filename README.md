# LedSol Backend Server

LedSol 온도 조절 인두기 설정 및 모니터링을 위한 백엔드 서버입니다.
웹 브라우저에서 실시간 디바이스 제어, 데이터 수집, 알림 기능을 제공합니다.

---

## 시스템 요구사항

| 항목               | 내용                                        |
| ------------------ | ------------------------------------------- |
| **OS**       | Windows 10 / 11 (x64)                       |
| **권한**     | 관리자 권한 (설치 시)                       |
| **네트워크** | 설정 포트 인바운드 허용 (설치 시 자동 등록) |

---

## 다운로드 및 설치

### 1. 설치 파일 다운로드

최신 버전의 `LedSol-Setup.exe`를 [Releases](../../releases/latest) 페이지에서 다운로드합니다.

### 2. 설치 실행

`LedSol-Setup.exe`를 **관리자 권한으로 실행**합니다.

### 3. 설치 옵션 설정

설치 중 아래 항목을 설정합니다.

**서버 설정**

- **포트 번호**: 웹 UI 및 API 접속 포트 (기본값: `8080`)

**실행 방식 선택**

| 방식                  | 설명                                                             |
| --------------------- | ---------------------------------------------------------------- |
| **콘솔 실행**   | `start.bat` 더블클릭으로 수동 실행. 콘솔 창을 닫으면 서버 종료 |
| **서비스 실행** | Windows 부팅 시 자동 시작.`nssm.exe` 동봉 시 자동 등록         |

### 4. 설치 경로

```
C:\Program Files\exso\LedSol\
├── ledsol_x64.exe       # 서버 실행 파일
├── start.bat            # 서버 시작
├── start_no_web.bat     # API만 실행 (웹 UI 제외)
├── start_auth.bat       # 인증 활성화 실행
├── stop.bat             # 서버 중지 (서비스 모드)
├── exsdk\               # SDK 플러그인
├── static\              # 웹 UI
├── ai-bridge\           # AI 연동 브릿지
├── data\                # DB 파일 (첫 실행 시 자동 생성)
│   ├── ledsol_data.db
│   ├── ledsol_auth.db
│   └── ledsol_recipe.db
├── projects\            # 프로젝트 데이터
├── system\              # 시스템 DLL
└── logs\                # 로그 파일
```

---

## 서버 시작

**콘솔 모드**

```
시작 메뉴 → LedSol → "LedSol 서버 시작"
또는
C:\Program Files\exso\LedSol\start.bat 더블클릭
```

**서비스 모드**

```
시작 메뉴 → LedSol → "서비스 시작"
또는
sc start LedSolServer
```

---

## 웹 UI 접속

서버 시작 후 브라우저에서 접속합니다.

```
http://localhost:8080
```

> 포트를 변경한 경우 해당 포트 번호로 접속하세요.

---

## 제거

**제어판** → **프로그램 추가/제거** → **LedSol Backend Server** → **제거**

> 제거 시 데이터(DB, 프로젝트 파일) 보존 여부를 선택할 수 있습니다.

---

## 서비스 모드 — NSSM 안내

서비스 모드 선택 시 **NSSM**(Non-Sucking Service Manager)을 사용합니다.
설치 폴더에 `nssm.exe`를 포함하면 설치 중 자동으로 서비스를 등록합니다.

- NSSM 다운로드: https://nssm.cc/download
- `nssm.exe` (64비트)를 `server\` 폴더에 추가 후 재빌드하거나 설치 경로에 수동 복사

---

## 버전 이력

### v1.4.0 (2026-03-19)

- DB 파일 첫 실행 시 자동 생성 (설치 시 template DB 제거)
- `ledsol_recipe.db` 경로를 `data/` 폴더로 통일 (`--recipe-db-path` 인자 추가)
- AI 브릿지 연동 추가 (`ai-bridge\`)
- 인증 모드 배치 파일 추가 (`start_auth.bat`, `start_auth_no_web.bat`)

### v1.0.0 (2026-03-08)

- 최초 릴리즈
- SQLite 기반 데이터 저장
- 콘솔 / Windows 서비스 실행 방식 선택
- NSSM 서비스 자동 등록
- 방화벽 인바운드 규칙 자동 추가

---

## 라이선스

Copyright © 2026 Exso Co., Ltd. All rights reserved.
