# Airdy 샌드박스와 수속

이 문서는 `airdy` CLI(`airdy/bin/airdy`)의 서브커맨드, 환경변수, 노드 프로파일 규약을 기술한다. `airdy`의 인터페이스 표면은 CLI, REST, MCP 세 가지가 있으나 본 문서는 CLI만 다룬다. REST 및 MCP 표면은 별도 문서에서 기술한다.

## 1. airdy 개요

`airdy`는 다음 역할을 수행한다.

| 역할 | 서브커맨드 | 설명 |
|------|-----------|------|
| 읽기 전용 조회 | `show` | 현재 상태 조회. 쓰기 없음. |
| 격리 샌드박스 실행 | `sandbox` | OS 네임스페이스 샌드박스 내에서 `$v17` 프로세스를 기동·정지·조회. |
| 라이브 `$v17` 프로세스 제어 | `live` | 실제 `$v17` 트리의 프로세스를 계획·적용. 기본 dry-run. |
| 증적 샘플링·슬라이스·피드·테스트 | `audit`, `slice`, `test` | 외부 증적 샘플링, 슬라이스 추출, 피드 투입, 테스트 실행. |

모든 서브커맨드는 `airdy <subcommand> ...` 형식으로 호출한다.

## 2. sandbox

격리된 샌드박스에서 `$v17` 프로세스를 기동·정지·조회한다. 샌드박스는 노드 프로파일(`cfg/nodes/<node>/`)을 기반으로 구성된다.

### 2.1 서브커맨드

| 서브커맨드 | 문법 |
|-----------|------|
| `up` | `airdy sandbox up <name> [--node NODE]` |
| `run` | `airdy sandbox run <name> -- <cmd...>` |
| `start` | `airdy sandbox start <node>` |
| `stop` | `airdy sandbox stop <node>` |
| `restart` | `airdy sandbox restart <node>` |
| `ps` | `airdy sandbox ps <node> [--json]` |
| `ls` | `airdy sandbox ls` |
| `info` | `airdy sandbox info <name>` |
| `down` | `airdy sandbox down <name>` |
| `feed` | `airdy sandbox feed <node> <prefix> <date> [options]` |

### 2.2 start

`start`는 다음 순서로 프로세스를 기동한다.

1. `kc compile_config` 게이트를 통과해야 한다.
2. Stage 1: `subsequent`, `capo`, `qdb` 및 기타 프로세스를 기동한다.
3. Stage 2: `pmr`을 기동한다.
4. Stage 3: `kqp`를 기동한다.

각 단계는 순차적으로 진행되며, 프로세스별 readiness는 `/vnt.<app>.<inst>*` 큐 또는 `Q (/vnt.` 로그 폴링으로 확인한다. readiness 대기 상한은 `AIRDY_READY_TIMEOUT`(기본 10초)이다.

로그는 `$SBX/log/*.out`에 기록되며, `AIRDY_LOG_MAX_BYTES`(기본 20MB) 임계 도달 시 로테이션하고 `AIRDY_LOG_KEEP`(기본 3)개를 보관한다.

### 2.3 stop

`stop`은 다음 절차로 프로세스를 정지한다.

1. `run/ns.ipc` inode 또는 `v17=<sbx>\0` 정확 일치로 대상 프로세스를 식별한다.
2. `SIGTERM`을 전송하고 `AIRDY_STOP_TIMEOUT`(기본 5초) 동안 대기한다.
3. 대기 후에도 잔존하면 `SIGKILL`로 에스컬레이션하며, 결과에 `escalated`를 표기한다.
4. 정지 후 `ps`로 잔존 프로세스가 0인지 검증하며, 결과에 `remaining`을 표기한다.

### 2.4 ps --json

`ps --json`은 다음 필드를 출력한다.

| 필드 | 설명 |
|------|------|
| `app_inst` | 애플리케이션 인스턴스 식별자 |
| `pid` | 프로세스 ID |
| `uptime_sec` | 기동 후 경과 초 |
| `rss_kb` | 상주 메모리(KB) |
| `last_log` | 마지막 로그 라인 |
| `cmd` | 실행 커맨드라인 |
| `count` | 매칭된 프로세스 수 |
| `queues` | 관련 큐 목록 |

### 2.5 ls

`ls`는 다음 필드를 출력한다.

| 필드 | 설명 |
|------|------|
| `name` | 샌드박스 이름 |
| `node` | 노드 프로파일 이름 |
| `state` | 샌드박스 상태 (`running` \| `up` \| `down`) |
| `readiness` | `ready` \| `starting` \| `failed` \| `stopped` |
| `procs` | 프로세스 수 |
| `holder_pid` | 네임스페이스 홀더 PID |
| `ipc_ns` | IPC 네임스페이스 |
| `started_at` | 기동 시각 |
| `uptime_sec` | 경과 초 |
| `dlog_bytes` | `data/dlog` 디렉터리 크기(바이트) |

## 3. live

실제 `$v17` 트리의 프로세스를 계획·적용한다. 샌드박스와 달리 네임스페이스를 사용하지 않는다.

### 3.1 문법

```
airdy live <up|down|ps|restart> <node> [--apply] [--json]
```

### 3.2 기본 dry-run

`--apply`를 지정하지 않으면 계획만 출력하며, 쓰기·기동·종료를 수행하지 않는다. 계획 출력은 다음 필드를 포함한다.

| 필드 | 설명 |
|------|------|
| `to_start` | 기동 대상 프로세스 목록 |
| `already_running` | 이미 실행 중인 프로세스 목록 |
| `to_stop` | 종료 대상 프로세스 목록 |

실제 변경은 `--apply`를 지정해야 수행된다.

### 3.3 프로세스 식별

`live`는 네임스페이스 없이 다음 조건으로 프로세스를 식별한다.

- `/proc/<pid>/environ`에서 `v17=<realpath>\0` 정확 일치. prefix 매칭은 금지한다.
- `/proc/<pid>/cmdline`에서 `vapp -n <app> <inst>` 대조.

### 3.4 기동 순서

Stage 1 → Stage 2 → Stage 3 순서로 `setsid`로 기동한다. 각 프로세스는 `/vnt.*` readiness를 폴링하며, 대기 상한(10초) 초과 시 `exit 1`로 종료한다.

### 3.5 로그 경로

로그는 `$v17/log/airdy_live.<app>.<inst>.out`에 기록되며, 20MB × 3 로테이션을 적용한다.

### 3.6 down --apply

`down --apply`는 `SIGTERM` 전송 후 5초 대기, 잔존 시 `SIGKILL`로 에스컬레이션한다. 큐는 남기며 `mq_unlink`를 수행하지 않는다.

### 3.7 사용 예

```bash
airdy live ps LOCAL --json
airdy live up <node>
airdy live up <node> --apply
```

## 4. 노드 프로파일

노드 프로파일은 `cfg/nodes/<node>/` 디렉터리에 위치한다.

| 파일 | 필수 여부 | 설명 |
|------|----------|------|
| `env.moon` | 필수 | 노드 환경 설정 |
| `cnvt_msg.moon` | 필수 | 메시지 변환 설정 |
| `capo.moon` | 선택 | `capo` 관련 설정 |

예약어 `LOCAL`은 현재 `$v17/cfg/env.moon` 및 `$v17/cfg/cnvt_msg.moon`을 사용함을 의미한다.

## 5. 환경변수

| 변수 | 설명 | 기본값 |
|------|------|--------|
| `AIRDY_V21_OUT` | v21 바이너리/라이브러리(`vapp`, `kc`) 경로 오버라이드 | (없음) |
| `AIRDY_READY_TIMEOUT` | 기동 readiness 대기 상한(초) | `10` |
| `AIRDY_STOP_TIMEOUT` | 정지 시 `SIGTERM`→`SIGKILL` 대기 상한(초) | `5` |
| `AIRDY_LOG_MAX_BYTES` | 로그 로테이션 임계 크기(바이트) | `20971520` (20MB) |
| `AIRDY_LOG_KEEP` | 보관할 로테이션 로그 수 | `3` |
| `AIRDY_SAMPLE_DLOG` | 외부 증적 샘플(`ksc_20261211.audit` 등) 디렉터리 | (없음) |

## 6. 테스트 및 보조 도구

### 6.1 test

```bash
airdy test <suite|pure|changed|quick|full> [--json|--tap] [--keep-sandbox]
```

테스트 스위트, `pure` 모드, 또는 단일 공유 샌드박스를 재사용하는 `changed`·`quick`·`full` 모드를 실행한다. `--json` 또는 `--tap`으로 출력 형식을 지정하며, `--keep-sandbox`는 테스트 후 샌드박스를 보존한다.

```bash
airdy test pure --json
airdy test changed
airdy test quick
airdy test full
```

### 6.2 audit sample

```bash
airdy audit sample <prefix> <date> <prefix2> [<date2>] [options]
```

외부 증적 샘플을 샘플링한다. `AIRDY_SAMPLE_DLOG` 디렉터리를 소스로 사용한다.

```bash
airdy audit sample ksc 20261211 ksc 20261212
```

### 6.3 slice

```bash
airdy slice --src <증적접두어> --out <디렉터리> [필터]
```

`airdy/runner/slice_audit.moon`을 통해 증적에서 지정 구간을 잘라 테스트 픽스처를 생성한다.

```bash
airdy slice --src $AIRDY_SAMPLE_DLOG/ksc_20261211.audit --out /tmp/slice_out
```

### 6.4 sandbox feed

```bash
airdy sandbox feed <node> <prefix> <date> [options]
```

샌드박스 노드에 피드를 투입한다.

```bash
airdy sandbox feed <node> ksc 20261211
```

### 6.5 kqp feed

```bash
airdy kqp feed <node> <prefix> <date> [options]
```

`kqp` 노드에 피드를 투입한다.

```bash
airdy kqp feed <node> ksc 20261211
```

## 7. 주의사항

- 운영 노드에서 `--apply`를 사용하기 전에 노드 역할 및 권한을 확인한다.
- 사전 확인은 `live`의 dry-run 또는 `ps`로 수행한다.
- `live`의 기본 동작은 dry-run이며, 실제 변경은 `--apply`를 명시해야 수행된다.
- `sandbox stop` 및 `live down --apply`는 `SIGTERM` 후 `AIRDY_STOP_TIMEOUT` 경과 시 `SIGKILL`로 에스컬레이션한다.

## 관련 문서

- [초기 설정과 점검](03_초기-설정과-점검.md)
- [증적 조회와 재생](07_증적-조회와-재생.md)
