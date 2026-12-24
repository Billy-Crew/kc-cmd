# KC Command 소개

**kc**는 PMR 서버의 프로세스와 서비스를 다루는 터미널 명령어 도구입니다. `kc [명령어] [인자]` 형식으로 실행하며, 서버 초기 설정부터 서비스 기동, 모니터링, 증적 조회와 재생까지 운영에 필요한 작업을 한 곳에서 처리합니다.

일상적인 서버 상태 확인과 프로세스·레이아웃·설정·채널 운영 모니터링은 통합 TUI 도구인 **`kc knav-cmd` (v2)** 를 기본으로 사용합니다(기존 초기 버전은 `kc knav-cmd0` 으로 보존). 증적 로그 조회·검색·재생은 전용 TUI 도구인 `kc knav-audit` 및 `kc knav-replay` 를 사용합니다.

이 사이트는 운영자가 자주 쓰는 명령어를 **명령어와 설명** 중심으로 정리한 사용 안내입니다.

## 실행 방법

```bash
# 이후에는 어느 위치에서나
kc [명령어] [인자]
```

- 인자는 `키:값` 형식(`date:20261109`)과 위치 인자(`kc ps pmr`)를 함께 씁니다.
- 프로세스를 지정할 때는 `[애플리케이션].[인스턴스]` 형식의 **프로세스 코드**(예: `pmr.p1`)를 씁니다.
- 프로세스 기동·종료처럼 되돌리기 어려운 명령은 확인 입력(`YES`)을 요구하며, `force`를 붙이면 확인 없이 실행합니다.

## 명령어의 종류

| 종류 | 설명 |
|---|---|
| 핵심 명령어 | 서버 설정, 서비스, 프로세스, 증적 조회처럼 항상 제공되는 명령어 (`init`, `service`, `ps`, `play` 등) |
| 시스템 명령어 | 서버 상태를 다루는 유틸리티. 사이트 설정에 의존하지 않음 (`u_clear_cache_and_memory` 등) |
| 사이트 명령어 | 서버의 환경 설정(`env.moon`, 레이아웃, 채널 사전)에 맞춰 동작하는 명령어 (`set-emit`, `check-pulse`, `all-services` 등) |

## 문서 구성

| 장 | 내용 |
|---|---|
| [명령어 한눈에 보기](02_명령어-한눈에-보기.md) | 이 문서가 다루는 명령어 전체 목록 |
| [초기 설정과 점검](03_초기-설정과-점검.md) | `init`, `compile`, `test`, `run-TEST` |
| [PMR 종합 진단 (`kc doctor`)](14_kc-doctor-진단.md) | `doctor` — 읽기 전용 환경·레이아웃·NIC·H/W·송출·IPC·채널 종합 진단 (`OK`/`WARN`/`FAIL`) |
| [송출 설정](04_송출-설정.md) | `set-emit` |
| [서비스 기동과 종료](05_서비스-기동과-종료.md) | `service`, `all-services`, `run`, `kill`, `lockclear` |
| [서비스 모니터링](06_서비스-모니터링.md) | `ps`, `stat`, `queue`, `check-pulse`, `u_diag_local_node`, `log`, `strace` |
| [증적 조회와 재생](07_증적-조회와-재생.md) | `audit-log`, `play`, `cli` |
| **knav 탐색기** — [kc knav-cmd 사용법](13_knav-cmd-설정-프로세스-네비게이터.md) | **기본 네비게이터** — 서버 대시보드·레이아웃/프로세스/설정/채널 탐색 (스크린샷 안내) |
| knav 탐색기 — [kc knav-audit 사용법](11_knav-audit-증적-탐색기.md) | `knav-audit` TUI — 증적 검색·던지기·북마크 (스크린샷 안내) |
| knav 탐색기 — [kc knav-replay 사용법](12_knav-replay-증적-재생기.md) | `knav-replay` TUI — 일괄재생·CSV/TXT/audit 추출 (스크린샷 안내) |
| knav 탐색기 — [kc knav-io 사용법](15_knav-io-실시간-채널-통계.md) | `knav-io` TUI — `boltlog` `STAT v2` SHM 읽기 전용 UDP 입수/송출 실시간 통계 |
| [운영 도구](08_운영-도구.md) | `u_switchover_emit`, 캐시·파일 정리, 설정 도구 |
| [증적을 TXT/CSV로 변환하기](09_증적-TXT-CSV-변환.md) | `kc play` 와 `cb_convert` 로 증적에서 원하는 전문만 변환하는 응용 활용 |
| [Airdy 샌드박스와 수속](10_Airdy_샌드박스와_수속.md) | AI-READY 프리뷰 브랜치의 수속 샌드박스 실행과 조회 명령 (`airdy`) |

!!! warning "작성 중"
    명령어와 설명을 먼저 정리한 초기 버전입니다. 옵션 상세와 출력 예시는 단계적으로 추가합니다.
