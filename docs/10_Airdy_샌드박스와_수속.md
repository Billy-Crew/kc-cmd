# Airdy 샌드박스와 수속

`airdy` 는 조회·샌드박스 실행 도구입니다. 서버 상태를 바꾸지 않고 서비스 상태를 조회하고, `cfg/` 에 정의한 수속(procedure)을 격리된 샌드박스 루트에서 실행해 결과를 JSON 으로 받습니다.

!!! warning "사용 가능 버전"
    `airdy` 는 AI-READY / PBLOCK.preview 브랜치(`kuanta.qp` 의 `ai-ready` / `pblock`)에 있으며, main 릴리스에는 아직 포함되지 않습니다. 이 문서의 명령은 해당 브랜치 체크아웃 기준으로 작성했습니다.

실행 파일은 저장소 루트의 `airdy/bin/airdy` 입니다. 아래 예시에서는 `airdy` 로 줄여 씁니다. 모든 명령의 표준 출력은 JSON 이고, 오류는 stderr 와 종료 코드로 전달됩니다.

## 수속 호출

```bash
airdy sandbox run <sbx_name> \
  --procedure <절대.이름.수속> \
  --input-json '<JSON>' \
  --dry-run false
```

| 옵션 | 설명 |
|---|---|
| `--procedure <이름>` | 호출할 수속. `cfg/app/` 아래 정의된 절대 이름 |
| `--caller <식별자>` | 호출자 식별자. 증적에 `caller` 로 기록 |
| `--correlation-id <값>` | 추적 식별자. 증적에 기록 |
| `--input-json <JSON>` / `--input-file <path>` | 수속 입력. 기본 `{}` |
| `--dry-run <true\|false>` | 모의 실행 여부. 기본 `true`. 실제 실행하려면 `--dry-run false` |

실행 결과는 stdout JSON 에 `result` 필드로 들어옵니다. 호출자가 대기할 수 있는 응답 대기 경로(processor IPC)가 연결된 경우에만 결과를 반환하고, 아니면 타임아웃 후 `accepted` 로 반환합니다.

## 샌드박스 관리

| 명령 | 설명 |
|---|---|
| `airdy sandbox up <name> [--overlay <dir>] [--cpu N] [--mem NM] [--net none]` | 격리 루트 생성. `--overlay` 로 추가 설정 트리 적용 |
| `airdy sandbox down <name>` | 샌드박스 제거 |
| `airdy sandbox info <name> --procedure <절대.이름.수속>` | 수속 정의와 입력 스키마 조회 |

샌드박스 내부에서는 파일 시스템이 격리 루트 기준으로 바뀌고(`chroot`) `AIRDY_SANDBOX=1` 환경 변수가 설정됩니다.샌드박스가 아닌 일반 실행 환경에서 수속이 샌드박스 전용 경로를 사용하려 하면 거부됩니다.

## 상태 조회

서버 상태를 변경하지 않는 조회 명령입니다.

| 명령 | 설명 |
|---|---|
| `airdy show ps` | 서비스 프로세스 목록 |
| `airdy show stat` | 시스템 상태 (메모리·디스크) |
| `airdy show proc <이름>` | 프로시저 등록 정보 |
| `airdy show queue` | IPC 큐 대기열 |
| `airdy show cfg` | 환경 설정 요약 |
| `airdy show audit [n]` | 최근 증적 n건 |
| `airdy layout check \| show <layout> [service]` | 레이아웃 검증·조회 |
| `airdy catalog check` | 수속 카탈로그 검증 |
| `airdy audit export --out <dir> --verify` | 증적 내보내기·해시 체인 검증 |
| `airdy test` | 회귀 시험 묶음 실행 |

## 수속 간 요청 (IPC)

```bash
airdy ipc req <service> <수속이름> [JSON] [--sync] [--timeout <ms>]
```

대상 서비스에서 수속을 호출합니다. 대상이 샌드박스 내부이고 호출자가 대기자(`pmr_agent`)인 경우에만 결과가 되돌아옵니다. 그 외에는 접수(`accepted`)만 반환합니다.

## 샌드박스에서 보이는 환경 변수

수속 코드 내부에서는 샌드박스 여부와 통신 정보를 환경 변수로 확인합니다.

| 변수 | 내용 |
|---|---|
| `AIRDY_SANDBOX` | 샌드박스 내부에서 `1` |
| `PMR_AGENT_IPC` | 응답 대기용 IPC 페이로드 (JSON) |
| `PMR_AGENT_IPC_WAIT_MS` | 응답 대기 상한(밀리초) |
| `PMR_CALLER_ID` / `PMR_CORRELATION_ID` | 호출자·추적 식별자 |

## 제한

- 호출 가능한 수속은 허용 목록으로 제한됩니다. 허용되지 않은 수속은 거부됩니다.
- 운영 영향이 큰 단계의 수속은 별도 게이트로 차단됩니다. 게이트 설정과 대상 수속 목록은 문서화하지 않으며, 기본값은 차단입니다.
- 실제 실행(`--dry-run false`)에는 호출자 식별자가 필요합니다.
- 모든 실행은 샌드박스 전용 증적에 기록되며, 실행·거부·오류가 같은 레코드에서 구분됩니다. 증적은 해시 체인으로 연결되어 사본 변경 여부를 검증할 수 있습니다.

## 관련 문서

- [초기 설정과 점검](03_초기-설정과-점검.md) — `kc test`, `kc run-TEST`
- [증적 조회와 재생](07_증적-조회와-재생.md) — main 릴리스의 `kc audit-log`
