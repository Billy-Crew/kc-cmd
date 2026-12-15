# kc knav-replay — 증적 일괄재생·변환·추출 TUI

`kc knav-replay` 는 증적 로그(`$v17/data/dlog/*.audit`)를 **일괄 재생(시세 에뮬레이션)** 하거나, 원하는 구간을 **CSV / TXT / 별도 audit 파일로 추출·변환** 하는 TUI 도구입니다. `kc knav-audit` 과는 독립된 별도 앱입니다.

```bash
kc knav-replay
```

![knav-replay 파일 목록 화면](assets/knav-replay/01-file-list.png)

## 1. 무슨 일에 쓰나

| 용도 | 방법 |
|---|---|
| 하부 시스템 **시세 에뮬레이션** | `Output` = `PMQ`/`UDDS`, `Message preset` = `MARKET ONLY` 로 재생 |
| 하부 시스템 **부하/스트레스 테스트** | `Speed` = `0`(벌크) 또는 실수 배속으로 구간 반복 재생 |
| **구간 변환** (예: 08:00~08:20 시세를 일괄 TXT) | `Start/End HHMMSS` 구간 + `Export Target` = `TXT` |
| **특정 구간만 추출** (별도 증적 생성) | `Export Target` = `AUDIT` → 새 `.audit.dat/.idx` 생성 (나중에 `kc knav-audit` 으로 열람) |

## 2. 화면 흐름 — A → B → D

| 화면 | 내용 |
|---|---|
| **A. 파일 목록** | `$v17/data/dlog` 의 증적 파일(`idx`/`dat` 쌍)을 최신순 표시 |
| **B. 프레임 목록** | 선택한 파일의 프레임을 **오래된 순(SEQ 1부터)** 표시 |
| **D. 재생/추출 설정** | 재생 조건과 타겟을 지정하고 실행 |

### Screen A — 파일 선택

`↑`/`↓` 로 파일을 고르고 `ENTER` → B 화면. `F5` 는 목록 새로고침, `q` 는 종료.

### Screen B — 프레임 목록

![Screen B 프레임 목록](assets/knav-replay/02-frame-list.png)

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 프레임 이동 |
| `t` | 시각(`HHMMSS` 또는 `HH:MM:SS`)으로 점프 |
| `j` | SEQ 번호로 점프 |
| `ENTER` | 상세 보기 (Screen C) |
| `r` | **일괄 재생/추출 설정 (Screen D)** |
| `m` / `Ctrl+F` | 명령 메뉴 (종목사전 생성 등) |
| `F5` | 파일 다시 열기 |
| `q` / `ESC` | 파일 목록으로 |

## 3. Screen D — 재생 조건 / 재생 타겟

![Screen D 설정 화면](assets/knav-replay/03-settings.png)

Screen D 는 두 섹션으로 나뉩니다.

### `[재생 조건]` — 어느 구간을 어떻게

| 항목 | 설명 |
|---|---|
| `Start SEQ` | 시작 프레임 번호 (B/C 에서 `r` 로 들어오면 선택 프레임이 시작점) |
| `Start HHMMSS` | 시작 시각 표시 (Start SEQ 에서 파생, 읽기 전용) |
| `End HHMMSS` | 종료 시각. 이 시각까지 재생/추출 |
| `Speed (0=bulk)` | 배속. `1.0` = 실시간, `0.5` = 2배 느리게, `0` = **대기 없이 최대 속도(벌크)** |
| `Message preset` | `ALL` = 원본 그대로, `MARKET ONLY` = 시세 12개 전문을 BN0 구조체로 변환 |
| `Instruments` | `*` = 전체, `in-Dict` = 종목사전에 등록된 종목만 (MARKET ONLY 에서 적용) |
| `Condition Filter` | `ALL (향후 구현)` — 종목/전문 조건 필터 자리 |

### `[재생 타겟]` — 무엇을 할 것인가

| 항목 | 설명 |
|---|---|
| `Output` | `NONE` / `PMQ` / `UDDS` — 외부로 패킷 송출 (시세 에뮬레이션) |
| `Destination` | PMQ 큐 이름(`/queue`) 또는 UDDS 소켓 경로 |
| `Export Target` | `NONE` / `CSV` / `TXT` / `AUDIT` / `PROC_THROW(예정)` / `LAYOUT_ROUTE(예정)` |
| `Target Path` | 출력 파일 경로 (기본 `$v17/data/fdata/knav_replay_export/<파일명>_<시작seq>.<ext>`) |

`Output` 과 `Export Target` 은 **독립**입니다. `Output = NONE` 으로 두고 `Export Target = TXT` 만 골라도 파일로만 추출됩니다. (파일 추출만 할 때는 Output 을 `NONE` 으로 두세요.)

### Screen D 조작 키

| 키 | 동작 |
|---|---|
| `↑` / `↓` | 설정 항목 이동 (섹션 헤더는 건너뜀) |
| `ENTER` | 항목 편집 (선택형은 값 순환, 숫자/경로는 입력 모달) |
| `←` / `→` | 선택형 항목 값 순환 |
| `Space` | **시작 / 일시정지 / 재개** |
| `x` | 중지 (Export 파일 닫기) |
| `d` | 기본 UDDS 목적지 편집 |
| `[` / `]` | 하단 탭 `Status` ↔ `Conversion` |
| `j` | 일시정지 상태에서 SEQ 점프 |
| `.` / `,` / `>` | 일시정지 상태에서 1프레임 전진 / 직전 프레임 재전송 / 1초 구간 진행 |
| `q` / `ESC` | 이전 화면으로 |

## 4. Export — CSV / TXT / AUDIT

`Export Target` 을 고르면 재생 중 처리되는 **모든 프레임**이 파일로 기록됩니다.

### CSV

![Export Target = CSV 로 실행 중](assets/knav-replay/05-running-csv.png)

- 헤더: `seq,time,msus,rid,size,head,kind,symbol,payload_hex_or_text`
- 한 줄에 프레임 1개. 쉼표/따옴표/개행은 RFC-4180 방식으로 이스케이프.
- 인쇄 불가 바이트가 있으면 `payload_hex_or_text` 가 hex 문자열로 들어갑니다.
- 기본 파일: `.../knav_replay_export/<파일명>_<시작seq>.csv`

```
seq,time,msus,rid,size,head,kind,symbol,payload_hex_or_text
1,00:00:18,188817,21,10,,,,493230303030303030FF
2,00:00:18,188861,46,10,,,,493230303030303030FF
```

### TXT

![Export Target = TXT 로 실행 중](assets/knav-replay/07-export-running-txt.png)

프레임마다 사람이 읽기 좋은 블록으로 기록합니다 (`SEQ/TIME/RID/SIZE/HEAD` + 전문 필드 분해).

```
=== SEQ 1 | TIME 00:00:18.188817 | RID 21 | SIZE 10 | HEAD  ===
SEQ :         1
TIME: 000018.188817
HEAD:     I2000           KRX_POLL
SIZE:        10           [RID:   21] RSEQ (21)
    [001]:  2 [                     I2] : 식별구분코드(I2)
    [002]:  3 [                    000] : 분배구분코드(x00)
    ...
```

### AUDIT (별도 증적 추출)

![Export Target = AUDIT 선택](assets/knav-replay/06-export-audit.png)

- `<base>.dat` + `<base>.idx` 쌍을 새로 만듭니다 (DBSAM 형식, 16바이트 인덱스 레코드).
- 추출한 파일은 `$v17/data/dlog` 에 두면 `kc knav-audit` 으로 다시 열어 탐색·검색할 수 있습니다.
- 기본 경로: `.../knav_replay_export/<파일명>_<시작seq>` (확장자 없음 → `.dat`/`.idx` 생성)

### 앞으로 추가될 Export 타겟

`Export Target` 목록의 `PROC_THROW(예정)`, `LAYOUT_ROUTE(예정)` 은 설계 자리만 잡혀 있고, 지금 선택하면 안내 메시지만 표시됩니다.

- `PROC_THROW` — 특정 프로세스로 프레임을 throw (knav-audit 의 던지기처럼)
- `LAYOUT_ROUTE` — 레이아웃 `recv2r` 설정의 CHID→프로세스 매핑에 따라 적절한 PMR 로 라우팅 throw

## 5. 일괄 재생 — PMQ / UDDS 송출

`Output` 을 `PMQ` 또는 `UDDS` 로 두고 `Space` 를 누르면 프레임이 대상으로 송출됩니다.

- **PMQ**: `/queue_name` 형식의 기존 큐에 비차단 쓰기. 큐가 가득 차면 같은 프레임을 재시도합니다.
- **UDDS**: 경로(`/tmp/oms_events.sock` 등)로 datagram 송출. 수신자가 없으면 그 프레임은 실패로 집계하고 계속 진행합니다.
- **MARKET ONLY**: A0/A3/B6 등 시세 12개 전문을 `_rpc_*` 구조체(BN0 헤더)로 변환해 송출합니다. `ALL` 은 원본 그대로.
- 하단 `Status` 탭에서 `State`, `Processed`, `Sent`, `Skipped`, `Failed`, `Indicator SEQ`, `Next SEQ` 를 봅니다.

!!! warning "실 송출 주의"
    `Output` 을 `PMQ`/`UDDS` 로 두면 실제로 전문이 전달됩니다. 단순 추출/분석이면 `Output = NONE` 을 확인하고 실행하세요.

## 6. 재생 중 일시정지·조그

`Space` 로 일시정지하면 상태가 `paused` 로 바뀌고, 다음 키로 한 프레임씩 제어할 수 있습니다.

| 키 | 동작 |
|---|---|
| `.` | 다음 프레임 1개 처리 |
| `,` | 직전에 처리한 프레임 1개를 다시 처리/송출 |
| `>` | 현재 시각 위치부터 1초 미만 구간을 진행 |
| `j` | 송출 없이 지정 SEQ 로 이동 |

`Space` 로 다시 재개하면 배속이 다시 적용됩니다. `x` 로 중지합니다.

## 7. 주의 / 제약

- `kc knav-audit` 과는 **독립**입니다(연계 없음). 증적 탐색·검색·throw·북마크는 `kc knav-audit` 을 쓰세요.
- 기존 `cfg/playground/tui_replay.moon` 은 그대로 남아 있습니다(하위호환).
- `Condition Filter`(종목/전문 조건), `PROC_THROW`, `LAYOUT_ROUTE` 는 아직 미구현(자리만).
