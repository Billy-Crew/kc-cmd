# Airdy 샌드박스와 수속

`airdy` 는 조회·샌드박스 실행 도구입니다. 서버 상태를 바꾸지 않고 설정과 서비스 상태를 조회하고, 절차를 격리된 샌드박스 내부에서 실행해 결과를 JSON 으로 받습니다.

!!! warning "사용 가능 버전"
    `airdy` 는 AI-READY / PBLOCK.preview 브랜치(`ai-ready` / `pblock`)에 있으며, main 릴리스에는 아직 포함되지 않습니다. 이 문서의 명령은 해당 브랜치 기준으로 작성했습니다.

실행 파일은 저장소의 `airdy/bin/airdy` 입니다. 아래 예시에서는 `airdy` 로 줄여 씁니다. 조회 명령의 표준 출력은 JSON 이고, 오류는 stderr 와 종료 코드로 전달됩니다.

## 명령어 총괄

| 명령 | 설명 |
|---|---|
| `airdy show <조회종류> [인자]` | 읽기 전용 조회. 종류는 아래 표 |
| `airdy sandbox up <name> [--overlay DIR]` | 샌드박스 루트 생성 |
| `airdy sandbox run <name> -- <cmd...>` | 격리 네임스페이스 내부에서 명령 실행 |
| `airdy sandbox down <name>` / `airdy sandbox info <name>` | 샌드박스 삭제 / 정보 조회 |
| `airdy slice --src <증적접두어> --out <디렉터리> [필터]` | 증적에서 구간만 잘라 테스트 픽스처 생성 |
| `airdy test <suite>` | 테스트 스위트 실행 |
| `airdy layout export\|import\|diff\|graph` | 레이아웃과 정준 JSON 변환·비교·그래프 출력 |
| `airdy stage new\|set-layout\|set-proc\|set-channel\|check\|patch` | 변경분 오버레이 스테이징과 검증 |
| `airdy catalog build\|check` | 절차 카탈로그 생성과 메타데이터 규칙 검증 |
| `airdy ipc req ...` | 샌드박스 내부 프로세스에 대한 동기 IPC 요청 |

## 읽기 전용 조회 (`airdy show`)

| 하위 명령 | 설명 |
|---|---|
| `show env` | 환경 설정(`env.moon`) 값 |
| `show layouts` / `show layout <NAME>` | 레이아웃 목록 / 단일 레이아웃 |
| `show channels` / `show channel <ID>` | 채널 사전 전체 / 단일 채널 |
| `show actions` / `show rules` / `show specs` | 액션·규칙·전문 종류 정의 |
| `show procs` | 레이아웃 프로세스 편성과 카탈로그 절차 |
| `show services` | 서비스별 절차·레이아웃·인스턴스 합성 뷰 |
| `show audit-files` / `show audit <파일> <SEQ> [COUNT]` | 증적 파일 목록 / 증적 레코드 조회 |

## 샌드박스

`airdy sandbox up` 은 독립 `$v17` 루트를 만들고 `unshare --user --map-root-user --net --ipc --mount` 로 네트워크·IPC·마운트를 격리합니다. 샌드박스 안에는 루프백 인터페이스만 존재하고, 전용 `/dev/mqueue`·`/dev/shm` 를 사용하며, 실행 가능 상태(`emittable`)가 `false` 로 초기화됩니다. 생성 시 엔진 버전 게이트(`binary.ver >= 1.8.8`)를 검사합니다.

```bash
SBX=$(airdy sandbox up my_exp)
SBX=$(airdy sandbox up my_exp --overlay airdy/samples/pblock_base)  # 샘플/스테이징 cfg 덮어쓰기
airdy sandbox run my_exp -- ./kc test env
airdy sandbox run my_exp -- ./vapp -n pmr s1_worker
airdy sandbox info my_exp
airdy sandbox down my_exp
```

## 절차 호출 (`airdy ipc req`)

샌드박스 내부에서 실행 중인 프로세스의 절차를 동기 호출합니다. 응답 대기 상한 내에 응답이 없으면 오류로 반환합니다.

```bash
airdy ipc req --sbx my_sbx --pmq jreq --to pmr.s1_worker \
  --method s1.echo_upper --json '{"text":"hi"}' --timeout 5
```

| 옵션 | 설명 |
|---|---|
| `--to <app>.<inst>` | 대상 프로세스 (필수) |
| `--method <이름>` | 호출할 절차 (필수) |
| `--sbx <name>` | 샌드박스 이름 |
| `--pmq <큐>` | 요청 큐. 기본 `jreq` |
| `--json <JSON>` | 요청 본문. 기본 `{}` |
| `--timeout <초>` | 응답 대기 상한. 기본 5 |

절차의 외부 노출 여부는 절차 카탈로그의 메타데이터(`expose`, `risk`, `side_effect`)로 결정됩니다. 위험 등급이 높은 제어성 절차는 조회·호출 목록에서 제외되고 노드 역할이 `prod`인 환경에서는 실행 경로 자체가 차단됩니다. 게이트 설정과 대상 절차 목록은 공개 문서에 밝히지 않으며 기본값은 차단입니다.

## 제한

- 샌드박스가 아닌 환경에서는 절차 실행과 쓰기 경로가 제공되지 않습니다.
- `--overlay` 로 지정하지 않은 한 샌드박스는 저장소의 현재 `cfg/` 를 사본으로 사용합니다. 원 저장소의 `cfg/` 는 변경되지 않습니다.
- 변경은 스테이징(`airdy stage`)에 누적하고 `airdy stage check` 의 5단계 검증(문법·레이아웃 스키마·충돌·카탈로그·샌드박스 드라이런)을 통과해야 합니다.

## 관련 문서

- [초기 설정과 점검](03_초기-설정과-점검.md) — `kc test`, `kc run-TEST`
- [증적 조회와 재생](07_증적-조회와-재생.md) — main 릴리스의 `kc audit-log`
