# kc knav-replay — 증적 일괄재생·변환·추출

kc knav-replay 는 증적 로그 일괄 재생과 CSV, TXT, audit 추출 화면을 제공합니다.

## 실행

```bash
kc knav-replay
```

![knav-replay 파일 목록 화면](assets/knav-replay/01-file-list.png)

## 주요 용도

| 용도 | 설정 |
|---|---|
| 시세 에뮬레이션 | `Output` = `PMQ`(기본)/`UDDS`/`CUSTOM`, `Message preset` = `MARKET ONLY` |
| 부하·반복 재생 | `Speed` = `0`(벌크) 또는 배속 지정 |
| 구간 TXT/CSV 변환 | `Start/End HHMMSS` + `e` 키로 `Export Target` = `TXT` 또는 `CSV` |
| 구간 별도 audit 추출 | `e` 키로 `Export Target` = `AUDIT` (생성된 `.dat`/`.idx`는 `kc knav-audit`으로 열람) |

## 화면 흐름 (A → B → D)

- **A. 파일 목록**: `$v17/data/dlog`의 증적 파일 목록. `Enter`로 열기, `F5` 새로고침, `F1`/`?` 도움말, `q` 종료 확인, `Ctrl+Q` 즉시 종료.
- **B. 프레임 목록**: 선택한 파일의 프레임을 오래된 순(SEQ 1부터)으로 표시.
- **C. 프레임 상세**: `Decoded`/`Raw`/`Conversion` 탭 조회 및 단건 전송.
- **D. 재생/추출 설정**: 재생 조건과 송출·추출 대상을 설정하고 실행.

### Screen B — 프레임 목록

![Screen B 프레임 목록](assets/knav-replay/02-frame-list.png)

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 프레임 이동 |
| `t` | 시각(`HHMMSS` 또는 `HH:MM:SS`) 점프 |
| `j` | SEQ 번호 점프 |
| `ENTER` | 상세 보기 (Screen C) |
| `r` | 일괄 재생/추출 설정 (Screen D) |
| `m` / `Ctrl+F` | 명령 메뉴 (종목사전 생성 등) |
| `F5` | 파일 다시 열기 |
| `F1` / `?` | 도움말 모달 |
| `q` / `ESC` | 파일 목록으로 |
| `Ctrl+Q` | 즉시 종료 |

### Screen C — 프레임 상세

`[`/`]`/`<`/`>`로 `Decoded`/`Raw`/`Conversion` 탭 전환, 방향키/`PgUp`/`PgDn`/`Home`/`End`로 스크롤합니다. `u`는 기본 OMS UDDS로 1건 전송, `s`는 현재 설정 Output으로 1건 전송, `d`는 기본 OMS UDDS 경로 편집, `r`은 Screen D 진입, `F1`/`?`는 도움말입니다.

## Screen D — 설정 항목

![Screen D 설정 화면](assets/knav-replay/03-settings.png)

*(아래 Screen D·Export 스크린샷 일부는 기본 `PMQ`, `NONE` 행 숨김, `e` 모달 개편 이전 화면입니다.)*

### `[재생 조건]`

| 항목 | 설명 |
|---|---|
| `Start SEQ` | 시작 프레임 번호 |
| `Start HHMMSS` | 시작 시각 (읽기 전용, `Start SEQ` 기준) |
| `End HHMMSS` | 종료 시각 |
| `Speed (0=bulk)` | 배속 (`1.0` 실시간, `0.5` 느리게, `0` 최대 속도) |
| `Message preset` | `ALL` 원본 / `MARKET ONLY` 시세 12개 전문 BN0 변환 |
| `Instruments` | `*` 전체 / `in-Dict` 종목사전 등록 종목만 (`MARKET ONLY`) |
| `Condition Filter` | `ALL` (아직 동작하지 않음) |

### `[재생 타겟]`

| 항목 | 설명 |
|---|---|
| `Output` | `NONE` / `PMQ`(기본값) / `UDDS` / `CUSTOM` |
| `Destination` | `PMQ`: 2-field 모달(`app`, `instance_code` → `/vnt.<app>.<inst>`) / `UDDS`: 소켓 경로(`<108`바이트, `d` 키와 연동) / `CUSTOM`: PMQ 전체 경로(예: `/vnt.pmr.KSKQ_def.a`, `d` 키와 독립). `Output = NONE`이면 행이 숨겨짐 |
| `Export Target` | `NONE`(기본) / `CSV` / `TXT` / `AUDIT` / `PROC_THROW(예정)` / `LAYOUT_ROUTE(예정)`. `NONE`일 때는 `Export Target`과 `Target Path` 두 행이 모두 숨겨지며, `e`/`E` 키 모달로 선택 |
| `Target Path` | 출력 파일 경로 (기본 `$v17/data/fdata/knav_replay_export/<파일명>_<시작seq>.<ext>`). `Export Target != NONE`일 때만 표시 |

- `Output`을 바꿀 때 각 모드의 이전 입력값이 유지됩니다.
- `Output`과 `Export Target`은 독립입니다. 파일 추출만 하려면 `Output`을 `NONE`으로 바꾸고 `e` 키로 `CSV`/`TXT`/`AUDIT`를 고르세요.
- `Space` 실행 시 `Output`·`Export Target`이 모두 `NONE`이거나 `Destination`이 비어 있는 등 시작할 수 없으면 실패 사유가 중앙 안내 모달로 표시됩니다(`Enter`/`ESC`/`Space`/`q` 닫기).

### Screen D 키맵

| 키 | 동작 |
|---|---|
| `↑` / `↓` | 설정 항목 이동 (섹션 헤더 건너뜀) |
| `ENTER` | 항목 편집 (`PMQ` Destination은 2-field 모달, `UDDS`/`CUSTOM`/`Target Path`는 입력 모달, `Export Target`은 선택 모달) |
| `←` / `→` | `Output` / `Preset` / `Instruments` 값 순환 |
| `e` / `E` | `Export Target` 선택 모달 열기 |
| `d` / `D` | 기본 OMS UDDS 경로 편집 (`Output = UDDS`일 때만 `Destination` 동기화) |
| `Space` | 시작 / 일시정지 / 재개 (실패 시 안내 모달) |
| `x` / `X` | 중지 (Export 파일 닫기) |
| `[` / `]` / `<` | 하단 `Status` ↔ `Conversion` 탭 전환 |
| `>` | 탭 전환 (일시정지 상태에서는 1초 구간 진행) |
| `PgUp` / `PgDn` / `Home` / `End` | `Conversion` 미리보기 스크롤 |
| `j` / `J` | 일시정지 중 SEQ 점프 |
| `.` / `,` | 일시정지 중 1프레임 전진 / 직전 프레임 재전송 |
| `F1` / `?` | 도움말 모달 (단축키·전체 옵션 설명) |
| `q` / `ESC` | 이전 화면으로 |
| `Ctrl+Q` | 즉시 종료 |

## Export 형식

### CSV

![Export Target = CSV 로 실행 중](assets/knav-replay/05-running-csv.png)

헤더는 `seq,time,msus,rid,size,head,kind,symbol,payload_hex_or_text`입니다. 쉼표·따옴표·개행은 RFC-4180 규칙으로 이스케이프하며 인쇄 불가 바이트는 hex 문자열로 기록합니다.

```
seq,time,msus,rid,size,head,kind,symbol,payload_hex_or_text
1,00:00:18,188817,21,10,,,,493230303030303030FF
2,00:00:18,188861,46,10,,,,493230303030303030FF
```

### TXT

![Export Target = TXT 로 실행 중](assets/knav-replay/07-export-running-txt.png)

프레임별로 `SEQ/TIME/RID/SIZE/HEAD`와 필드 분해 결과를 기록합니다.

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

### AUDIT

![Export Target = AUDIT 선택](assets/knav-replay/06-export-audit.png)

`<base>.dat`와 `<base>.idx` 쌍을 새로 만듭니다. `$v17/data/dlog`에 두면 `kc knav-audit`으로 바로 열어볼 수 있습니다.

`PROC_THROW(예정)`, `LAYOUT_ROUTE(예정)`은 아직 동작하지 않으며, 선택 후 실행하면 안내 모달만 표시됩니다.

## 주의사항

- `Output`이 `PMQ`/`UDDS`/`CUSTOM`이면 실제로 대상에 전문이 송출됩니다. 단순 추출·분석이라면 `Output = NONE` 상태를 확인하고 실행하세요.
- `Condition Filter`, `PROC_THROW`, `LAYOUT_ROUTE`는 아직 동작하지 않습니다.
- `kc knav-audit`과는 독립 동작합니다.
