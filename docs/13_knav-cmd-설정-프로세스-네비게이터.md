# kc knav-cmd — 설정·프로세스 네비게이터

`kc knav-cmd`는 PMR 운영 환경의 **홈 대시보드**와 **4대 탐색·제어 화면(Layouts · Processes · Config · Channels)** 을 통합 제공하는 터미널 UI(TUI) 도구입니다.  
실시간 시스템·네트워크·큐·디스크 추이 확인부터 프로세스 상태 점검·제어, 레이아웃/설정 계층 탐색, 채널 딕셔너리 조회까지 단일 화면에서 수행할 수 있으며, 지연 로딩(lazy config)으로 **1초 미만**에 기동합니다.

> 기존 구버전 트리 뷰가 필요할 때는 레거시 명령인 `kc knav-cmd0`를 사용할 수 있습니다.

---

## 1. HOME 대시보드

`kc knav-cmd`를 실행하면 **4패널 HOME 대시보드**가 가장 먼저 표시됩니다.

![knav-cmd 홈 대시보드](assets/knav-cmd/home.png)

### 패널 구성

| 영역 | 주요 표시 항목 |
|---|---|
| **시간 · EMIT 상태** | 한국 표준시(`Asia/Seoul`) 3줄 대형 블록 시계 + `NYSE` / `CME` 시각, **`KQP`(공유메모리) / `PMR`(`.runtime`) 개별 3줄 EMIT 블록** (`ON`=초록 / `OFF`=빨강 / `-`=회색, 불일치 시 라벨 `KQP!`/`PMR!` 및 하단 `[불일치]` 빨강 강조, 좁은 화면에서는 개별 색상 텍스트 폴백) 및 상세 라인(`KQP:ON\|OFF \| PMR:ON\|OFF(가동수)`) |
| **시스템 리소스 (Area Chart)** | `CPU` / `MEM`, `NIC IN` / `NIC OUT` (복수 물리 NIC 합산), `MQ` / `DISK` (다중 파티션 중 최고 사용률 헤더 + 파티션별 바)를 **2패널 쌍(2-Panel Pair)** Area Chart로 표시 (1초 주기 갱신, 메모리 내 링 버퍼만 사용) |
| **코어별 CPU · Top Processes** | 코어별 CPU 사용률 바(`c00..c15`) 및 시스템 상위 프로세스(`PID` · `CPU%` · `MEM` · `NAME`) 목록 |
| **세부설정 메뉴** | `1. Layouts`, `2. Processes`, `3. Config`, `4. Channels` 진입 메뉴 (방향키/숫자키 선택 후 `Enter`) |

---

## 2. 4대 세부 화면

HOME의 `[세부설정]`에서 항목을 선택하거나 숫자 단축키(`1`–`4`)로 각 화면에 바로 진입합니다.

### 1) Layouts — 3패인 Master-Slave 레이아웃 탐색·제어 (`1`)

![knav-cmd Layouts 화면](assets/knav-cmd/layouts.png)

- 좌측 `[Layouts]`, 우측 상단 `[Apps & recv2r]`, 우측 하단 `[Config / Actions]`의 **3패인 Master-Slave** 구조로 활성 레이아웃(`lunit`/`DELAYED_*` 포함 전체 로드, 파싱 오류 시 `(ERR)` 표시)과 소속 앱·`recv2r` 매핑·액션 체인을 확인합니다.
- `←` / `→` 또는 `Tab`으로 포커스 패인을 전환하고, `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End`로 목록과 상세를 이동·스크롤합니다 (`/` 필터 지원).
- `u`(up) · `d`(down) · `R`(restart)는 기본적으로 **dry-run**으로 실행되며, `a` 키로 apply 모드를 켜고 `F`로 force 옵션을 토글한 뒤 확인 토큰을 입력해 실제 반영할 수 있습니다.

### 2) Processes — 서비스 그룹별 프로세스 상태·제어 (`2`)

![knav-cmd Processes 화면](assets/knav-cmd/processes.png)

- `APP.INST`, `STATE`, `PID`, `CPU%`, `MEM`, `QUEUE`, `CMD` 컬럼으로 프로세스 상태를 표시합니다.
- 기본 진입 시 서비스 그룹(`capo`, `kas`, `kqp`, `pmr`, `recv2r`, `subsequent`, `sweeper` 등)이 **접힌 상태(`[▶]`)** 로 표시되며 `total / running / missed` 및 비관리 프로세스(`unmanaged`) 카운트를 요약합니다.
- `Enter` / `Space` / `→`로 그룹을 펼치고(`▼`), `←`로 부모 그룹으로 이동/접기, `c` / `e`로 전체 접기/펼치기를 수행합니다.
- **`kc ps` 동일 색상 기준**: 관리 중인 가동 프로세스는 **노랑·흰색**, 미가동(`missed`)은 **빨강**, 레이아웃 외 비관리 프로세스(`unmanaged`)는 **흰색**으로 구분됩니다.
- 인스턴스 행에서 `r`(run) · `k`(kill) · `x`(restart) · `F`(force)로 실제 프로세스 제어를 수행할 수 있습니다(`kqp`는 `./kqp <inst>`로 기동). 실행 전 **`yES-XXXX` 확인 토큰** 입력 게이트를 거치며, 잘못된 토큰 입력 시 `log/confirm.log`에 `token_mismatch`로 기록되고 차단됩니다.

### 3) Config — 3단계 설정 탐색 (Sidebar · Table List · Item Detail · USED) (`3`)

![knav-cmd Config Sidebar + Table List 화면](assets/knav-cmd/config.png)

기존의 트리 확장+동시 미리보기 방식 대신 **3단계 화면 전환(Sidebar → Table List → Item Detail)** 구조로 동작합니다. Table List와 Item Detail은 동시에 표시되지 않습니다.

1. **Sidebar (`[Config (7)]`)**: 좌측에 7개 평탄 카테고리(`Actions`, `Rules`, `Specifications`, `Spec_Components`, `FN Processing`, `Procedures (JSON)`, `Service (App Configs)`)와 항목 개수를 표시합니다. 미리보기 없이 `↑`/`↓`/`PgUp`/`PgDn`/`Home`/`End`로 카테고리를 고르고 `Enter`로 Table List에 진입합니다 (`ESC`/`q`는 HOME 복귀).
2. **Table List Area**: 좌측 Sidebar를 유지한 채 우측에 선택 카테고리의 항목 테이블을 `▶` 인디케이터와 함께 표시합니다. `/`로 실시간 필터링, `s`로 정렬(`default` / `name` / `used`)을 순환하며 `Enter`로 Item Detail에 진입, `ESC`/`q`로 Sidebar로 돌아갑니다.
   - **`USED` 컬럼**: 레이아웃·스펙·룰·컴포넌트·FN 등에서 실제로 참조되는 횟수를 주석(`--`)을 제외하고 스캔해 표시합니다. Config 첫 테이블 진입 시 계산·캐싱되며 `F5`로 재계산합니다. (`Procedures (JSON)`과 `Service (App Configs)`에는 `Used` 컬럼이 없습니다.)

| 카테고리 | Table List 컬럼 |
|---|---|
| **Actions** | `Name \| File \| Used \| Desc` |
| **Rules** | `Name \| File \| Used \| Desc` |
| **Specifications** | `Name \| File \| Used \| Key \| Props \| Size` |
| **Spec_Components** | `Name \| File \| Used \| Props \| Size` |
| **FN Processing** | `Name \| File \| Used \| Key \| Desc` |
| **Procedures (JSON)** (`cfg/app`) | `Name \| File \| Desc` *(Used 없음)* |
| **Service (App Configs)** (`cfg/service`) | `Name \| File \| Desc` *(Used 없음)* |

3. **Item Detail View**: 선택 항목의 전체 폭 단일 스크롤 영역으로 전환되어(Sidebar/Table 숨김) 카테고리별 메타데이터와 `--- Source Definition ---` 원문 소스(줄 번호 포함)를 표시합니다. `↑`/`↓`/`PgUp`/`PgDn`/`Home`/`End`로 스크롤하며 `ESC`/`q`로 Table List(이전 선택 위치 유지)로 돌아갑니다.

![knav-cmd Config Item Detail 화면](assets/knav-cmd/config-detail.png)

### 4) Channels — 채널 사용 현황 및 딕셔너리 (`4`)

![knav-cmd Channels 화면](assets/knav-cmd/channels.png)

- 상단 `[USED]`(기본) / `[ALL]` 탭으로 **현재 레이아웃에서 사용 중인 채널**과 **전체 채널 딕셔너리**를 전환할 수 있습니다 (`[` / `]` 키).
- 가동(`running`) 채널은 **노랑**, 미가동(`missed`) 채널은 **빨강**으로 표시되며, `/` 필터로 CHID·이름·타입·주소·레이아웃뿐 아니라 `running`/`missed` 상태 문자열로도 검색할 수 있습니다.
- 우측 `[Channel Detail]`은 긴 줄을 UTF-8 안전하게 줄바꿈(wrap)해 채널 정의 전체를 표시하며 `Tab`/`→`로 우측 패인 스크롤이 가능합니다. `Enter`를 누르면 `dict_channels.moon` 원문의 해당 채널(`^[번호]:` 헤더 색인) 줄로 바로 점프하며, Raw 뷰어 상태에서도 `F1`/`?`, `m`, `H`, `Tab`이 정상 동작합니다.

---

## 3. 공통 키 조작

| 키 | 동작 |
|---|---|
| `↑` / `↓` / `PgUp` / `PgDn` / `Home` / `End` | 목록·테이블 이동 및 상세/Raw 원문 스크롤 |
| `Enter` | 선택 항목 진입 (Table List / Item Detail / Raw 블록) · 그룹 펼침 |
| `1` – `4` | HOME에서 `Layouts` / `Processes` / `Config` / `Channels` 바로 가기 |
| `[` / `]` | `Channels` 화면 `[USED]` / `[ALL]` 탭 전환 |
| `/` | 실시간 필터 입력 (`ESC`로 필터 해제) |
| `s` | `Config` Table List 정렬 순환 (`default` / `name` / `used`) |
| `ESC` / `q` | 한 단계 뒤로 복귀 (Detail → Table → Sidebar → HOME; `←`는 뒤로가기 아님) |
| `H` | 어느 화면·모드에서나 `HOME` 대시보드로 즉시 이동 |
| `Ctrl+M` | 마우스 캡처 토글 (기본 **OFF**: 터미널 드래그 복사 바로 가능 / **ON**: `Shift+드래그`로 복사) |
| `m` / `F10` / 우클릭 | 컨텍스트 메뉴(`FloatingMenu`) 열기 |
| `F5` | 전체 데이터·`USED` 카운트·캐시 새로고침 |
| `F1` / `?` | 현재 화면 도움말 모달 열기/닫기 (Raw 뷰어 포함) |
| `Ctrl+Q` | 종료 확인 대화상자 |

---

## 4. 주의 및 참고

- **읽기·모니터링 안전 기본값 + 확인 토큰 게이트**: 조회 및 탐색 동작은 런타임에 영향을 주지 않습니다. 프로세스 제어(`r`/`k`/`x`)나 레이아웃 반영(`a` apply 후 `u`/`d`/`R`) 같은 변경 작업만 `confirmAction` 확인 토큰 입력을 거쳐 실행됩니다.
- **마우스 캡처 기본 OFF**: 실행 시 터미널 마우스 캡처가 꺼져 있어 마우스 드래그로 텍스트를 바로 복사할 수 있습니다. 우클릭 메뉴 등이 필요할 때는 `Ctrl+M`으로 캡처를 켤 수 있으며(켠 상태에서는 `Shift+드래그`로 복사), 상태 표시줄에 현재 상태가 안내됩니다.
- HOME 대시보드의 리소스 시계열은 메모리 내 링 버퍼만 사용하므로 별도 디스크 파일을 남기지 않습니다.
