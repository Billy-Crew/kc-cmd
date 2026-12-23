# kc doctor — PMR 설치 상태 종합 진단 (v0.1.0)

`kc doctor` 는 현재 머신에 구축된 PMR 환경의 설정 정합성과 구동 상태를 **읽기 전용**으로 분석·진단하는 명령입니다. 파일·프로세스·공유메모리 플래그를 일절 수정하지 않습니다.

```bash
kc doctor               # 요약 텍스트 진단 (상단 VERDICT / Summary / Issues)
kc doctor detail        # 누락 프로세스, IPv6, IPC/채널 전체 목록 포함 상세 진단
kc doctor --json        # JSON 출력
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
| `env_consistency` | `env` ↔ `inbound_env`/`outbound_env` 정합성 | `PROD`↔`DEV/TEST` 충돌 → `FAIL`, `UNKNOWN` → `WARN` |
| `layout_load` | 활성 레이아웃 파일 로드/`discover_all_procs` | 누락/로드 오류 → `FAIL` |
| `process_missed` | 활성 레이아웃 대상 중 미기동 프로세스 | `missed > 0` → `FAIL` |
| `process_unmanaged` | 활성 레이아웃 외 실행 프로세스(`recv2r` 제외) | `unmanaged > 0` → `WARN` |
| `channels_recv2r` | USED 채널 `recv2r` 구동 상태 | `live_proc.py` 미가동 또는 OFF 채널 존재 → `WARN` |
| `emit_consistency` | PMR ↔ KQP 송출 플래그 일관성 | 불일치, `PROD` 에서 OFF, 또는 둘 다 `UNKNOWN` → `WARN` |
| `version` | 바이너리/스크립트 버전 확인 | `N/A` → `WARN` |
| `ipc_mqueue` | `/dev/mqueue` 적체·IPC 디렉토리 접근 | `size > 0` 큐 또는 접근 불가 → `WARN` |
| `nics` | non-loopback NIC 상태 | `UP` 상태 NIC 없음 → `WARN` |
| `hardware_mem` | 가용 메모리 비율 | `< 10%` 또는 조회 불가 → `WARN` |

## 2. 8개 진단 섹션

| # | 섹션 | JSON 키 | 내용 |
|---|---|---|---|
| 1 | Version | `version_info` | `doctor_version`(`0.1.0`), 바이너리 버전(`fvt.ev_get_version!` 또는 `VERSION`), 스크립트 버전(`GVAR.RSCRVERSION` 또는 `CHANGELOG.md` 최상단), `detail`/JSON 시 `dbisam_buf_size`/`mq_msg_size` |
| 2 | `env.moon` | `env` | `env_mode` (**`PROD` 일 때 `[PROD / 운영계]` 경고 강조 배지** / `DEV/TEST` / `UNKNOWN`), `env` 원문, `inbound_env`, `outbound_env`, `node`/`nodeset`, `hostname`, `homedir`, `services` |
| 3 | Active Layouts & Procs | `layouts` | `airdy` 의 `layout_env.moon`, `pmr_layout_discover.moon`, `live_proc.py --v17 <base> --json` 재사용. 레이아웃별 예상/구동 프로세스 수, 상태(`OK`/`PARTIAL`/`DOWN`/`EMPTY`), 누락·unmanaged 목록 |
| 4 | Installed NICs | `nics` | `ip -o link/addr show` 파싱 (폴백 `/sys/class/net/*`). `name`, `state`, `mtu`, `ipv4`, `ipv6`(`detail`/JSON), `mac` |
| 5 | H/W & OS | `hardware` | `/etc/os-release` `PRETTY_NAME` + `uname -sr`, `nproc`(폴백 `/proc/cpuinfo`), `/proc/meminfo`, `hostname`, `/proc/uptime` |
| 6 | Emittable Status | `emit` | **PMR**(`class_service_runtime` → `GVAR.svcruntime\load!` → `isEmittable!`) 및 **KQP**(`_G.PLOG` 임시 리다이렉트 후 `class_hashmem`/`lqp_cli`) 송출 플래그 읽기 전용 조회 |
| 7 | Linked IPC | `ipc` | `/dev/shm` 및 `/dev/mqueue` 엔트리 수, 이름, 크기, 수정시각(`YYYY-MM-DD HH:MM:SS`). 기본 모드는 최대 20건, `detail`/JSON 은 전체 |
| 8 | USED Channels | `channels` | 활성 레이아웃의 `recv2r`/`inbounds`/`inbound` 와 `cfg/channel_dictionary.json`, `live_proc.py` 의 `recv2r.<chid>` 구동 여부를 교차해 `used_count`/`on_count`/`off_count` 및 채널별 `ON`/`OFF` 표시 |

## 3. 출력 JSON 구조 (요약)

```json
{
  "version": "0.1.0",
  "verdict": "WARN",
  "summary": { "pass": 9, "warn": 2, "fail": 0 },
  "checks": [ { "id": "env_file", "name": "...", "status": "PASS", "message": "..." } ],
  "issues": [ { "id": "...", "name": "...", "status": "WARN", "message": "..." } ],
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

- **읽기 전용**: `inject2` 나 `emit_state_*.json` 생성/삭제를 절대 수행하지 않습니다. 실시간 PMR 프로세스 메모리 플래그까지 확인하려면 `kc set-emit status` 를 사용하세요.
- **권한**: 다른 사용자가 실행한 프로세스는 `live_proc.py` 가 `/proc/<pid>/environ` `PermissionError` 로 건너뛸 수 있으며, 이 경우 `note` 에 함께 표기됩니다.
- **버전 관리**: `data/escr/doctor.moon` 상단 `VERSION = '0.1.0'` (기능 갱신 시 `+0.0.1`).
