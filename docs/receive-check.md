# Receive-Check 사용 가이드

**Receive-Check**는 IPv4 unicast 및 multicast UDP 패킷을 터미널에서 실시간으로 수신하고 내용을 확인하는 **독립 실행형 TUI 도구**입니다.
`kc` 명령어의 하위 명령이 아니라 **별도 실행 파일**(`receive-check` / `receive-check.exe`)로 배포·실행합니다.

!!! note "배포 안내"
    실행 파일은 **승인된 배포 채널**을 통해 내려받으세요. 압축을 푼 뒤 별도 설치 과정 없이 바로 실행할 수 있습니다.

---

## 1. 실행 방법

### Linux
```bash
chmod +x receive-check
./receive-check
```

저장된 프로젝트를 바로 열려면 프로젝트 이름을 인자로 전달합니다.
```bash
./receive-check my-project
```

### Windows
명령 프롬프트(cmd) 또는 PowerShell에서 압축을 푼 폴더로 이동한 뒤 실행합니다.
```powershell
.\receive-check.exe
```

저장된 프로젝트를 바로 열 때:
```powershell
.\receive-check.exe my-project
```

실행하면 시작 화면(`Receive-Check`, 버전, 제작사 표기)이 잠시 표시되며 `Enter` 또는 `Esc`를 누르거나 약 2초가 지나면 자동으로 메인 화면으로 전환됩니다. 수신 대기 기능은 시작 화면 동안에도 백그라운드에서 동작합니다.

---

## 2. 설정 항목과 저장 위치

Receive-Check는 **세션/프로젝트 설정만 저장**하며, 수신한 UDP 데이터그램 내용은 디스크에 저장하지 않습니다.

### 세션 추가/수정 항목 (`a` / `e`)
| 항목 | 설명 | 기본값 |
|---|---|---|
| `name` | 세션 표시 이름 | `session-<번호>` |
| `mode` | 수신 모드 (`unicast` / `multicast`) | `unicast` |
| `bind_ip` | 바인딩할 로컬 IPv4 주소 | `0.0.0.0` |
| `port` | 수신 UDP 포트 (`1`~`65535`) | `5000` |
| `multicast_group` | 멀티캐스트 그룹 주소 (`224.0.0.0/4`, multicast 전용) | `239.0.0.1` |
| `interface_ip` | 수신 네트워크 인터페이스 IPv4 (multicast는 명시적 지정 필요) | `0.0.0.0` |
| `max_records` | 세션별 최대 보관 건수 (초과 시 오래된 항목부터 삭제) | `1000` |
| `max_bytes` | 세션별 최대 보관 바이트 (초과 시 오래된 항목부터 삭제) | `8388608` |
| `enabled` | 세션 활성화 여부 | 활성 |

### 프로젝트 파일 저장 위치
- **Linux**: `$XDG_CONFIG_HOME/udp-scope/projects/<프로젝트명>.toml` (미설정 시 `~/.config/udp-scope/projects/<프로젝트명>.toml`)
- **Windows**: `%APPDATA%\udp-scope\projects\<프로젝트명>.toml`

---

## 3. 키보드 조작

### 시작 화면
| 키 | 동작 |
|---|---|
| `Enter`, `Esc` | 메인 화면으로 전환 (약 2초 후 자동 전환) |
| `q`, `Q` | 종료 |

### 메인 화면
| 키 | 동작 |
|---|---|
| `↑` / `k`, `↓` / `j` | 수신 목록 이동 (최신 항목이 위) |
| `←` / `h`, `→` / `l`, `Tab` | 왼쪽 세션 목록 이동 (`전체` 포함) |
| `Enter` | 선택한 데이터그램 상세 보기(HEX/ASCII 고정 화면) |
| `a` / `A` | 세션 추가 |
| `e` / `E` | 선택한 세션 수정 (`전체` 제외) |
| `Del` / `d` / `D` | 선택한 세션 삭제 확인 (기본 선택: **Cancel**) |
| `n` / `N` | 새 프로젝트 생성 |
| `s` / `S` | 프로젝트 저장 |
| `o` / `O` | 저장된 프로젝트 열기 |
| `q` / `Q` / `Ctrl+C` | 종료 |

### 상세 보기(Inspect) 화면
| 키 | 동작 |
|---|---|
| `↑` / `k`, `↓` / `j` | 한 줄씩 스크롤 |
| `PageUp` / `PageDown` | 크게 스크롤 |
| `Esc` / `q` | 메인 화면으로 복귀 |

상세 보기 화면은 선택한 시점의 패킷에 고정되어 있으며, 그동안에도 백그라운드 수신은 계속됩니다.

---

## 4. 로컬 루프백(`127.0.0.1`) 연동 점검 예시

[Send-Checker](send-checker.md)와 함께 자신의 PC 내부(`127.0.0.1`)에서만 동작을 점검하는 예시입니다.

1. **Receive-Check**를 실행하고 `a`를 눌러 세션을 추가합니다.
   - `mode`: `unicast`
   - `bind_ip`: `127.0.0.1`
   - `port`: `15000` (사용 중이지 않은 임의 포트)
   - `enabled`: 활성
2. 별도 터미널에서 **Send-Checker**를 실행하고 `a`를 눌러 채널을 추가합니다.
   - `mode`: `unicast`
   - `dest_ip`: `127.0.0.1`
   - `port`: `15000`
   - `local_ip`: `127.0.0.1`
3. Send-Checker에서 추가한 채널이 `[x]`(선택됨) 상태인지 확인하고(미선택 시 `Space`로 선택), `Tab`으로 작성기로 이동해 `hello-loopback-test`를 입력합니다.
4. `F5`를 눌러 **1회 전송**합니다.
5. Receive-Check 목록에 `hello-loopback-test`가 표시되면 `Enter`를 눌러 HEX/ASCII 내용을 확인합니다.

---

## 5. 문제 해결

- **패킷이 보이지 않는 경우**
  - `mode`와 `port`가 송신 목적지와 일치하고, `bind_ip`가 수신 측 로컬/목적지 주소(또는 와일드카드 `0.0.0.0`)인지 확인하세요(송신 측 출발지 IP가 아님).
  - 멀티캐스트 수신 시 `interface_ip`에 실제 수신 인터페이스의 IPv4 주소를 명시적으로 지정해야 합니다.
  - OS 방화벽이나 보안 소프트웨어가 해당 UDP 포트를 차단하고 있는지 확인하세요.
- **포트 바인딩 오류**
  - 같은 포트를 다른 프로세스가 사용 중일 수 있습니다. 다른 포트로 변경해 다시 확인하세요.
- **이전 수신 기록이 사라진 경우**
  - 메모리 보호를 위해 `max_records` 또는 `max_bytes` 상한을 넘으면 오래된 데이터그램부터 자동으로 삭제됩니다.
