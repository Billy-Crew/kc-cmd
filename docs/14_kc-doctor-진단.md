# kc doctor — PMR 설치 상태 진단 (v0.1.4)

kc doctor 는 PMR 서버의 설정 정합성과 구동 상태를 한 번에 진단합니다.

## 실행 및 옵션

```bash
kc doctor               # 요약 진단 (상단 VERDICT / Summary / Issues)
kc doctor detail        # 누락 프로세스, IPv6, 가상 NIC 포함 IPC/채널 전체 목록
kc doctor json:true     # JSON 출력
kc doctor help          # 도움말 출력
```

파이프나 리다이렉트처럼 TTY가 아닌 출력에서는 ANSI 색상이 자동으로 꺼집니다.

## 종합 판정

출력 맨 위에 종합 판정(`OK` / `WARN` / `FAIL`), 항목별 개수(`Summary`), 문제 목록(`Issues`, `FAIL` 우선)이 표시됩니다.

| 점검 항목 | 확인 내용 | 판정 기준 |
|---|---|---|
| `env_file` | `cfg/env.moon` 로드 여부 | 누락·오류 → `FAIL` |
| `env_consistency` | `env` 하위 키 값 일관성 | `UNKNOWN` 또는 `PROD`↔`DEV/TEST` 혼재 → `WARN` (운영끼리는 `PASS`) |
| `layout_load` | 활성 레이아웃 파일 로드 | 누락·오류 → `FAIL` |
| `process_missed` | 활성 레이아웃 중 미기동 프로세스 | 1개 이상 미기동 → `FAIL` |
| `process_unmanaged` | 활성 레이아웃 외 실행 프로세스 (`recv2r` 제외) | 1개 이상 → `WARN` |
| `channels_recv2r` | 사용 중인 채널의 `recv2r` 구동 상태 | `OFF` 1개 이상 → `FAIL`, `0`개 → `PASS` (확인 불가 → `WARN`) |
| `emit_consistency` | PMR ↔ KQP 송출 플래그 비교 | 불일치 또는 둘 다 `UNKNOWN` → `WARN` (양쪽 `OFF`는 `PASS`) |
| `version` | 바이너리·스크립트 버전 확인 | `N/A` → `WARN` |
| `ipc_mqueue` | `/dev/mqueue` 적체 및 접근 여부 | `QSIZE > max(64KB, MaxMsgsize × 0.1%)` 또는 읽기 불가 → `WARN` |
| `ipc_missing` | 실행 중 프로세스의 기대 큐·KQP 공유메모리 누락 | 누락 있음 → `WARN` |
| `nics` | `env.moon`의 `host:*` IP와 NIC 대조 | `DOWN` 또는 미배정 IP → `WARN` (`0.0.0.0` 제외, `127.0.0.1`/`lo` 정상) |
| `hardware_mem` | 가용 메모리 비율 | `10%` 미만 또는 조회 불가 → `WARN` |

## 진단 섹션

| # | 섹션 | JSON 키 | 내용 |
|---|---|---|---|
| 1 | Version | `version_info` | doctor·바이너리·스크립트 버전 (`detail`/JSON은 버퍼 크기 포함) |
| 2 | `env.moon` | `env` | `env` 하위 키·값과 모드(`PROD`/`DEV/TEST`/`UNKNOWN`), `node`/`nodeset`, `hostname`, `homedir`, `services` |
| 3 | Active Layouts & Procs | `layouts` | 레이아웃별 예상/구동 수와 상태(`OK`/`PARTIAL`/`DOWN`/`EMPTY`), 누락·미등록 목록 |
| 4 | Installed NICs | `nics` | NIC 상태, MTU, IP, MAC, `host:*` 매핑 확인. 기본은 물리/`bond*`/VLAN/`host:*` NIC만 표시하고 가상 NIC는 `detail`에서 표시 |
| 5 | H/W & OS | `hardware` | OS 버전, CPU 코어 수, 메모리(가용/전체), 호스트명, uptime |
| 6 | Emittable Status | `emit` | PMR·KQP 송출 플래그 (`ON`=초록, `OFF`=빨강, `UNKNOWN`=노랑) |
| 7 | Linked IPC | `ipc` | `/dev/shm`·`/dev/mqueue` 항목 수와 목록 (기본 최대 20건, `detail`/JSON은 전체) |
| 8 | USED Channels | `channels` | 활성 레이아웃에서 쓰는 채널의 `ON`/`OFF` 상태와 집계 |

## 하단 총평 및 JSON 출력

텍스트 출력 맨 아래 `=== Final Summary (총평) ===` 블록에서 최종 결과를 바로 확인할 수 있습니다.

- `FAIL > 0`: 빨간 `FAIL List:` 아래에 `FAIL` 항목만 표시
- `FAIL == 0`: 초록 `OKAY` 배너와 `VERDICT: OKAY` 표시 (`WARN`이 있으면 개수 병기)

`json:true` 출력 예시:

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

`ok`는 `FAIL`이 없을 때 `true`이며, `fails`에는 `FAIL` 항목만 담깁니다.

## 주의사항

- Active-Standby 구성에서는 Standby 서버의 송출이 `OFF`여도 정상입니다. `ON`/`OFF` 불일치만 `WARN`으로 표시합니다.
- `kc doctor`의 PMR 송출 값은 파일 기준입니다. 실행 중인 각 프로세스의 메모리 송출 값까지 확인하려면 `kc set-emit status`를 사용하세요.
- 다른 사용자가 실행한 프로세스는 권한 때문에 목록에서 빠질 수 있으며, 해당 안내는 출력의 `note`에 표시됩니다.
- 일부 파일·권한·네트워크 정보에 접근하지 못해도 `N/A` 또는 `UNKNOWN`으로 표시하고 계속 진행합니다.
