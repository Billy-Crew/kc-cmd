# kc knav-cmd — 설정·레이아웃·프로세스·채널 TUI 네비게이터

`kc knav-cmd` 는 PMR 서버의 **설정·레이아웃·프로세스·채널 사전**을 한 화면에서 키보드로 탐색하고, 프로세스 기동/종료나 레이아웃 up/down 같은 조작까지 확인 절차를 거쳐 수행하는 TUI 도구입니다.

```bash
kc knav-cmd
```

![knav-cmd 홈 대시보드](assets/knav-cmd/01-home-dashboard.png)

## 1. 첫 화면 — 서버 대시보드

`kc knav-cmd` 를 실행하면 **HOME 대시보드**가 먼저 나옵니다. 서버의 현재 상태를 한 눈에 보여 주고, 여기서 `[세부설정]` 메뉴로 들어가 실제 탐색을 시작합니다.

화면은 4개 위젯으로 구성됩니다.

| 위젯 | 내용 |
|---|---|
| **[시간/상태]** | 큰 블록 숫자 시계(KST `HH:MM:SS` — 시:분은 노랑, 초는 흰색), 날짜, NYSE(뉴욕)·CME(시카고) 시각, `EMIT (PMR)` 송출 플래그(ON=초록 / OFF=빨강), 레이아웃·채널·설정 요약 |
| **[시스템 리소스]** | 전체 CPU 사용률, 메모리 사용률, NIC IN/OUT 트래픽, `/dev/mqueue` 메시지 큐 크기를 **braille 라인 차트**로 표시. 코어별 CPU 사용률과 LOAD/UP 도 함께 |
| **[Top Processes]** | CPU 를 많이 쓰는 상위 프로세스(PID, CPU%, MEM, NAME) |
| **[세부설정]** | Layouts / Processes / Config / Channels 4개 탐색 메뉴(건수 표시) |

!!! info "시계열 그래프"
    CPU·메모리·네트워크·메시지 큐 그래프는 프로그램을 시작한 시점부터 메모리 안에만 쌓이는 **최근 30초 시계열**입니다. 처음에는 비어 있다가 시간이 지나면서 채워집니다(디스크에 기록하지 않음).

### 홈 대시보드 키

| 키 | 동작 |
|---|---|
| `↑` / `↓` | `[세부설정]` 메뉴 항목 이동 |
| `ENTER` | 선택한 항목의 트리 화면으로 진입 |
| `1` ~ `4` | Layouts / Processes / Config / Channels 로 바로 진입 |
| `F5` | 전체 새로고침 |
| `?` | 도움말 |
| `Ctrl+Q` | 종료 확인 |

## 2. 세부설정 — 4대 탐색 트리

`[세부설정]` 메뉴에서 `ENTER` 를 누르면 **좌측 트리 + 우측 상세 패널** 구조의 탐색 화면으로 들어갑니다.

![knav-cmd 트리 화면](assets/knav-cmd/02-tree.png)

| 루트 | 내용 |
|---|---|
| **Layouts** | 활성 레이아웃(`cfg/env.moon` 의 services)과 그 안의 PMR 인스턴스. 인스턴스별 recv2r, inbound actions 체인(`act 'route' → next`) 확인 |
| **Processes** | `<app>` 그룹별 프로세스 인스턴스. `running`(노랑)/`unmanaged`(흰색)/`missed`(빨강) 상태 색상 |
| **Config** | actions(이름·desc·aliases), rules, specifications, spec_components, fn_process 목록과 raw 파일 보기 |
| **Channels** | 컴파일된 채널 사전(`cfg/channel_dictionary.json`)의 채널 ID·name·type·addr·port |

### 트리 화면 키

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 이동 |
| `→` / `ENTER` | 트리 펼치기 · 하위 진입 · Raw 파일 보기 |
| `←` / `ESC` / `q` | 상위로 복귀 (트리 루트에서는 HOME 대시보드로) |
| `Tab` | 좌측 트리 ↔ 우측 상세 패널 전환 |
| `/` | 증분 필터 입력 |
| `F5` | 전체 새로고침 |
| `?` | 도움말 |
| `Ctrl+Q` | 종료 확인 |

### 프로세스 · 레이아웃 조작 (확인 절차 필수)

| 대상 | 키 | 동작 |
|---|---|---|
| 프로세스(`proc_inst`) | `r` / `k` / `x` | run / kill / restart — 화면에 표시된 난수 토큰을 입력해야 실행 |
| 프로세스(`proc_inst`) | `F` | force restart (토큰 생략) |
| 레이아웃(`layout`) | `u` / `d` / `R` | layout up / down / restart (기본 dry-run, `a` 로 apply 모드 토글 시 확인 절차 후 실제 적용) |

!!! warning "실수 방지"
    프로세스 kill/restart 와 레이아웃 apply 는 되돌리기 어려운 조작입니다. `kc knav-cmd` 는 확인 토큰 입력과 공유 프로세스 경고(활성 레이아웃 N개 참조)를 거치지 않으면 실행하지 않습니다.
