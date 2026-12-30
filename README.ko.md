# SemantiQ

[English](README.md)

공장 데이터를 모으고, 저장하고, 보여 주는 산업용 데이터 플랫폼입니다. **프로그램 하나만 설치하면 됩니다.**
Docker나 별도 데이터베이스는 필요 없습니다.

- **장비 연결**: Modbus, OPC UA, Siemens S7, 미쓰비시 MELSEC, LS XGT, 키엔스, EtherNet/IP, BACnet, SNMP, MQTT 등
- **OPC UA 서버**: 모은 값을 SCADA나 MES로 전달
- **AAS(자산관리쉘)**: 태그로 만들어 AASX 파일로 내보내거나 표준 API로 제공
- **저장과 화면**: 이력 저장(히스토리안), 트렌드, 알람, 웹 HMI, 대시보드, 리포트
- **설비 건강도**: 설비 상태 점수와 이상 징후
- **AI 연동(MCP)**: AI 도구가 값을 읽고 태그를 등록

> 이 저장소에는 **설치 파일과 문서만** 있습니다. 소스 코드는 공개하지 않습니다.

## 1. 내려받기

[Releases](../../releases)에서 PC에 맞는 파일을 받습니다.

| 파일 | 쓰는 곳 |
|---|---|
| `semantiq-<버전>-windows-x86_64.zip` | Windows 10/11, Windows Server 2016 이상 |
| `semantiq-<버전>-linux-x86_64.tar.gz` | Debian 12, Ubuntu 22.04 이상, RHEL·Rocky·Alma 9 |
| `semantiq-<버전>-linux-x86_64-musl.tar.gz` | 그보다 오래된 Linux |

파일이 손상되지 않았는지 보려면 `SHA256SUMS-<버전>.txt`의 값과 비교합니다.

## 2. 설치

**Windows**: 압축을 풀고, 그 폴더에서 관리자 PowerShell을 열어 실행합니다.

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

**Linux**: 압축을 풀고, 그 폴더에서 실행합니다.

```sh
sudo ./install.sh
```

설치가 끝나면 접속 주소와 첫 `master` 비밀번호가 나옵니다. 브라우저로 `https://localhost:8443`을 엽니다.
처음에는 인증서 경고가 나옵니다. 설치할 때 만든 자체 서명 인증서이기 때문이며, 회사 인증서로 바꿀 수 있습니다.

> **실제로 쓰기 전에 꼭 바꾸십시오.** 새로 설치하면 같은 네트워크의 누구나 로그인 없이 모든 메뉴를 쓸 수 있습니다.
> 설정 → 사용자·권한 → 메뉴·권한에서 「로그인」을 **「로그인 강제」**로 바꾸면 비밀번호를 묻습니다.

| 포트 | 용도 |
|---|---|
| 8443 | 웹 화면(HTTPS) |
| 8080 | 웹 화면(HTTP, HTTPS로 넘어감) |
| 4840 | OPC UA 서버(처음에는 꺼져 있음) |
| 5434 | SQL 접속(이력을 PostgreSQL 방식으로 읽기, 읽기 전용) |

이미 쓰는 포트라면 `-OpcUaPort 4841`(Linux는 `--opcua-port 4841`)처럼 바꿔 설치합니다.

## 3. PLC 없이 써 보기

채널을 추가할 때 드라이버로 **시뮬레이터**를 고르면 값이 저절로 만들어집니다. 장비 없이도 이력, 알람, HMI를 볼 수 있습니다.

## 4. 업데이트

설정 → 서버 상태 → 「업데이트」에서 새 버전을 확인하고 바로 설치합니다. 인터넷이 없는 PC는 새 파일을 받아
설치 명령을 다시 실행합니다. 두 방법 모두 설정과 이력은 그대로 남고, 새 버전이 켜지지 않으면 이전 버전으로 돌아갑니다.
바꾸는 동안에는 수집이 잠시 멈춥니다.

## 5. 라이선스

| 상태 | 쓸 수 있는 시간 |
|---|---|
| 라이선스 없음 | 모든 기능을 켤 때마다 2시간 |
| 체험 라이선스 | 30일. contact@dxdy.kr로 요청하시면 보내 드립니다 |
| 정식 라이선스 | 구매 문의: contact@dxdy.kr |

자세한 사용 조건은 [LICENSE.md](LICENSE.md)에 있습니다.

## 문서

- [설치 안내](docs/ko/INSTALL_NATIVE.md): 포트, 인증서, 업그레이드, 지우기
- [멈췄을 때](docs/ko/SERVICE_RECOVERY.md): 서비스가 멈추거나 업그레이드가 끊겼을 때
- [AI 연동(MCP)](docs/ko/MCP.md): 토큰 만들기(화면 또는 명령), 인증서, 도구 목록

## 문의

- 사용 문의와 라이선스: contact@dxdy.kr
- 버그 신고: [Issues](../../issues) 또는 메일. 누구나 볼 수 있는 곳이니 회사 이름, 설비 정보, 비밀번호는 적지 마십시오.
- 보안 문제: [SECURITY.md](SECURITY.md)
