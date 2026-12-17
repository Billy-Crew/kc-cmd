# kc knav-cmd — 설정·프로세스 네비게이터

`kc knav-cmd`는 PMR 운영 환경의 **홈 대시보드**와 **4대 탐색 화면(Layouts · Processes · Config · Channels)** 을 통합 제공하는 터미널 UI(TUI) 도구입니다.  
실시간 시스템·네트워크·큐·디스크 추이 확인부터 프로세스 상태 점검, 레이아웃/설정 계층 탐색, 채널 딕셔너리 조회까지 단일 화면에서 수행할 수 있습니다.

> 기존 구버전 트리 뷰가 필요할 때는 레거시 명령인 `kc knav-cmd0`를 사용할 수 있습니다.

---

## 1. HOME 대시보드

`kc knav-cmd`를 실행하면 **4패널 HOME 대시보드**가 가장 먼저 표시됩니다.

![knav-cmd 홈 대시보드](assets/knav-cmd/home.png)

### 패널 구성

| 영역 | 주요 표시 항목 |
|---|---|
| **PMR 상태 · 시계** | 상단 `EMIT(PMR) ON/OFF` 대형 상태 블록, 한국 표준시(`Asia/Seoul`) 대형 블록 시계 및 `NYSE` / `CME` 시각 |
| **시스템 리소스 (Area Chart)** | `CPU` / `MEM`, `NIC IN` / `NIC OUT`, `MQ` / `DISK`를 **2패널 쌍(2-Panel Pair)** Area Chart로 표시 (실행 시 빈 버퍼에서 0.5초 간격으로 실시간 누적) |
| **코어별 CPU · 프로세스 요약** | 코어별 CPU 사용률 바(`c00..c15`), PMR 프로세스 실행/누락 요약 및 **Top Processes** CPU·메모리 상위 목록 |
| **세부설정 메뉴** | `1. Layouts`, `2. Processes`, `3. Config`, `4. Channels` 진입 메뉴 (방향키/숫자키 선택 후 `Enter`) |

---

## 2. 4대 세부 화면

HOME의 `[세부설정]`에서 항목을 선택하거나 숫자 단축키(`1`–`4`)로 각 화면에 바로 진입합니다.

### 1) Layouts — 3패인 Master-Slave 레이아웃 탐색 (`1`)

![knav-cmd Layouts 화면](assets/knav-cmd/layouts.png)

- 좌측 `[Layouts]`, 중앙 `[Apps & recv2r]`, 우측 `[Config / Actions]`의 **3패인 Master-Slave** 구조로 레이아웃 구성과 연결된 앱·규칙·액션을 한눈에 확인합니다.
- 좌우 방향키(`←` / `→`) 또는 `Tab`으로 포커스 패인을 전환하며 계층을 따라 탐색합니다.

### 2) Processes — 서비스 그룹별 프로세스 상태 (`2`)

![knav-cmd Processes 화면](assets/knav-cmd/processes.png)

- `APP.INST`, `STATE`, `PID`, `CPU%`, `MEM`, `QUEUE`, `CMD` 컬럼으로 프로세스 상태를 표시합니다.
- 기본 진입 시 서비스 그룹(`capo`, `kas`, `pmr`, `recv2r` 등)이 **접힌 상태(`[▶]`)** 로 표시되며 `total / running / missed` 요약을 제공합니다. `Enter` 또는 `→`로 그룹을 펼치고(`▼`), `CMD` 컬럼에서 실행 명령과 `yES-XXXX` 등 인스턴스 식별 정보를 확인할 수 있습니다.

### 3) Config — 설정 파일 카테고리 및 상세 (`3`)

![knav-cmd Config 화면](assets/knav-cmd/config.png)

- `actions`, `rules`, `specifications`, `spec_components`, `fn_process`, `app (JSON Procedures)`, `service (App Configs)` 등 **7개 설정 카테고리**와 우측 `[Detail]` 미리보기를 제공합니다.
- 주요 설정 항목의 소스 파일 경로와 정의 내용을 터미널 내에서 즉시 열람할 수 있습니다.

### 4) Channels — 채널 사용 현황 및 딕셔너리 (`4`)

![knav-cmd Channels 화면](assets/knav-cmd/channels.png)

- 상단 `[USED]` / `[ALL]` 탭으로 **현재 레이아웃에서 사용 중인 채널**과 **전체 채널 딕셔너리**를 전환할 수 있습니다 (`[` / `]` 키).
- 상태 이상 채널은 강조 색상(Yellow / Red)으로 구분되며, 우측 `[Channel Detail]`에서 `dict_channels.moon` 정의 발췌를 바로 확인합니다.

---

## 3. 공통 키 조작

| 키 | 동작 |
|---|---|
| `↑` / `↓` | 목록 항목 이동 |
| `←` / `→` / `Tab` | 패인 전환 · 그룹 펼침/접기 |
| `Enter` | 선택 항목 진입 · 상세 보기 |
| `1` – `4` | `Layouts` / `Processes` / `Config` / `Channels` 바로 가기 |
| `[` / `]` | `Channels` 화면 `[USED]` / `[ALL]` 탭 전환 |
| `ESC` / `q` | 이전 화면(HOME)으로 복귀 (단독 `ESC` 50ms 이내 인식), HOME에서는 종료 |
| `F1` / `?` | 도움말 오버레이 열기/닫기 |

---

## 4. 주의 및 참고

- `kc knav-cmd`는 **조회·모니터링 전용** TUI입니다. 프로세스 시작/중지/재시작이나 설정 변경은 각각 `kc start` / `kc stop` / `kc restart` 또는 `kc set` 명령을 사용하세요.
- HOME 대시보드의 리소스 시계열은 메모리 내 링 버퍼만 사용하므로 별도 디스크 파일을 남기지 않습니다.
