# kc knav-audit — 증적 로그 탐색기

kc knav-audit 는 증적 로그 탐색, 검색, 프레임 재전송, 북마크 화면을 제공합니다.

## 실행

```bash
kc knav-audit
```

![knav-audit 파일 목록 화면](assets/knav-audit/01-file-list.png)

## 1. 화면 구성 (3단계)

| 화면 | 내용 | 다음 화면 |
|---|---|---|
| Screen 1 (파일 목록) | `$v17/data/dlog` 증적 파일 (이름·날짜·크기) | `ENTER` → Screen 2 |
| Screen 2 (프레임 목록) | SEQ / TIME / RID / SIZE / MESSAGE 목록 | `ENTER` → Screen 3 |
| Screen 3 (메시지 상세) | 헤더·필드 분해 및 RAW | `ESC`/`Q` → 뒤로 |

- 맨 윗줄: 타이틀과 증적 디렉터리 경로
- 둘째 줄: 메뉴 바 (`System`, `Command`, `Help`) — `Ctrl+F`
- 맨 아랫줄: 짧은 단축키 안내 (전체 키는 `F1`/`h` 도움말)

## 2. 파일·프레임 탐색

1. `kc knav-audit` 실행 후 Screen 1에서 파일을 고르고 `ENTER`.
2. Screen 2에서 프레임을 고르고 `ENTER`로 Screen 3 상세 보기.

![Screen 2 프레임 목록](assets/knav-audit/02-frame-list.png)

Screen 2 3번째 줄에 현재 상태가 표시됩니다.

```
 DATE: 2026-12-16   TYPE: rcv   TOTAL ROWS: 40   [AUTO-REFRESH: OFF]  [THROW-MODE: OFF]  FILTER: -
```

| 표시 | 뜻 |
|---|---|
| `TYPE` | 증적 종류 (`rcv`, `dist` 등) |
| `TOTAL ROWS` | 파일의 전체 프레임 수 |
| `AUTO-REFRESH` | 0.5초 자동 새로고침 상태 |
| `THROW-MODE` | 던지기 모드 상태와 대상 |
| `FILTER` | 현재 검색 조건 (`-`는 없음) |

![Screen 3 메시지 상세](assets/knav-audit/03-detail.png)

`J`로 SEQ 번호 점프, `T`로 시각(`HH:MM:SS` 또는 `093015`) 점프가 가능합니다.

## 3. 전문 조건 검색 (`S`, `n`, `p`, `C`)

Screen 2에서 `S`를 눌러 검색 조건을 입력합니다.

![검색 필터 입력 모달](assets/knav-audit/04-search-filter.png)

- **간단 형식(`필드:값`)**: 공백으로 여러 개를 적으면 모두 만족(`and`)하는 프레임을 찾습니다. 필드 번호는 Screen 3 상세의 `[001]`, `[002]`와 같습니다.
  ```
  1:B9 2:01S
  1:I2
  head:A3
  ```
- **조건식 직접 입력**: `=` 또는 `sd[`가 포함되면 그대로 조건식으로 평가합니다.
  ```
  sd[1]:asStr()=='B9' and sd[2]:asStr()=='01S'
  ```

적용 후 `n`(다음 일치), `p`(이전 일치), `C`(조건 해제)를 사용합니다.

- 일치 시 선택 행이 초록색(`HIT`)으로 바뀝니다.

![검색 히트 — 초록색 인디케이터](assets/knav-audit/05-search-hit.png)

- 일치 항목이 없으면 스캔한 마지막 위치에 멈추며 `(No match)`가 표시됩니다.

![검색 실패 — 마지막 스캔 위치로 이동](assets/knav-audit/06-search-nomatch.png)

## 4. 프레임 던지기 (Throw)

선택한 증적 프레임을 대상 프로세스(`app.inst`)로 다시 보냅니다.

!!! warning "실제 전송 주의"
    대상 프로세스가 전송된 전문을 실제로 처리합니다. 운영 서버에서는 대상을 확인한 뒤 실행하세요.

- **대상 지정(`O`)**: `app.inst [fnid]` 형식(예: `kqp.1`, `kqp.1 10`; `fnid` 생략 시 `10`).

![던지기 대상 입력 모달](assets/knav-audit/08-throw-target.png)

- **1장 전송(`X`)**: 현재 선택 프레임 1장을 `y/N` 확인 후 전송 (Screen 2/3).
- **던지기 모드(`E`)**: 켜 둔 상태에서 `n`/`p`를 누르면 다음/이전 일치 프레임으로 이동하며 즉시 전송합니다. 다시 `E`를 누르면 꺼집니다.

![던지기 모드 ON](assets/knav-audit/09-throw-mode.png)

- **지정 시각까지 전송(`F2`)**: 현재 SEQ부터 입력한 시각(`HH:MM:SS`)까지 조건에 맞는 프레임을 순서대로 전송합니다. 진행 중 `ESC`로 중단합니다.

## 5. 북마크 (`B`, `b`)

- `B`: 현재 프레임을 북마크에 추가 (중복 없음)
- `b`: 북마크 목록 열기 (`Enter` 이동, `d`/`DEL` 삭제, `ESC`/`q` 닫기)

![북마크 목록 모달](assets/knav-audit/10-bookmarks.png)

저장 위치: `$v17/data/fdata/knav_audit_bm/<파일명>.json`

## 6. 도움말 (`F1` / `h`) 및 메뉴 바 (`Ctrl+F`)

![Screen 2 HELP 모달](assets/knav-audit/07-help.png)

- `F1`/`h`: 현재 화면의 전체 키 목록 모달 (`ESC`/`h`/`ENTER` 닫기)
- `Ctrl+F`: 상단 메뉴 바 (`System`, `Command`, `Help`)

## 7. 전체 키맵

### Screen 1 — 파일 목록

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` | 파일 이동 |
| `ENTER` | 파일 열기 (Screen 2) |
| `F5` | 목록 새로고침 |
| `F1` / `h` | 도움말 |
| `Ctrl+F` | 메뉴 바 |
| `Ctrl+Q` | 종료 확인 (`y` 종료) |

### Screen 2 — 프레임 목록

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` | 프레임 이동 |
| `Home` / `End` | 최신 / 처음 |
| `J` / `T` | SEQ 점프 / 시각 점프 |
| `S` / `n` / `p` / `C` | 검색 입력 / 다음 / 이전 / 해제 |
| `O` / `E` / `X` / `F2` | 대상 설정 / 던지기 모드 / 1장 전송 / 시각까지 전송 |
| `B` / `b` | 북마크 추가 / 목록 |
| `ENTER` | 상세 보기 (Screen 3) |
| `Ctrl+R` / `F5` | 자동 새로고침 토글 / 수동 새로고침 |
| `F1` / `h` / `Ctrl+F` | 도움말 / 메뉴 바 |
| `ESC` / `Q` / `Ctrl+Q` | 파일 목록으로 / 종료 확인 |

### Screen 3 — 메시지 상세

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `←` / `→` | 줄 / 열 이동 |
| `PgUp` / `PgDn` / `Home` / `End` | 페이지 / 줄 처음·끝 |
| `F5` | 다시 읽기 |
| `O` / `X` | 대상 설정 / 1장 전송 |
| `B` / `b` | 북마크 추가 / 목록 |
| `F1` / `h` | 도움말 |
| `ESC` / `Q` | 프레임 목록으로 |

## 8. 자주 쓰는 순서

1. 수신 확인: `kc knav-audit` → `rcv` 파일 → `T` 시각 점프 → `S` `1:B9` → `n`
2. 송출 확인: `dist` 파일 → `End`(처음) → `T` 시각 → `S` 조건 검색
3. 1건 재전송: Screen 3 내용 확인 → `O` 대상(`kqp.1`) → `X` → `y`
4. 구간 재전송: Screen 2에서 `O` 대상 → `E` 던지기 모드 ON → `n`/`p` 또는 `F2`
5. 북마크: `B` 추가 → `b` 목록에서 이동
