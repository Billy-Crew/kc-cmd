# kc knav-io — UDP 입수·송출 채널 실시간 STAT TUI

`kc knav-io` 는 **`boltlog` `STAT v2` 공유메모리(`/boltlog_stat.v2`)를 읽기 전용으로 직접 읽어** UDP 입수·송출 채널의 실시간 통계를 **~2Hz(500ms)** 로 보여주는 별도 TUI 도구입니다.

- `agent-bot` 경유 없음, 대상 프로세스에 요청·신호 없음, 여러 터미널에서 동시 실행 안전.
- 외부 `python3` / `io.popen` / `dkjson` 의존 없이 **순수 LuaJIT + `kuanta.qp` 자체 코드**로 동작.
- 이번 범위: **UDP 채널별 통계(CHID/채널명 · `ADDR:PORT` · `PROC` · `TOTAL` · `TPS` · `DELTA` · `LAST I/O`)**. *(SPEC 5바이트 헤더별 통계, TCP 바이트, 흐름도, 큐 정보는 후속.)*

```bash
kc knav-io         # TUI 실행 (기본 SHM: /boltlog_stat.v2, BOLTLOG_SHM 환경변수로 변경 가능)
kc knav-io help    # 도움말 출력
```

## 1. 화면 구성

두 개의 하부 화면(탭)을 전환합니다. *(아래 스크린샷은 `STAT v2` 픽스처 기반 렌더 캡처입니다.)*

### 입수채널 (RX)

![knav-io 입수채널 RX 화면](assets/knav-io/01-rx-channels.png)

### 송출채널 (TX)

![knav-io 송출채널 TX 화면](assets/knav-io/02-tx-channels.png)

- **`1: 입수채널 (RX)`**: UDP 수신 누적건수(`TOTAL`), 초당 건수(`TPS`), 직전 갱신 대비 증분(`DELTA`, 예: `+142`), 마지막 I/O 시각(`LAST I/O`).
- **`2: 송출채널 (TX)`**: UDP 송출 동일 지표.

| 컬럼 | 색상 | 설명 |
|---|---|---|
| `CHANNEL` | 초록 | `cfg/channel_dictionary.json` 기반 `addr:port`/`port` → 채널명/CHID 매핑 (읽기 전용, fail-open) |
| `ADDR:PORT` | 시안 | 로컬 또는 상대(FLOW 우선) UDP 주소·포트 |
| `PROC` | 회색/흰색 | `PROC.comm` (또는 `pid:<pid>`) |
| `TOTAL` | 흰색 굵게 | 누적 건수 (`calls`) |
| `TPS` | 밝은 시안(`>0`) / dim(`0`) | `sec_stamp` 기반 초당 건수 (오래된 stamp 는 `0`) |
| `DELTA` | 밝은 초록(`>0`) / dim(`0`) | 직전 스냅샷 대비 증분 (`+N`, `reset_seq` 변경 시 `0` 리셋) |
| `LAST I/O` | 노랑 | `last_tsc` → `clock_ref` + `tsc_hz` 변환 실시각 (`HH:MM:SS.mmm`) |

## 2. 단축키

| 키 | 동작 |
|---|---|
| `1` / `2` / `Tab` / `[` / `]` | `입수채널 (RX)` ↔ `송출채널 (TX)` 전환 |
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 행 이동 |
| `s` / `S` | 정렬 순환 (`total` / `tps` / `delta` / `last_io` / `addr`) |
| `/` | 필터 문자열 입력 (`Enter` 적용, `ESC` 해제) |
| `l` / `L` | 루프백(`127.*` / `::1`) 표시/숨김 토글 (**기본: 전체 표시, `[lo]` 태그**) |
| `r` / `F5` | SHM 즉시 재조회 / 재연결 |
| `F1` / `?` | 도움말 모달 (단축키·지표 설명·주의사항, `↑`/`↓`/`PgUp`/`PgDn` 스크롤, `ESC`/`q`/`F1`/`?` 닫기) |
| `q` / `ESC` | 모달 닫기 / 필터 해제 / 종료 확인 |
| `Ctrl+Q` | 즉시 종료 |

### 도움말 모달 (`F1` / `?`)

![knav-io F1 도움말 모달](assets/knav-io/03-help-modal.png)

## 3. 주의사항

- **양방향 UDP 소켓의 `LAST I/O`**: `boltlog` `STAT v2` 의 `OBJ.last_tsc`/`FLOW.last_tsc` 는 `rd`/`wr` 공용 1개이므로, 동일 소켓에서 양방향 통신 시 수신/송신 시각을 따로 구분할 수 없습니다.
- **루프백 표시 기본값**: 기본은 `127.*` / `::1` 포함 전체 표시(`[lo]` 태그)이며, `l` 키로 숨길 수 있습니다.
- **Fail-open**: SHM 미생성(`ENOENT`)·권한 부족(`EACCES`)·`INIT` 상태·잘못된 헤더 시 크래시하지 않고 상태 메시지만 표시합니다.
- **읽기 전용 보장**: `shm_open(O_RDONLY)` + `mmap(PROT_READ, MAP_SHARED)` 만 사용하며, 리더는 `data/mtemp/knav-io/shm_reader.moon` 한 모듈에 캡슐화되어 있습니다.
- **후속(미구현)**: `SPEC`(메시지 헤더 5바이트별) 통계, TCP(바이트), 흐름도, 큐 정보, SHM 구조 은닉.
