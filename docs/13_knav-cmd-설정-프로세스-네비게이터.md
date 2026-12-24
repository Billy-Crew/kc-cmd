# kc knav-cmd — 설정·프로세스 네비게이터

kc knav-cmd 는 홈 대시보드와 Layouts, Processes, Config, Channels 화면을 제공합니다.

## 실행

```bash
kc knav-cmd
```

## 1. HOME 대시보드

실행하면 4개 패널로 구성된 HOME 화면이 열립니다.

![knav-cmd 홈 대시보드](assets/knav-cmd/home.png)

| 영역 | 표시 항목 |
|---|---|
| 시간 · EMIT 상태 | 한국 시계, `NYSE`/`CME` 시각, `KQP`/`PMR` 개별 EMIT 블록, 가동 수 요약. `ON` 초록, `OFF` 빨강, `-` 회색, 불일치 시 `KQP!`/`PMR!`·`[불일치]` 표시 |
| 시스템 리소스 | `CPU`/`MEM`, `NIC IN`/`OUT`, `MQ`/`DISK` 1초 주기 추이 차트 |
| 코어별 CPU · Top Processes | 코어별 사용률 바 `c00..c15` 와 상위 프로세스 `PID`·`CPU%`·`MEM`·`NAME` |
| 세부설정 메뉴 | `1. Layouts`, `2. Processes`, `3. Config`, `4. Channels`. `↑`/`↓` + `Enter` 또는 `1`–`4` |

## 2. 세부 화면

### 1) Layouts

![knav-cmd Layouts 화면](assets/knav-cmd/layouts.png)

- 좌측 `[Layouts]`, 우측 상단 `[Apps & recv2r]`, 우측 하단 `[Config / Actions]` 구조로 활성 레이아웃과 소속 앱, `recv2r` 매핑, 액션 체인을 조회합니다. 파싱 오류 레이아웃은 `(ERR)` 로 표시됩니다.
- `←`/`→`/`Tab`으로 패인 전환, `↑`/`↓`/`PgUp`/`PgDn`/`Home`/`End`로 이동·스크롤, `/`로 필터링합니다.
- `u` 기동·`d` 종료·`R` 재기동은 기본이 dry-run입니다. 실제 반영하려면 `a`로 apply 모드를 켠 뒤 확인 토큰을 입력합니다. `F`로 force를 토글할 수 있습니다.

### 2) Processes

![knav-cmd Processes 화면](assets/knav-cmd/processes.png)

- `APP.INST`, `STATE`, `PID`, `CPU%`, `MEM`, `QUEUE`, `CMD` 컬럼으로 프로세스 상태를 보여 줍니다.
- 처음 열면 `capo`, `kas`, `kqp`, `pmr`, `recv2r`, `subsequent`, `sweeper` 등 서비스 그룹이 접혀 있으며 `total / running / missed`와 `unmanaged` 수를 요약합니다.
- `Enter`/`Space`/`→`로 펼치기, `←`로 접기·상위 이동, `c`/`e`로 전체 접기/펼치기.
- 색상은 `kc ps`와 같습니다: 관리 중인 가동 프로세스는 노랑·흰색, 미가동 `missed`는 빨강, 미등록 `unmanaged`는 흰색.
- 인스턴스 행에서 `r` 기동·`k` 종료·`x` 재기동·`F` 강제로 제어할 수 있습니다. 실행 전 `yES-XXXX` 확인 토큰을 입력해야 하며, 잘못된 토큰은 차단되고 로그에 남습니다.

### 3) Config

![knav-cmd Config Sidebar + Table List 화면](assets/knav-cmd/config.png)

Sidebar → Table List → Item Detail 3단계로 전환됩니다.

1. **Sidebar**: `Actions`, `Rules`, `Specifications`, `Spec_Components`, `FN Processing`, `Procedures`, `Service` 7개 카테고리와 항목 수. `Enter`로 Table List 진입, `ESC`/`q`로 HOME 복귀.
2. **Table List**: `/` 실시간 필터, `s`로 `default`/`name`/`used` 정렬 순환, `Enter`로 Item Detail 진입, `ESC`/`q`로 Sidebar 복귀.
   - `USED` 컬럼은 레이아웃·스펙·룰 등에서 참조되는 횟수를 보여 줍니다. `F5`로 재계산하며 `Procedures`/`Service`에는 없습니다.

| 카테고리 | Table List 컬럼 |
|---|---|
| Actions | `Name \| File \| Used \| Desc` |
| Rules | `Name \| File \| Used \| Desc` |
| Specifications | `Name \| File \| Used \| Key \| Props \| Size` |
| Spec_Components | `Name \| File \| Used \| Props \| Size` |
| FN Processing | `Name \| File \| Used \| Key \| Desc` |
| Procedures (JSON) | `Name \| File \| Desc` |
| Service (App Configs) | `Name \| File \| Desc` |

3. **Item Detail**: 선택한 항목의 메타데이터와 줄 번호 포함 원문 정의를 전체 폭으로 보여 줍니다. `ESC`/`q`로 이전 위치를 유지한 채 Table List로 돌아갑니다.

![knav-cmd Config Item Detail 화면](assets/knav-cmd/config-detail.png)

### 4) Channels

![knav-cmd Channels 화면](assets/knav-cmd/channels.png)

- `[`/`]` 키로 현재 레이아웃 사용 채널 `[USED]` 기본 탭과 전체 사전 `[ALL]` 탭을 전환합니다.
- 가동 채널은 노랑, 미가동 채널은 빨강으로 표시됩니다. `/`로 CHID·이름·타입·주소·레이아웃·`running`/`missed` 검색이 가능합니다.
- 우측 `[Channel Detail]`은 `Tab`/`→`로 스크롤하며, `Enter`로 `dict_channels.moon` 원문의 해당 채널 줄로 바로 이동합니다.

## 3. 공통 키맵

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 목록·테이블 이동 및 상세/원문 스크롤 |
| `Enter` | 항목 진입 / 그룹 펼침 |
| `1` – `4` | HOME에서 `Layouts` / `Processes` / `Config` / `Channels` 이동 |
| `[` / `]` | `Channels` `USED` / `ALL` 탭 전환 |
| `/` | 필터 입력. `ESC`로 해제 |
| `s` | `Config` 정렬 순환: `default` / `name` / `used` |
| `ESC` / `q` | 한 단계 뒤로 복귀 |
| `H` | `HOME`으로 즉시 이동 |
| `Ctrl+M` | 마우스 캡처 토글. 기본 `OFF`로 드래그 복사 가능, `ON`에서는 `Shift+드래그` |
| `m` / `F10` / 우클릭 | 컨텍스트 메뉴 |
| `F5` | 전체 새로고침 |
| `F1` / `?` | 현재 화면 도움말 모달 |
| `Ctrl+Q` | 종료 확인 |

## 4. 주의사항

- 조회·탐색은 서버 상태를 바꾸지 않습니다. `r`/`k`/`x` 프로세스 제어와 `a` apply 후 `u`/`d`/`R` 레이아웃 반영만 확인 토큰을 거쳐 실행됩니다.
- 마우스 캡처는 기본 `OFF`여서 터미널에서 바로 드래그 복사가 됩니다. 우클릭 메뉴가 필요하면 `Ctrl+M`으로 켜고, 켠 상태에서는 `Shift+드래그`로 복사하세요.
- HOME 차트 데이터는 메모리에만 유지되며 별도 파일을 남기지 않습니다.
