# kc doctor — PMR 설치 상태 종합 진단 (v0.1.4)

`kc doctor` 는 현재 머신에 구축된 PMR 환경의 설정 정합성과 구동 상태를 **읽기 전용**으로 분석·진단하는 명령입니다. 파일·프로세스·공유메모리 플래그를 일절 수정하지 않으며, **`kuanta.qp` 자체 코드 + LuaJIT 만으로 구동 (외부 python·외부 luarocks 배터리 의존 없음, 자체 JSON encoder/decoder 및 `/proc`·`/sys`·`/etc` 직접 스캔)** 합니다.

```bash
kc doctor               # 요약 텍스트 진단 (상단 VERDICT / Summary / Issues)
kc doctor detail        # 누락 프로세스, IPv6, 가상 NIC 포함 IPC/채널 전체 목록
kc doctor json:true     # JSON 출력 (kc key:value 형식)
kc doctor help          # 도움말 출력
```

- `stdout` 이 TTY가 아닌 경우(파이프·리다이렉트) ANSI 색상은 자동으로 꺼집니다.
- `env.moon`, `channel_dictionary.json`, `fvt`, `GVAR`, `live_proc.py`, `/dev/shm`, `/dev/mqueue`, `ip` 등이 없거나 접근할 수 없어도 크래시하지 않고 `N/A` / `UNKNOWN` / `note` 로 안전하게 표시합니다.

## 1. 종합 판정 (`VERDICT` / `Summary` / `Issues`)

출력 최상단에 종합 판정(`OK` / `WARN` / `FAIL`), 항목별 개수(`Summary: PASS=<n> WARN=<n> FAIL=<n>`), 문제 목록(`Issues`, `FAIL` 우선)이 먼저 표시됩니다.

| 점검 ID | 내용 | 판정 기준 |
|---|---|---|
| `env_file` | `cfg/env.moon` 존재·로드 여부 | 누락/로드 오류 → `FAIL` |
| `env_consistency` | `env` 하위 전체 key:value 정합성 | `UNKNOWN` 또는 `PROD`↔`DEV/TEST` 혼재 → `WARN` (동일 운영 `prod`/`prod_dome1` → `PASS`) |
| `layout_load` | 활성 레이아웃 파일 로드/`discover_all_procs` | 누락/로드 오류 → `FAIL` |
| `process_missed` | 활성 레이아웃 대상 중 미기동 프로세스 | `missed > 0` → `FAIL` |
| `process_unmanaged` | 활성 레이아웃 외 실행 프로세스(`recv2r` 제외) | `unmanaged > 0` → `WARN` |
| `channels_recv2r` | USED 채널 `recv2r` 구동 상태 | `off_count >= 1` → **`FAIL`** (`0` → `PASS`, 프로세스 스캔 불가 시 `WARN`) |
| `emit_consistency` | PMR ↔ KQP 송출 플래그 일관성 | 불일치(`ON` vs `OFF`) 또는 둘 다 `UNKNOWN` → `WARN` (Active-Standby 특성상 양쪽 `OFF` 는 정상 `PASS`) |
| `version` | 바이너리/스크립트 버전 확인 | `N/A` → `WARN` |
| `ipc_mqueue` | `/dev/mqueue` `QSIZE` 적체·IPC 디렉토리 접근 | `QSIZE > max(64KB, MaxMsgsize × 0.1%)` 또는 읽기 불가 큐 존재 → `WARN` (빈 큐 80B 는 `PASS`) |
| `ipc_missing` | 실행 중 프로세스 큐·KQP SHM 누락 | 기본 큐(`vnt.<app>.<inst>`), `recv2r` 대상 큐, `kqp` SHM(`QpMemName1`/`3`) 누락 → `WARN` |
| `nics` | `env.moon` `host:*` IP ↔ NIC 대조 | `DOWN` NIC 또는 미존재 IP → `WARN` (`0.0.0.0` 제외, `127.0.0.1`/`lo` 정상, IP 조회 실패 시 확인 불가) |
| `hardware_mem` | 가용 메모리 비율 | `< 10%` 또는 조회 불가 → `WARN` |

## 2. 8개 진단 섹션

| # | 섹션 | JSON 키 | 내용 |
|---|---|---|---|
| 1 | Version | `version_info` | `doctor_version`(`0.1.4`), 바이너리 버전(`fvt.ev_get_version!` 또는 `VERSION`), 스크립트 버전(`GVAR.RSCRVERSION` 또는 `CHANGELOG.md` 최상단), `detail`/JSON 시 `dbisam_buf_size`/`mq_msg_size` |
| 2 | `env.moon` | `env` | `env` 하위 **모든** key:value 동적 파싱(`inbound`, `outbound`, 나머지 이름순) + 키별 판정(`PROD`/`DEV/TEST`/`UNKNOWN`), `env_mode`, `env_values`/`env_entries`, `node`/`nodeset`, `hostname`, `homedir`(`$v17`), `services` |
| 3 | Active Layouts & Procs | `layouts` | `airdy` 의 `layout_env.moon`, `pmr_layout_discover.moon` + **순수 LuaJIT `/proc` 직접 스캔**(`v17=` 정확 매칭, `python3`/`live_proc.py` 미사용). 레이아웃별 예상/구동 프로세스 수, 상태(`OK`/`PARTIAL`/`DOWN`/`EMPTY`), 누락·unmanaged 목록 |
| 4 | Installed NICs | `nics` | `/sys/class/net/*` 직접 읽기 + 선택적 FFI `getifaddrs` IPv4 조회 + `env.moon` `host:*` IP 교차 확인. 기본 모드는 물리/`bond*`/VLAN/`host:*` NIC 만 표시하고 `veth*` 등 가상 NIC 숨김 개수 표시(`detail`/JSON 은 전체) |
| 5 | H/W & OS | `hardware` | `/etc/os-release` `PRETTY_NAME` + `/proc/sys/kernel/{ostype,osrelease}`(폴백 `/proc/version`), `/proc/cpuinfo`, `/proc/meminfo`, `/proc/sys/kernel/hostname`, `/proc/uptime` |
| 6 | Emittable Status | `emit` | **PMR**(`class_service_runtime` → `GVAR.svcruntime\load!` → `isEmittable!`) 및 **KQP**(`_G.PLOG` 임시 리다이렉트 후 `class_hashmem`/`lqp_cli`) 송출 플래그 읽기 전용 조회. **`ON`=초록 / `OFF`=빨강** (Active-Standby 특성상 `OFF` 자체는 오류 아님) |
| 7 | Linked IPC | `ipc` | `/dev/shm` 및 `/dev/mqueue` 엔트리 수, 이름, 크기, 수정시각(`YYYY-MM-DD HH:MM:SS`). 기본 모드는 최대 20건, `detail`/JSON 은 전체 |
| 8 | USED Channels | `channels` | 활성 레이아웃의 `recv2r`/`inbounds`/`inbound` 와 `cfg/channel_dictionary.json`, `/proc` 의 `recv2r.<chid>` 구동 여부를 교차해 `used_count`/`on_count`/`off_count` 및 채널별 `ON`/`OFF` 표시 |

## 3. 하단 총평 (`Final Summary`) 및 텔레메트리 JSON

- 텍스트 출력 최하단에 **`=== Final Summary (총평) ===`** 블록이 출력됩니다:
  - `FAIL > 0`: 빨강 **`FAIL List:`** 아래에 `FAIL` 항목만 따로 리스팅해 즉시 문제를 파악할 수 있습니다.
  - `FAIL == 0`: 초록 대형 **`OKAY`** 배너 + `VERDICT: OKAY` (`WARN > 0` 이면 `(N warning(s))` 병기).
- **`json:true` 텔레메트리 JSON**: 외부 `dkjson` 없이 자체 내장 JSON 인코더로 단일 JSON 을 출력하며, 최상위에 `ok` (`summary.fail == 0` 불리언) 와 `fails` (`FAIL` 항목 배열) 필드를 포함합니다.

```json
{
  "version": "0.1.4",
  "ok": true,
  "verdict": "WARN",
  "summary": { "pass": 9, "warn": 2, "fail": 0 },
  "checks": [ { "id": "env_file", "name": "...", "status": "PASS", "message": "..." } ],
  "issues": [ { "id": "...", "name": "...", "status": "WARN", "message": "..." } ],
  "fails": [],
  "version_info": {},
  "env": {},
  "layouts": {},
  "nics": [],
  "hardware": {},
  "emit": {},
  "ipc": {},
  "channels": {}
}
```

## 4. 주의사항

- **읽기 전용 & 무외부의존**: `inject2` 나 `emit_state_*.json` 생성/삭제를 절대 수행하지 않으며, `python3`/`live_proc.py`/`io.popen`/`dkjson` 의존이 없습니다 (`kuanta.qp` 자체 + LuaJIT 만 사용). 실시간 PMR 프로세스 메모리 플래그까지 확인하려면 `kc set-emit status` 를 사용하세요.
- **권한**: 다른 사용자가 실행한 프로세스는 `/proc` 접근 권한 때문에 건너뛸 수 있으며, 이 경우 `note` 에 함께 표기됩니다.
- **버전 관리**: `data/escr/doctor.moon` 상단 `VERSION = '0.1.4'` (기능 갱신 시 `+0.0.1`).
