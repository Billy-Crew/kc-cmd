# KC Command 사용 안내

kc 는 PMR 서버의 설정, 서비스, 프로세스, 증적 로그를 다루는 터미널 명령 도구입니다.

## 기본 규칙

```bash
kc [명령어] [인자]
```

- 인자는 `키:값` 형식(`date:20261109`)과 위치 인자(`kc ps pmr`)를 함께 씁니다.
- 프로세스는 `[애플리케이션].[인스턴스]` 형식(예: `pmr.p1`)으로 지정합니다.
- 기동·종료처럼 되돌리기 어려운 작업은 확인 입력(`YES`)을 요구하며, `force`를 붙이면 확인 없이 실행합니다.

## 명령 분류

| 종류 | 설명 |
|---|---|
| 핵심 명령어 | 설정, 서비스, 프로세스, 증적 조회 등 기본 제공 (`init`, `service`, `ps`, `play` 등) |
| 시스템 명령어 | 사이트 설정과 무관한 유틸리티 (`u_clear_cache_and_memory` 등) |
| 사이트 명령어 | `env.moon`, 레이아웃, 채널 사전에 맞춰 동작 (`set-emit`, `check-pulse`, `all-services` 등) |

## 문서 목록

| 장 | 내용 |
|---|---|
| [명령어 한눈에 보기](02_명령어-한눈에-보기.md) | 다루는 명령어 전체 목록 |
| [초기 설정과 점검](03_초기-설정과-점검.md) | `init`, `compile`, `test`, `run-TEST` |
| [PMR 종합 진단 (`kc doctor`)](14_kc-doctor-진단.md) | `doctor` — 읽기 전용 환경·레이아웃·NIC·H/W·송출·IPC·채널 진단 |
| [송출 설정](04_송출-설정.md) | `set-emit` |
| [서비스 기동과 종료](05_서비스-기동과-종료.md) | `service`, `all-services`, `run`, `kill`, `lockclear` |
| [서비스 모니터링](06_서비스-모니터링.md) | `ps`, `stat`, `queue`, `check-pulse`, `u_diag_local_node`, `log`, `strace` |
| [증적 조회와 재생](07_증적-조회와-재생.md) | `audit-log`, `play`, `cli` |
| [kc knav-cmd 사용법](13_knav-cmd-설정-프로세스-네비게이터.md) | 기본 네비게이터 — 홈 대시보드, 레이아웃·프로세스·설정·채널 |
| [kc knav-audit 사용법](11_knav-audit-증적-탐색기.md) | 증적 검색·전송(Throw)·북마크 |
| [kc knav-replay 사용법](12_knav-replay-증적-재생기.md) | 증적 일괄재생·CSV/TXT/audit 추출 |
| [kc knav-io 사용법](15_knav-io-실시간-채널-통계.md) | UDP 입수/송출 채널 실시간 통계 |
| [운영 도구](08_운영-도구.md) | `u_switchover_emit`, 캐시·파일 정리, 설정 도구 |
| [증적을 TXT/CSV로 변환하기](09_증적-TXT-CSV-변환.md) | `kc play`와 `cb_convert`로 원하는 전문만 변환 |
| [Airdy 샌드박스와 수속](10_Airdy_샌드박스와_수속.md) | 샌드박스 실행과 조회 명령 (`airdy`) |
