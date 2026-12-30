# 멈췄을 때 복구 절차 (Docker 없이 설치한 서비스)

서비스가 멈추거나 업그레이드가 중간에 끊겼을 때 따라 하는 순서입니다. 설치 묶음에도 들어 있습니다(Windows `%ProgramFiles%\SemantiQ\SERVICE_RECOVERY.md`, Linux `/opt/semantiq/share/SERVICE_RECOVERY.md`).
명령은 Windows는 **관리자 PowerShell**, Linux는 `sudo`로 실행합니다. 설치 구조는 [INSTALL_NATIVE.md](INSTALL_NATIVE.md)에 있습니다.

먼저 알아 둘 것:

- **수집이 멈춘 동안의 값은 되살릴 수 없습니다.** 장비에서 다시 읽어 올 수 없는 값은 그대로 빠집니다. 그래서 아래 순서는 "빨리 다시 돌게 하기"가 먼저이고, 원인 찾기는 그다음입니다.
- 서비스가 **죽거나 멈춰 있으면(응답 없음)** 스스로 다시 시작합니다(Windows 5초·30초·60초 뒤, Linux 5초 뒤, 수집 루프가 60초(Windows)·30초(Linux) 넘게 멈추면 프로세스를 끝내고 다시 시작). 사람이나 설치기가 **멈춘** 서비스는 다시 켜지 않습니다.
- 업그레이드는 창과 따로 돕니다. 창을 닫아도 계속되고, 정전이나 강제 종료로 끊기면 부팅 때(또는 Windows 5분, Linux 30초 안에) 스스로 이어서 끝내거나 이전 판으로 되돌립니다. **먼저 5분 기다려 보십시오.**

## 1. 어디가 문제인지 보기

| 확인 | Windows | Linux |
|---|---|---|
| 서비스 상태 | `Get-Service SemantiQ` | `systemctl status semantiq` |
| 판, 보관된 이전 판, 마지막 업그레이드 결과 | `& "$env:ProgramFiles\SemantiQ\semantiq-api.exe" setup status` | `sudo /opt/semantiq/semantiq-api setup status` |
| 로그 끝부분 | `Get-Content "$env:ProgramData\SemantiQ\logs\semantiq.log" -Tail 100`, 이벤트 뷰어 → 응용 프로그램(원본 SemantiQ) | `journalctl -u semantiq -n 100` |
| 업그레이드가 남긴 기록 | `Get-Content "$env:ProgramFiles\SemantiQ\upgrade\log.txt"` | `cat /opt/semantiq/upgrade/log.txt`, `journalctl -u semantiq-upgrade` |
| 응답 | 브라우저로 `http://<PC>:8080/api/health` (포트는 설정대로) | 같음 |

## 2. 증상별로 할 일

| 증상 | 할 일 |
|---|---|
| 서비스가 멈춰 있음(Stopped / inactive), 업그레이드 한 일 없음 | Windows `Start-Service SemantiQ` · Linux `systemctl reset-failed semantiq; systemctl start semantiq`. 바로 다시 멈추면 아래 "시작하자마자 멈춤" |
| **업그레이드 중 창이 닫혔거나 정전** | 5분 기다린 뒤 `setup status`. 그래도 `under way`가 보이면 아래 §2.1 |
| 시작하자마자 다시 멈춤 | 로그 끝부분을 봅니다. 업그레이드 직후라면 이전 판으로: Windows `& "$env:ProgramFiles\SemantiQ\install.ps1" -Rollback` · Linux `/opt/semantiq/share/install.sh --rollback` |
| 서비스는 도는데 값이 안 바뀜 | 화면의 장치 상태와 로그의 통신 오류부터 봅니다(장비 전원, 케이블, IP). 서비스 재시작은 그다음 |
| 설치가 "Port … is already in use"로 멈춤 | 메시지가 알려 준 프로그램을 멈추거나, `-OpcUaPort 4841`(Linux `--opcua-port 4841`)처럼 다른 포트로 다시 설치 |
| 디스크가 가득 참 | 화면의 디스크 여유 알람, `%ProgramData%\SemantiQ\data`(Linux `/var/lib/semantiq`) 크기를 봅니다. 히스토리안 보관 기간을 줄이거나 오래된 설치 묶음·로그를 지웁니다 |

### 2.1 업그레이드가 끝나지 않을 때

`setup status`에 `under way`가 5분 넘게 그대로면 손으로 이어 갑니다. 기록된 단계부터 이어서 끝내거나 되돌리므로 여러 번 실행해도 됩니다.

- Windows: 쓰는 판이 옛 판이면 `setup`을 모를 수 있으므로 새 묶음 폴더의 것을 씁니다: `.\semantiq-api.exe setup resume`
- Linux: 새 묶음 폴더에서 `sudo ./semantiq-api setup resume`

끝나면 `Get-Service SemantiQ`(Linux `systemctl status semantiq`)로 실행 중인지 봅니다. `last … Failed`이면 이전 판도 응답하지 않은 것입니다. 로그 끝부분을 보고, 원인을 모르면 새 묶음에서 설치를 다시 실행합니다(지워지거나 바뀐 프로그램 파일도 이때 다시 놓입니다).

### 2.2 버전 폴더가 생기기 전 설치기로 올리다 끊겼을 때

`%ProgramFiles%\SemantiQ`에 `versions` 폴더가 없는데 서비스가 멈춰 있으면, 새 묶음 폴더에서 `.\install.ps1`(Linux `sudo ./install.sh`)을 실행합니다. 반쯤 바뀐 파일은 쓰지 않고 새 판을 따로 놓은 뒤 서비스를 켭니다.

### 2.3 자동 되돌리기 뒤 구성 DB

새 판이 응답하지 않아 되돌린 경우 구성 DB도 올리기 직전 사본으로 돌아갑니다. 새 판이 쓰던 DB는 `upgrade-backup`의 `…-failed` 폴더에 있습니다(Windows `%ProgramData%\SemantiQ\config\`, Linux `/etc/semantiq/`). 비밀값이 들어 있으니 밖으로 보내지 마십시오.

## 3. 그래도 안 될 때

다음을 모아 연락합니다: §1 표의 결과(상태, 두 판 번호), 로그 끝 100줄, 마지막으로 한 일(업그레이드, 설정 변경, 정전 등)과 시각.

연락처: contact@dxdy.kr
