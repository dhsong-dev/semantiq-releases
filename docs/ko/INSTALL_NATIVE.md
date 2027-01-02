# Docker 없이 설치 (Linux systemd · Windows 서비스)

Docker를 쓸 수 없는 현장용입니다. 실행 파일 하나(`semantiq-api`)가 수집, OPC UA 서버, 히스토리안, 웹 화면을 모두 냅니다. Docker 배치(세 컨테이너, 한 컨테이너)는 그대로 쓸 수 있습니다.

| 묶음 | 내용 |
|---|---|
| `semantiq-<버전>-linux-x86_64.tar.gz` | Linux 기본(glibc 2.34 이상: Debian 12, Ubuntu 22.04+, RHEL·Rocky·Alma 9) |
| `semantiq-<버전>-linux-x86_64-musl.tar.gz` | 정적 빌드. glibc가 오래된 PC용(아래 §1.9) |
| `semantiq-<버전>-windows-x86_64.zip` | Windows 10/11, Server 2016 이상 |
| `SHA256SUMS-<버전>.txt` | 묶음의 SHA-256. 묶음 안에도 파일별 `SHA256SUMS` |

## 1. Linux (systemd)

### 1.1 설치

1. 묶음을 서버 PC에 복사합니다(인터넷 필요 없음).
2. `sha256sum -c SHA256SUMS-<버전>.txt --ignore-missing` → `OK`.
3. `tar xzf semantiq-<버전>-linux-x86_64.tar.gz && cd semantiq-<버전>-linux-x86_64`
4. `sudo ./install.sh` → 마지막에 `running`, 웹 주소, OPC UA 주소, 인증서 지문, 첫 master 비밀번호(새 설치만, 화면에 한 번)가 나옵니다.
5. 브라우저로 `https://<PC IP>:8443` → 자체 서명 경고를 넘기면 새 설치는 로그인 없이 전체 권한으로 열립니다. 납품 전에 설정 → 메뉴·권한 → 「로그인」을 「로그인 강제」로 바꾸고, 첫 비밀번호로 `master`에 로그인해 비밀번호를 바꿉니다. 놓쳤으면 `sudo cat /etc/semantiq/master-password.txt`. 잊은 비밀번호는 `semantiq-api account reset-password master`로 재설정합니다.

포트 바꾸기: `--http-port`, `--https-port`(0 = HTTPS 끔), `--opcua-port`, `--sqlgate-port`. 예: `sudo ./install.sh --opcua-port 4841`. 주어진 값만 `/etc/semantiq/semantiq.env`의 해당 줄(`API_BIND`의 포트, `SEMANTIQ_HTTPS_PORT`, `SEMANTIQ_OPCUA_PORT`, `SEMANTIQ_SQLGATE_PORT`)에 씁니다. 올리기에서도 주어진 것만 바꾸고 이전 파일은 `semantiq.env.bak`에 남깁니다. 웹 화면(설정 → OPC UA 「수신 주소」, SQL 접속 「포트」)에서 바꾼 OPC UA·SQL 접속 포트도 쓰입니다(재시작 뒤에도 유지). 그 뒤 설치 프로그램이나 트레이로 `SEMANTIQ_OPCUA_PORT`·`SEMANTIQ_SQLGATE_PORT`를 바꾸면 그 값이 다시 우선입니다. Docker 설치는 예전처럼 환경 변수가 우선입니다. 1024보다 작은 포트는 §1.4.

HTTPS 자체 서명 이름: PC 이름과 IPv4 주소는 첫 시작 때 저절로 들어갑니다. 더 넣기: `--tls-names 호스트명,IP` → `SEMANTIQ_TLS_NAMES`(포트와 같은 방식, §3.0).

포트 확인(새 설치만): 설치 전에 `ss -ltn`으로 쓸 포트가 비어 있는지 봅니다. 사용 중이면 아무것도 설치하지 않고 멈추며 포트, 잡고 있는 프로그램(PID), 바꿀 옵션을 알려 줍니다. SQL 게이트 포트는 경고만 합니다(`--sqlgate-port`를 준 경우는 멈춤). `ss`가 없으면 확인을 건너뛴다고 알리고 계속합니다. 끝의 주소는 설정 파일에 실제로 쓰인 포트입니다.

### 1.2 놓이는 곳

| 무엇 | 위치 | 주인·권한 |
|---|---|---|
| 프로그램, 웹 | `/opt/semantiq/versions/<판>/` (판마다 폴더 하나, 서비스 유닛이 그중 하나를 가리킴) | root, 서비스는 읽기만 |
| 쓰는 중인 판으로 가는 링크 | `/opt/semantiq/semantiq-api`, `web`, `share`, `VERSION` … | root |
| 데이터(구성 DB, 기록, 인증서, 라이선스) | `/var/lib/semantiq` | `semantiq:semantiq` 0750 |
| 설정 | `/etc/semantiq/semantiq.env`, `ingestion.toml` | `root:semantiq` 0640 |
| 첫 master 비밀번호 | `/etc/semantiq/master.env`, `master-password.txt` | `root:root` 0600 (systemd가 읽어 넘김) |
| 서비스 | `/etc/systemd/system/semantiq.service` | 고칠 것은 `systemctl edit semantiq` |
| 로그 | journald | `journalctl -u semantiq -f` |
| 이전 판 | `/opt/semantiq/versions/` 안에 최근 2개 | 오래된 것부터 지움 |
| 올리기 기록 | `/opt/semantiq/upgrade/` (`state.json`, `log.txt`) | root |
| 올리기 전 구성 DB 사본 | `/etc/semantiq/upgrade-backup/` | root만, 최근 4개 |

설정값(포트, HTTPS, 시간대 등)은 `semantiq.env`에서 바꿉니다. `systemctl edit`의 `Environment=`는 `semantiq.env`에 있는 값을 덮지 못합니다(systemd 규칙). 바꾼 뒤 `sudo systemctl restart semantiq`.

계정 `semantiq`는 로그인 셸·홈이 없는 시스템 계정입니다. 비밀번호·키는 설정 파일에 넣지 않습니다(로그인 서명 키는 데이터 폴더에 자동 생성).

### 1.3 서비스 설정 요점

| 항목 | 값 | 이유 |
|---|---|---|
| `Type=notify` | 모든 포트가 열린 뒤 `READY=1` | 히스토리안 WAL을 다 읽은 뒤에야 "실행 중" |
| `WatchdogSec=30s` | 스캔 루프·런타임이 살아 있을 때만 `WATCHDOG=1` | 멈추면 systemd가 재시작 |
| `Restart=on-failure`, `RestartSec=5s` | 10분에 5번 실패하면 멈춤 | `systemctl reset-failed semantiq`로 다시 |
| `KillSignal=SIGTERM`, `TimeoutStopSec=120` | 히스토리안을 닫고 끝남 | 다음 시작에 복구 작업 없음 |
| `Nice=-5`, `OOMScoreAdjust=-500` | CPU 할당량 없음 | 수집 우선 |
| 강화 | `ProtectSystem=strict`, `NoNewPrivileges`, 권한(capability) 없음, `SystemCallFilter=@system-service`, `MemoryDenyWriteExecute` 등 | 쓰기는 `/var/lib/semantiq`만 |

### 1.4 포트와 HTTPS

| 포트 | 용도 |
|---|---|
| 8080 | HTTP → HTTPS로 308 이동 |
| 8443 | HTTPS(자체 서명, HSTS 없음 — 한 컨테이너와 같음) |
| 4840 | OPC UA |

- 사이트 인증서: `/etc/semantiq/tls/`에 두고(키 `root:semantiq` 0640) `semantiq.env`의 `SEMANTIQ_TLS_CERT`, `SEMANTIQ_TLS_KEY` 주석을 풉니다 → `sudo systemctl restart semantiq`. HSTS 1년이 붙습니다.
- 80/443을 쓰려면 root로 돌리지 말고:
  1. `sudo install -D -m 644 /opt/semantiq/share/bind-low-ports.conf /etc/systemd/system/semantiq.service.d/bind-low-ports.conf`
  2. `semantiq.env`에 `API_BIND=0.0.0.0:80`, `SEMANTIQ_HTTPS_PORT=443`
  3. `sudo systemctl daemon-reload && sudo systemctl restart semantiq`

### 1.5 시리얼 포트

`/dev/ttyS*`, `ttyUSB*`, `ttyACM*`는 그룹 `dialout`으로 열립니다(서비스에 이미 붙어 있음). 다른 이름의 장치(예: Moxa `ttyM*`)는 `systemctl edit semantiq`에 `DeviceAllow=char-<이름> rw`를 더합니다.

### 1.6 올리기·되돌리기

1. 새 묶음을 풀고 `sudo ./install.sh`. 서비스가 도는 동안 새 판을 자기 폴더에 통째로 복사하고 해시를 확인합니다. 그다음 서비스를 멈추고, 구성 DB를 복사하고, 유닛이 가리키는 폴더를 새 판으로 바꾸고, 켭니다.
2. 새 판이 120초 안에 응답하지 않으면 **자동으로 이전 판과 올리기 전 구성 DB로 되돌리고** 실패로 끝납니다. 새 판이 쓰던 DB는 `upgrade-backup/…-failed`에 남습니다.
3. 1의 멈춤부터는 이 창이 아니라 따로 뜬 유닛 `semantiq-upgrade`가 합니다. **창을 닫거나 SSH가 끊겨도 계속됩니다.** 정전이나 강제 종료로 끊기면 같은 유닛이 부팅 때(또는 30초 뒤) 다시 떠서 끝내거나 되돌리고, 스스로 없어집니다. 상태는 `sudo /opt/semantiq/semantiq-api setup status`, 기록은 `journalctl -u semantiq-upgrade`.
4. 손으로 되돌리기: `sudo /opt/semantiq/share/install.sh --rollback`. 구성 DB는 지금 것을 그대로 씁니다(그 직전 사본은 `upgrade-backup/`에). 멈췄을 때의 순서는 [SERVICE_RECOVERY.md](SERVICE_RECOVERY.md).

화면에서 올리기: 설정 → 서버 상태 → 「업데이트」(인터넷 필요). 1부터 3까지를 같은 방식으로 합니다. 설치기가 `semantiq-update.path`, `semantiq-update.service`를 만들어 둡니다.

### 1.7 지우기

| 명령 | 남는 것 |
|---|---|
| `sudo /opt/semantiq/share/uninstall.sh` | `/var/lib/semantiq`, `/etc/semantiq` (다시 설치하면 그대로 이어감) |
| `sudo /opt/semantiq/share/uninstall.sh --purge` | 없음(계정 `semantiq`까지 지움, 다른 폴더로 옮긴 이력도 지움) |

### 1.8 Docker에서 옮기기 (같은 PC)

OPC UA 인증서(지문), 설정, 기록, 라이선스가 그대로 옮겨집니다. 라이선스의 PC 지문은 구성 DB에 든 설치 ID로 만들므로 바뀌지 않습니다(§3.2).

1. 설정 → 백업·변경 이력에서 구성 백업을 받습니다.
2. 새 묶음을 풀고:
   - Linux 설치 묶음(`/opt/semantiq`): `sudo ./share/migrate-from-docker.sh --from /opt/semantiq`
   - 이름 있는 볼륨(`docker-compose.one.yml`): `sudo ./share/migrate-from-docker.sh --local semantiq-core_local-store --historian semantiq-core_historian-data`
   - 먼저 `--dry-run`으로 할 일만 볼 수 있습니다.
3. 스크립트가 Docker 스택을 내리고(볼륨 유지), Linux 묶음 폴더는 `/opt/semantiq-docker`로 옮기고, 데이터를 복사해 서비스를 시작합니다. 끝에 나오는 OPC UA 지문이 전과 같은지 봅니다.
4. 포트: Docker의 `WEB_PORT`(3100 등) 대신 8080/8443입니다. SCADA·브라우저 주소를 바꾸거나 §1.4처럼 포트를 맞춥니다.
5. Docker로 돌아가기: `sudo systemctl disable --now semantiq` → `/opt/semantiq-docker`를 `/opt/semantiq`로 되돌리고 `docker compose up -d`. Docker 쪽 데이터는 손대지 않았으므로 옮기기 전 상태로 돌아갑니다(그 사이 새 기록은 빠짐).

기록을 PostgreSQL(`SEMANTIQ_HISTORIAN_ENGINE=postgres`)에 두던 설치는 스크립트가 멈춥니다. 그 DB 컨테이너를 그대로 두고 `semantiq.env`에 `SEMANTIQ_HISTORIAN_ENGINE=postgres`, `DATABASE_URL=…`을 넣어 쓰거나, 파일 기록으로 옮긴 뒤 진행합니다.

### 1.9 glibc 빌드와 musl 빌드

기본은 glibc 빌드입니다. musl 빌드는 glibc 2.34보다 오래된 PC(예: Debian 11, Ubuntu 20.04, CentOS 7)에서만 씁니다.

## 2. Windows 서비스

### 2.1 설치

**더블클릭으로 설치**: `SemantiQ-Setup.exe` 하나만 받아 더블클릭합니다.

1. 「Windows의 PC 보호」가 뜨면 「추가 정보」 → 「실행」, 「알 수 없는 게시자」를 묻는 창에서 「예」. 코드 서명이 없어서 나오는 창입니다. 받은 파일이 맞는지는 `SHA256SUMS-<버전>.txt`의 값과 비교해 확인합니다(`Get-FileHash .\SemantiQ-Setup.exe`).
2. 「설치」를 누릅니다. 다른 PC에서도 접속하려면 방화벽 칸을 체크합니다(기본은 꺼짐).
3. 끝나면 주소가 나옵니다. 「화면 열기」를 누르면 브라우저가 열립니다. 다른 프로그램이 쓰고 있는 포트는 비어 있는 다음 번호로 바꿔 설치하고, 무엇이 바뀌었는지 이 창에 적습니다.

이미 설치된 PC에서 실행하면 그 버전으로 올립니다(§2.5와 같은 방식, 설정과 이력 유지). 창 없이: `SemantiQ-Setup.exe --quiet [--firewall]`(끝남 0, 실패 1, 잘못 씀 2). 안에는 아래의 zip이 그대로 들어 있고, 하는 일도 `install.ps1`이 합니다. 포트나 인증서 이름을 직접 정하려면 아래 순서로 합니다.

**명령으로 설치**

1. zip을 풀고, 그 폴더에서 **관리자 PowerShell**을 엽니다.
2. `powershell -ExecutionPolicy Bypass -File .\install.ps1` (방화벽 규칙까지: `-Firewall`)
3. 마지막에 `running`, 웹·OPC UA 주소(설정의 포트), 인증서 지문, 첫 master 비밀번호(새 설치만), 트레이 안내 두 줄이 나옵니다. 브라우저로 `https://localhost:8443`. 비밀번호를 놓쳤으면 시작 메뉴 「SemantiQ 초기 비밀번호」(관리자 확인 뒤 메모장) 또는 관리자로 `%ProgramData%\SemantiQ\config\master-password.txt`. 잊은 비밀번호는 `semantiq-api account reset-password master`로 재설정합니다.
4. 트레이는 설치기가 지금 띄우지는 않고, 다음 로그인부터 모든 사용자에게 저절로 뜹니다(끄기: `-NoTrayAtLogon`). 바로 보려면 시작 메뉴 「SemantiQ 상태」로 엽니다. Windows 11은 새 아이콘을 작업 표시줄 「^」 안에 숨기므로, 꺼내 두려면 끌어서 옮깁니다.

HTTPS 자체 서명 이름: PC 이름과 IPv4 주소는 첫 시작 때 저절로 들어갑니다. 더 넣기: `-TlsNames "호스트명,IP"` → `SEMANTIQ_TLS_NAMES`(포트와 같은 방식, §3.0).

포트 바꾸기: `-HttpPort`, `-HttpsPort`(0 = HTTPS 끔), `-OpcUaPort`, `-SqlGatePort`. 예: 켑서버가 4840을 쓰는 PC는 `.\install.ps1 -OpcUaPort 4841`. 주어진 값만 `config\semantiq.env`의 해당 줄(`API_BIND`의 포트, `SEMANTIQ_HTTPS_PORT`, `SEMANTIQ_OPCUA_PORT`, `SEMANTIQ_SQLGATE_PORT`)에 씁니다. 올리기에서도 주어진 것만 바꾸고 이전 파일은 `semantiq.env.bak`에 남깁니다. 설치 뒤에는 트레이 「포트 변경…」으로 바꿉니다(§2.7). 웹 화면(설정 → OPC UA 「수신 주소」, SQL 접속 「포트」)에서 바꾼 OPC UA·SQL 접속 포트도 쓰입니다(재시작 뒤에도 유지). 그 뒤 설치 프로그램이나 트레이로 `SEMANTIQ_OPCUA_PORT`·`SEMANTIQ_SQLGATE_PORT`를 바꾸면 그 값이 다시 우선입니다. Docker 설치는 예전처럼 환경 변수가 우선입니다.

포트 확인(새 설치만): 설치 전에 쓸 포트가 비어 있는지 봅니다(`Get-NetTCPConnection`, 없으면 `netstat`). 사용 중이면 아무것도 설치하지 않고 멈추며 포트, 잡고 있는 프로그램(PID), 바꿀 매개변수를 알려 줍니다. SQL 게이트 포트는 웹에서 켜기 전까지 쓰지 않으므로 경고만 합니다(`-SqlGatePort`를 준 경우는 멈춤).

OPC UA 서버는 새 설치에서 꺼져 있습니다. 설정 → OPC UA에서 켭니다. 접근 정책을 Username으로 바꿀 때는 사용자 이름과 비밀번호를 먼저 넣어야 저장됩니다.

### 2.2 놓이는 곳

| 무엇 | 위치 | 권한 |
|---|---|---|
| 프로그램, 웹 | `%ProgramFiles%\SemantiQ\versions\<판>\` (판마다 폴더 하나, 서비스가 그중 하나를 가리킴) | 기본(사용자 읽기) |
| 쓰는 중인 판으로 가는 링크, 트레이 | `%ProgramFiles%\SemantiQ\semantiq-api.exe`, `install.ps1`, `VERSION` …, `semantiq-tray.exe`(실제 파일) | 기본(사용자 읽기) |
| 데이터 | `%ProgramData%\SemantiQ\data` | Administrators, SYSTEM, `NT SERVICE\SemantiQ`만 |
| 설정 | `%ProgramData%\SemantiQ\config\semantiq.env`, `ingestion.toml` | 서비스는 읽기만 |
| 로그 | `%ProgramData%\SemantiQ\logs\semantiq.log` (10 MB × 6) | 시작·정지·치명 오류는 이벤트 뷰어 → 응용 프로그램(원본 `SemantiQ`) |
| 이전 판 | `%ProgramFiles%\SemantiQ\versions\` 안에 최근 2개 | |
| 올리기 기록 | `%ProgramFiles%\SemantiQ\upgrade\` (`state.json`, `log.txt`) | 관리자만 씀 |
| 올리기 전 구성 DB 사본 | `%ProgramData%\SemantiQ\config\upgrade-backup\` | 설정과 같음, 최근 4개 |

### 2.3 서비스 계정과 복구

| 항목 | 값 | 이유 |
|---|---|---|
| 계정 | `NT SERVICE\SemantiQ` (가상 계정) | 비밀번호 없음, 데이터 폴더를 이 계정에만 줄 수 있음. LocalSystem은 PC 전체 권한, LocalService는 다른 서비스와 권한을 나눠 씀 |
| 시작 | 자동(지연) | 부팅 직후 혼잡을 피함 |
| 복구 | 5초, 30초, 60초 뒤 재시작, 하루 뒤 횟수 초기화, 오류 종료에도 | 실행이 60초 멈추면 스스로 종료(코드 3) → 복구가 재시작 |
| 정지 | 중지·시스템 종료(PRESHUTDOWN 90초) 모두 Linux SIGTERM과 같은 정리 | 히스토리안을 닫고 끝남 |

명령: `semantiq-api.exe service install [--firewall] | uninstall [--purge] | status`. `service run`은 서비스 관리자 전용입니다. 인수 없이 실행하면 창에서 돌고 Ctrl-C로 멈춥니다.

### 2.4 방화벽

기본은 규칙을 만들지 않습니다. `install.ps1 -Firewall`이면 설정 파일(`semantiq.env`, `master.env`)의 포트로 들어오는 규칙(도메인·개인 네트워크, 이 프로그램만, 이름 `SemantiQ TCP <포트>`)을 만듭니다: 웹 HTTP(`API_BIND`), HTTPS(`SEMANTIQ_HTTPS_PORT`, 0이나 빈 값이면 규칙 없음), OPC UA(`SEMANTIQ_OPCUA_PORT`). 기본값은 8080, 8443, 4840입니다. SQL 게이트 포트는 열지 않습니다. 지울 때는 설정 파일의 포트와 기본 포트(예전 설치의 규칙) 규칙을 함께 지우고, 없는 규칙은 넘어갑니다. 트레이 「포트 변경…」은 있던 규칙만 새 포트로 옮깁니다. `semantiq.env`를 손으로 고쳐 포트를 바꾸면 규칙은 따라가지 않으므로 `service install --firewall`을 다시 실행합니다.

### 2.5 올리기·되돌리기·지우기

| 할 일 | 명령(관리자 PowerShell) |
|---|---|
| 올리기 | 새 zip 폴더에서 `.\install.ps1` — 응답 없으면 자동으로 이전 판 |
| 되돌리기 | `& "$env:ProgramFiles\SemantiQ\install.ps1" -Rollback` |
| 지우기 | 설정 → 앱 → 설치된 앱 → SemantiQ → 「제거」. 설정과 이력은 남고, 「설정과 이력도 모두 지우기」를 체크하고 한 번 더 확인하면 함께 지움 |
| 명령으로 지우기 | `& "$env:ProgramFiles\SemantiQ\uninstall.ps1"` (데이터 유지), `-Purge`면 데이터까지. 창 없이: `& "$env:ProgramFiles\SemantiQ\semantiq-uninstall.exe" --quiet [--purge]` |

이력 저장 폴더를 다른 곳으로 옮긴 설치는 데이터까지 지울 때 그 폴더의 이력도 지웁니다. SemantiQ가 만든 것만 지우고, 같은 폴더의 다른 파일은 남깁니다. `LOCAL_STORE_PATH`로 직접 옮긴 구성 DB는 지우지 않습니다. 빠져 있는 드라이브의 이력은 지우지 못하고, 제거 창이 그 폴더를 알려 줍니다. 「제거」가 생기기 전 버전(rc.5 이하)으로 되돌리면 「설치된 앱」에서 없어지고, 그 버전의 `uninstall.ps1`로 지웁니다.

올리기는 서비스가 도는 동안 새 판을 자기 폴더에 통째로 복사하고 해시를 확인합니다. 그 뒤(서비스 멈춤, 구성 DB 복사, 서비스가 가리키는 판 바꾸기, 켜기)는 이 창이 아니라 예약 작업 `SemantiQ Upgrade`(SYSTEM)가 합니다. **PowerShell 창을 닫아도 계속됩니다.** 정전이나 강제 종료로 끊기면 같은 작업이 부팅 때(또는 5분 안에) 다시 떠서 끝내거나 되돌리고, 스스로 없어집니다. 상태: `& "$env:ProgramFiles\SemantiQ\semantiq-api.exe" setup status`. 새 판이 응답하지 않으면 이전 판과 올리기 전 구성 DB로 되돌립니다. 손으로 되돌릴 때는 구성 DB를 지금 것 그대로 씁니다.

화면에서 올리기: 설정 → 서버 상태 → 「업데이트」(인터넷 필요). 설치기가 예약 작업 `SemantiQ Update`(SYSTEM)를 만들어 둡니다.

올리기 중 트레이: 닫지 않습니다. 파일은 새 판으로 바뀌고, 떠 있던 아이콘은 닫았다 다시 열거나 다음에 로그인할 때 새 판이 됩니다.

이전 방식(파일이 `%ProgramFiles%\SemantiQ`에 바로 있는 설치)에서 처음 올릴 때는 옛 파일을 `versions\`로 복사해 되돌릴 판으로 두고, 새 판이 응답한 뒤 옛 자리를 링크로 바꿉니다. Linux도 같습니다.

### 2.6 Docker에서 옮기기 (손으로)

Docker 설치기(`install-windows.ps1`)도 `C:\ProgramData\SemantiQ`를 씁니다. 그 폴더에 `docker-compose.yml`이 있으면 `install.ps1`이 멈춥니다.

1. `backup.ps1`로 백업을 받습니다.
2. 그 폴더에서 `docker compose down` (데이터는 남음).
3. `Rename-Item C:\ProgramData\SemantiQ SemantiQ-docker`
4. 새 zip 폴더에서 `.\install.ps1` → 끝나면 `Stop-Service SemantiQ`
5. 복사: `SemantiQ-docker\local\*` → `C:\ProgramData\SemantiQ\data\local\`, `SemantiQ-docker\historian\*` → `…\data\historian\` (덮어쓰기). 사이트 파일 `SemantiQ-docker\config\ingestion.toml` → `…\config\`.
6. `Start-Service SemantiQ` → OPC UA 지문이 전과 같은지 봅니다(설정 → OPC UA → 인증서).
7. 되돌리기: `uninstall.ps1 -Purge` → 폴더 이름을 `SemantiQ`로 되돌리고 `docker compose up -d`.

### 2.7 트레이 아이콘

시작 메뉴 「SemantiQ 상태」(`semantiq-tray.exe`)를 실행하면 알림 영역에 SemantiQ 로고가 생깁니다. 오른쪽 아래 녹색 점은 정상 동작, 노란 점은 서비스는 응답하지만 이상(수집 정지, 기능 줄 노랑·빨강), 빨간 점은 서비스 꺼짐 또는 응답 없음입니다. 클릭하면 서비스 상태와 기능별 줄(수집, 이력 저장, 알람, OPC UA 서버, 웹 화면, MQTT 발행, SQL 접속, DB 아카이브), 라이선스, 버전, 최근 로그(관리자만)를 보여 줍니다. 줄의 점은 녹색 정상 동작, 노랑 이상, 빨강 멈춤(켜져 있어야 함), 속 빈 고리 사용 안 함입니다. 기능별 줄은 이 PC의 트레이에만 나옵니다. 예전 버전 서비스나 Docker 설치는 수집·OPC UA·웹 화면 줄만 채우고 나머지는 「—」입니다. 오른쪽 클릭 메뉴로 웹 화면 열기, 서비스 시작·정지·재시작(UAC 확인), 접속 범위, 포트 변경, 로그 폴더 열기를 합니다. 로그인할 때마다 저절로 뜹니다(시작프로그램 바로 가기). 사용자마다 트레이 메뉴 「자동 실행」 → 「로그인할 때 트레이 실행」으로 끄고 켭니다(관리자 권한 없음, 작업 관리자 「시작 앱」과 같은 설정). 같은 메뉴의 「Windows 시작 시 서비스 실행」은 서비스 시작 유형을 자동(지연 시작)과 수동 사이에서 바꿉니다(UAC). 설치할 때부터 트레이 자동 실행을 빼려면 `install.ps1 -NoTrayAtLogon`. 일반 사용자는 `semantiq.env`를 읽지 못하므로 서비스 프로세스가 연 포트에서 웹 주소를 찾습니다(HTTPS 우선). 찾은 주소는 기억해 두고, 서비스가 다시 시작되거나 응답이 없을 때만 다시 찾습니다. 찾지 못하면 8443, 8080 순으로 봅니다. 콘솔 확인: `& "$env:ProgramFiles\SemantiQ\semantiq-tray.exe" --status | Out-Host`.

웹 화면 접속 범위 바꾸기: 아이콘 오른쪽 클릭 → 「접속 범위」 → 「이 PC만」 또는 「외부 접속 허용」 → 확인 → UAC 허용. 「이 PC만」은 `semantiq.env`의 `API_BIND`를 `127.0.0.1:<포트>`로 바꾸고 웹 포트(HTTP, HTTPS) 방화벽 규칙을 지웁니다. 「외부 접속 허용」은 `0.0.0.0:<포트>`로 바꾸고 같은 이름(`SemantiQ TCP <포트>`)의 규칙을 만듭니다. 두 경우 모두 `SEMANTIQ_WEB_BIND_FROM_ENV=1`을 넣어 설정 파일이 바인드 주소를 정하게 합니다. 이후 웹 설정 → 보안 「웹 바인드 주소」는 잠기고 쓰이지 않습니다(되돌리려면 그 줄을 지우고 서비스 재시작). 바뀌면 실행 중인 서비스를 재시작합니다. 이전 파일은 `semantiq.env.bak`에 남습니다. OPC UA 규칙은 그대로 둡니다(이 전환은 웹 포트만 다룹니다). 창의 「웹 화면」 줄은 포트와 접속 범위입니다. 범위는 서버가 실제로 연 주소(`/api/health/detail`의 `webScope`)이고, 서버 응답에 없으면 설정 파일, 둘 다 없으면 「확인 불가」입니다.

포트 바꾸기:

1. 아이콘 오른쪽 클릭 → 「포트 변경…」 → UAC 허용
2. 웹 (HTTPS), 웹 (HTTP), OPC UA, SQL 접속 칸에 새 포트 입력. HTTPS 0 = HTTPS 끔(`install.ps1 -HttpsPort 0`과 같음)
3. 칸 옆 표시 확인: 「사용 가능」, 「사용 중: <프로그램>」, 「1~65535 범위 밖」, 「중복」, 「꺼짐」(HTTPS 0), 「master.env 우선」(`master.env`가 정한 줄을 바꾼 경우). 빨간 표시가 있으면 「적용」이 잠깁니다. OPC UA·SQL 접속의 「사용 중」은 그 칸을 바꿨을 때만 잠급니다.
4. 「적용」 → 「적용 완료」 확인 → 「닫기」(Esc)

「적용」이 하는 일: `semantiq.env`의 바뀐 줄만 고칩니다(`API_BIND`는 호스트 유지, 이전 파일은 `semantiq.env.bak`). `SemantiQ TCP <이전 포트>` 방화벽 규칙이 있던 포트만 새 포트 규칙으로 바꾸고, 없던 규칙은 만들지 않습니다. 서비스를 재시작하고 새 웹 포트(HTTPS, 꺼져 있으면 HTTP)의 `/api/health`를 90초까지 기다립니다. 서비스가 정지 상태면 파일과 규칙만 바꾸고 「적용 완료 — 서비스 정지 상태」입니다(다음 시작부터).

실패하면(서비스 시작 실패, 90초 안에 응답 없음, 방화벽 규칙 실패) 이전 파일과 규칙으로 되돌리고 서비스를 다시 시작한 뒤 「… — 이전 포트로 복원」을 보여 줍니다. 되돌리기도 실패하면 「복원 실패, semantiq.env.bak 확인」입니다. 끝나면 트레이가 새 웹 주소를 스스로 찾습니다(`--url`로 띄운 트레이는 그 주소 그대로). Docker 설치에는 이 메뉴가 없습니다(포트는 compose 파일이 정함).

Docker 설치: 서비스가 없고 Docker에 `semantiq-core` 프로젝트가 있으면 트레이가 그 묶음을 보여 줍니다. 「서비스」 줄은 「Docker · 실행 중」, 「Docker · 정지」, 「Docker 꺼짐」(Docker Desktop이 응답 없음)입니다. 시작·정지·재시작은 `docker compose -p <프로젝트> start|stop|restart`로 하고 UAC를 묻지 않습니다. 상태는 `docker compose ps`로 15초마다, 최근 로그는 창이 열려 있을 때만 `docker compose logs --tail 10 api`(5초마다), 주소는 묶음이 연 포트(proxy 80, api 8443·8080 순)입니다. 「접속 범위」는 쓰지 않습니다(포트는 compose 파일이 정함). 둘 다 있으면 메뉴 「대상」에서 고르고, 고른 값은 `HKCU\Software\SemantiQ\Tray`의 `Target`에 남습니다. 직접 정하기: `semantiq-tray.exe --target docker --project <이름>`.

## 3. 공통

### 3.0 HTTPS 경고 없애기

고객 IT 인증서가 있을 때:

1. 웹 설정 → 보안 → 「웹 인증서」(Admin)
2. 인증서 파일(`.crt`·`.cer`·`.pem`)과 키 파일(`.key`, 암호 없는 PEM) 선택 → 「인증서 올리기」
3. 브라우저 새로고침 → 주소창 경고 없음 확인. 재시작 없음. 되돌리기: 「올린 인증서 삭제」

인증서가 없을 때(자체 서명 인증서를 PC에 넣기):

1. 「웹 인증서」 → 「자체 서명 이름」에 접속 주소(호스트명·IP)가 없으면 입력 → 「적용」 (새 설치는 PC 이름과 IPv4 주소가 이미 있음. 설치 때: `install.ps1 -TlsNames "plant-hmi,10.0.0.5"`)
2. 「인증서 내려받기」 → `semantiq.crt`
3. 접속할 PC의 관리자 PowerShell: `certutil -addstore Root semantiq.crt`
4. 브라우저를 다시 열고 그 이름으로 접속

고객 IT가 서명만 해 줄 때(키가 PC 밖으로 나가지 않음):

1. 「웹 인증서」 → 대표 이름·이름 목록 입력 → 「서명 요청(CSR) 만들기」 → 「CSR 내려받기」(`semantiq.csr`)
2. 고객 IT에 `semantiq.csr` 전달 → 서명한 인증서 받기
3. 인증서 파일만 선택 → 「인증서 올리기」 → 브라우저 새로고침

`semantiq.env`에 `SEMANTIQ_TLS_CERT`·`SEMANTIQ_TLS_KEY`(또는 `SEMANTIQ_TLS_NAMES`)가 있으면 화면은 잠기고 「설정 파일 우선」이 보입니다.

다른 PC에 백업 복원 뒤: 자체 서명 이름은 백업에서 돌아옵니다. 올린 인증서·키 파일은 백업에 없으므로 위 1~2단계로 다시 올립니다(백업 화면 「재입력 필요」에 「웹 인증서 · 인증서·키 파일」로 표시, 올리면 사라짐).

### 3.1 설치 방식 표시

`/api/health`, `/health/detail`, 진단 → 시스템 상태의 `install`: `kind`(`docker`, `systemd`, `windows-service`, `console`), `version`, `commit`.

### 3.2 라이선스 PC 지문

지문은 구성 DB(`semantiq-local.db`)에 처음 만든 설치 ID로 계산합니다. 호스트 이름, MAC, 하드웨어를 쓰지 않으므로 Docker에서 같은 PC의 네이티브로 옮겨도(DB를 그대로 복사하면) 바뀌지 않습니다. 단 `.env`에 `DATAFLUX_HOST_ID`/`DATAFLUX_MACHINE_ID`를 넣어 쓰던 설치는 같은 값을 `semantiq.env`에 넣어야 같습니다.

### 3.3 자체 감시

화면의 메모리·CPU·디스크 여유와 「메모리 누수 의심」 같은 자체 알람은 Docker와 같게 나옵니다. Linux는 서비스 자신의 cgroup(`systemctl set-property semantiq MemoryMax=…`를 주면 그 한도), Windows는 프로세스 값과 PC 전체 메모리를 씁니다.
