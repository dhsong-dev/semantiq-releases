# SemantiQ

**실행 파일 하나로 도는 산업용 데이터 플랫폼**입니다. 장비 연결(Modbus, OPC UA, Siemens S7, 미쓰비시 MELSEC,
LS XGT, BACnet, SNMP, MQTT 등), OPC UA 서버, 히스토리안, 알람, 웹 HMI, 리포트, 설비 건강도(예지보전)를
Docker나 별도 DB 없이 제공합니다.

> 이 저장소에는 **설치 파일과 문서만** 있습니다. 소스 코드는 공개하지 않습니다.
> 사용 조건은 [LICENSE.md](LICENSE.md)입니다. 라이선스 파일이 없으면 모든 기능이 켜진 **2시간 평가판**으로
> 돕니다(서비스를 다시 시작하면 다시 2시간). 30일 체험 라이선스는 요청하면 발급합니다.

## 받기

[Releases](../../releases)에서 받습니다. Windows는 `…-windows-x86_64.zip`, Linux는 `…-linux-x86_64.tar.gz`
(glibc 2.34 이상) 또는 `…-musl.tar.gz`(오래된 배포판). 받은 뒤 `SHA256SUMS-<버전>.txt`로 확인합니다.

## 설치

- Linux: 풀고 그 폴더에서 `sudo ./install.sh`
- Windows: 관리자 PowerShell에서 푼 폴더로 가서 `.\install.ps1` (**끝날 때까지 창을 닫지 마십시오**)

설치기는 묶음의 체크섬과 포트를 먼저 확인하고, 자동 재시작 서비스를 등록하고, 웹 주소와 첫 `master`
비밀번호를 보여 줍니다. 다시 실행하면 데이터와 설정을 그대로 두고 업그레이드하며, 새 판이 뜨지 않으면
이전 판으로 되돌립니다.

- 자세한 설치: [docs/ko/INSTALL_NATIVE.md](docs/ko/INSTALL_NATIVE.md)
- 멈췄을 때: [docs/ko/SERVICE_RECOVERY.md](docs/ko/SERVICE_RECOVERY.md)
- AI 연동(MCP): [docs/ko/MCP.md](docs/ko/MCP.md), 설정 예시는 [README.md](README.md#use-from-an-ai-agent-mcp)

## 문의

질문·버그는 [Issues](../../issues), 보안 문제는 [SECURITY.md](SECURITY.md)를 보십시오.
