# 멈췄을 때 복구 절차 (Docker 없이 설치한 서비스)

서비스가 멈추거나 업그레이드가 중간에 끊겼을 때 따라 하는 순서입니다. 설치 묶음에도 들어 있습니다(Windows `%ProgramFiles%\SemantiQ\SERVICE_RECOVERY.md`, Linux `/opt/semantiq/share/SERVICE_RECOVERY.md`).
명령은 Windows는 **관리자 PowerShell**, Linux는 `sudo`로 실행합니다. 설치 구조는 [INSTALL_NATIVE.md](INSTALL_NATIVE.md), 백업·복원과 판올림 시험 결과는 RECOVERY.md에 있습니다.

먼저 알아 둘 것:

- **수집이 멈춘 동안의 값은 되살릴 수 없습니다.** 장비에서 다시 읽어 올 수 없는 값은 그대로 빠집니다. 그래서 아래 순서는 "빨리 다시 돌게 하기"가 먼저이고, 원인 찾기는 그다음입니다.
- 서비스가 **죽거나 멈춰 있으면(응답 없음)** 스스로 다시 시작합니다(Windows 5초·30초·60초 뒤, Linux 5초 뒤, 수집 루프가 60초(Windows)·30초(Linux) 넘게 멈추면 프로세스를 끝내고 다시 시작). 사람이나 설치기가 **멈춘** 서비스는 다시 켜지 않습니다.
- 업그레이드는 새 판이 120초 안에 응답하지 않거나, 중간에 오류·Ctrl+C·SSH 끊김(Linux)으로 끝나면 이전 판을 되돌려 놓고 켭니다. **Windows에서 PowerShell 창을 닫으면** 이 처리가 돌지 못합니다. 그때는 §2입니다.

## 1. 어디가 문제인지 보기

| 확인 | Windows | Linux |
|---|---|---|
| 서비스 상태 | `Get-Service SemantiQ` | `systemctl status semantiq` |
| 지금 설치된 판 | `Get-Content "$env:ProgramFiles\SemantiQ\VERSION"` | `cat /opt/semantiq/VERSION` |
| 보관된 이전 판 | `Get-Content "$env:ProgramFiles\SemantiQ\rollback\VERSION"` | `cat /opt/semantiq/rollback/VERSION` |
| 로그 끝부분 | `Get-Content "$env:ProgramData\SemantiQ\logs\semantiq.log" -Tail 100`, 이벤트 뷰어 → 응용 프로그램(원본 SemantiQ) | `journalctl -u semantiq -n 100` |
| 설치기가 남긴 기록 | 설치 창의 마지막 줄 | `journalctl -t semantiq-install` |
| 응답 | 브라우저로 `http://<PC>:8080/api/health` (포트는 설정대로) | 같음 |

## 2. 증상별로 할 일

| 증상 | 할 일 |
|---|---|
| 서비스가 멈춰 있음(Stopped / inactive), 업그레이드 한 일 없음 | Windows `Start-Service SemantiQ` · Linux `systemctl reset-failed semantiq; systemctl start semantiq`. 바로 다시 멈추면 아래 "시작하자마자 멈춤" |
| **업그레이드 중 창이 닫혔음**(Windows) | 아래 §2.1 |
| 시작하자마자 다시 멈춤 | 로그 끝부분을 봅니다. 업그레이드 직후라면 이전 판으로: Windows `& "$env:ProgramFiles\SemantiQ\install.ps1" -Rollback` · Linux `/opt/semantiq/share/install.sh --rollback` |
| 서비스는 도는데 값이 안 바뀜 | 화면의 장치 상태와 로그의 통신 오류부터 봅니다(장비 전원, 케이블, IP). 서비스 재시작은 그다음 |
| 설치가 "Port … is already in use"로 멈춤 | 메시지가 알려 준 프로그램을 멈추거나, `-OpcUaPort 4841`(Linux `--opcua-port 4841`)처럼 다른 포트로 다시 설치 |
| 디스크가 가득 참 | 화면의 디스크 여유 알람, `%ProgramData%\SemantiQ\data`(Linux `/var/lib/semantiq`) 크기를 봅니다. 히스토리안 보관 기간을 줄이거나 오래된 설치 묶음·로그를 지웁니다 |

### 2.1 Windows: 업그레이드 중 PowerShell 창이 닫혔을 때

창을 닫으면 설치기가 그 자리에서 끝나 서비스가 멈춘 채로 남을 수 있습니다.

1. `Get-Service SemantiQ` — `Running`이면 끝났습니다. 화면 아래 판 번호만 확인합니다.
2. `Stopped`이면 지금 설치된 판을 봅니다: `Get-Content "$env:ProgramFiles\SemantiQ\VERSION"`
    - **올리기 전 판이 보이고** `semantiq-api.exe`도 있으면(파일을 바꾸기 전에 끊김): `Start-Service SemantiQ`
    - **새 판이 보이거나, 파일이 없거나, 판이 이상하면**(파일을 바꾸던 중이나 뒤에 끊김): 보관된 이전 판의 설치기로 되돌립니다.
      `& "$env:ProgramFiles\SemantiQ\rollback\install.ps1" -Rollback`
3. 서비스가 돌면, 새 묶음 폴더에서 `.\install.ps1`을 **창을 닫지 말고** 다시 실행합니다. 이번에는 이전 판이 제대로 `rollback\`에 보관됩니다.

`semantiq-api.exe service install`만 손으로 실행하지는 마십시오. 서비스는 돌지만, 설치기가 뒤이어 좁혀 두는 `master.env`·`master-password.txt` 권한이 넓게 남습니다. 손으로 했다면 설치기를 한 번 더 실행하면 바로잡힙니다.

## 3. 그래도 안 될 때

다음을 모아 연락합니다: §1 표의 결과(상태, 두 판 번호), 로그 끝 100줄, 마지막으로 한 일(업그레이드, 설정 변경, 정전 등)과 시각.

연락처: ____________________
