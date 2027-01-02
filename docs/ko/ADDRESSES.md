# 드라이버별 태그 주소 쓰는 법

[English](../en/ADDRESSES.md)

태그를 만들 때 「주소」 칸에 적는 형식을 드라이버별로 정리했습니다. 1.0.0-rc.4부터 이 형식 그대로 씁니다.

같은 주소라도 태그의 **데이터 타입**에 따라 읽는 크기가 달라집니다. 예를 들어 LS의 `D100`은 Int16이면 워드 1개, Float이면 2개(D100, D101), Double이면 4개(D100부터 D103)를 읽습니다.

## 한눈에 보기

PLC와 Modbus의 대표 주소입니다. 이 표에 없는 드라이버는 이름이나 경로를 주소로 쓰며, 아래 각 항목에 있습니다.

| 드라이버 | Bool | Int16 | Float | Double | String |
|---|---|---|---|---|---|
| [LS Electric XGT (FEnet)](#ls-fenet) | `D100.A` | `D100` | `D100` | `D100` | `D30:16` |
| [미쓰비시 MELSEC (MC 프로토콜 3E·4E·1E)](#melsec-mc) | `D100.F` | `D100` | `D100` | `D100` | `D30:16` |
| [Siemens S7 (S7-300·400·1200·1500)](#siemens-s7) | `DB1.DBX0.3` | `DB10.DBW4` | `DB2.DBD8` | `DB2.16` | `DB1.DBB20:16` |
| [키엔스 KV (Host Link)](#keyence-kv) | `R10015` | `DM100` | `DM100` | `DM100` | `DM100:16` |
| [Modbus TCP·RTU](#modbus-tcp) | `100003` | `400000` | `400000` | `400000` | `400050:20` |

## 드라이버

- [LS Electric XGT (FEnet)](#ls-fenet)
- [미쓰비시 MELSEC (MC 프로토콜 3E·4E·1E)](#melsec-mc)
- [Siemens S7 (S7-300·400·1200·1500)](#siemens-s7)
- [키엔스 KV (Host Link)](#keyence-kv)
- [Allen-Bradley EtherNet/IP (Logix·Micro800)](#ethernet-ip)
- [Modbus TCP·RTU](#modbus-tcp)
- [OPC UA 클라이언트](#opc-ua-client)
- [BACnet/IP](#bacnet-ip)
- [SNMP](#snmp)
- [MQTT 클라이언트](#mqtt-client)
- [HTTP/JSON (REST 호출)](#http-json)
- [HTTP Push (받기)](#http-push)
- [데이터베이스 조회 (SQL)](#sql-query)
- [사용자 정의 프로토콜 (TCP·UDP·시리얼)](#custom-protocol)
- [시뮬레이터](#simulator)

<a id="ls-fenet"></a>

## LS Electric XGT (FEnet)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Bool | `D100.A` | D100의 비트 10 |
| Bool | `M0010A` | M 워드 10의 비트 A |
| Bool | `P00001` | P 워드 0의 비트 1 |
| Bool | `%MX163` | M 워드 10의 비트 3 |
| Byte, SInt | `D100` | D100의 아래 바이트 |
| Word, Int16, UInt16, BCD | `D100` | D100 (워드 1개) |
| Int32, UInt32, Float, LBCD | `D100` | D100\~D101 (워드 2개) |
| Int64, UInt64, Double | `D100` | D100\~D103 (워드 4개) |
| String | `D30:16` | D30부터 16글자 |

**알아둘 점**

- XGK·XGB는 % 없이 XG5000에 보이는 대로 (D100, M0010A). XGI는 크기 글자까지 (%MW100)
- 크기 글자(X·B·W·D·L)가 있으면 %는 빼도 같음 — %MW100 = MW100. 크기 글자 없이 %만 붙이지 말 것 — Bool에서 %M5와 M5는 다른 비트
- 크기 글자가 있으면 번호도 그 크기로 셈 — %MW100은 워드 100, %MD10은 워드 20\~21, %MX163은 워드 10의 비트 3
- P·M·K·F·L을 Bool로 읽으면 마지막 한 자리가 16진 비트 — M5(Bool)는 워드 0의 비트 5, M5(UInt16)는 워드 5
- XGI 입출력의 %IX0.0.0 형식은 못 읽음 — 비트 번호 하나로 (%IX10)
- 32·64비트 값은 낮은 번호의 워드가 하위

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `D100` | `D100` | 워드 디바이스 (P M K F T C U Z S L N D R ZR, XGI는 I Q W A) |
| `D100.A` | `D100.A` | 워드의 비트. 16진 한 자리 또는 0–15, Bool 전용 |
| `M0010A` | `M0010A` | P·M·K·F·L + Bool: 워드 번호 + 16진 비트 한 자리 (워드 10의 비트 A) |
| `%MW100` | `%MW100` | IEC 표기 워드. X=비트, B=바이트, W=워드, D=2워드, L=4워드 |
| `%MX163` | `%MX163` | IEC 표기 비트 번호 (워드 10의 비트 3), Bool 전용 |
| `D30:16` | `D30:16` | 문자열, 길이 1–1400 (생략 시 16), String 전용 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `D21.1` | Int16 | 비트 지정은 Bool 형식만 (Int16으로는 거부) |
| `%MX5` | Int16 | %…X는 Bool 형식만 |
| `D10:5` | UInt16 | :길이는 String 형식만 |
| `M001G` | Bool | 비트 자리는 16진 0–F |

<a id="melsec-mc"></a>

## 미쓰비시 MELSEC (MC 프로토콜 3E·4E·1E)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Bool | `D100.F` | D100의 비트 15 |
| Bool | `M10` | M10 접점 |
| Bool | `X1F` | X 16진 1F (Q·L·iQ-R) |
| Bool | `X17` | X17 (Q·L·iQ-R은 16진, iQ-F·FX3는 8진으로 셈) |
| Byte, SInt | `D100` | D100의 아래 바이트 |
| Word, Int16, UInt16, BCD | `D100` | D100 (워드 1개) |
| Int32, UInt32, Float, LBCD | `D100` | D100\~D101 (워드 2개) |
| Int64, UInt64, Double | `D100` | D100\~D103 (워드 4개) |
| String | `D30:16` | D30부터 16글자 |

**알아둘 점**

- 번호를 세는 법이 디바이스마다 다름 — D·R·ZR·M·L은 10진, W·B·SW·SB는 16진
- X·Y는 Q·L·iQ-R이 16진 (X1F), iQ-F·FX3는 8진 (X17)
- M·X·Y 같은 비트 디바이스를 숫자로 읽으려면 번호가 16의 배수 (M16)
- 타이머·카운터는 현재값 TN·CN, 접점 TS·CS
- iQ-F에는 V·DX·DY·ZR이 없고, FX3는 X·Y·M·S·TS·CS·TN·CN·D·R만 있음
- 1E 프레임 FX의 CN200\~CN255는 Int32·UInt32
- 32·64비트 값은 낮은 번호의 워드가 하위

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `D100` | `D100` | 워드 디바이스 10진 (D R ZR SD Z TN SN CN) |
| `W1A0` | `W1A0` | 16진 번호 디바이스 (X Y B W SB SW DX DY) |
| `M10` | `M10` | 비트 디바이스 (SM X Y M L F V S B …), Bool이면 접점 하나 |
| `D100.F` | `D100.F` | 워드의 비트. 16진 한 자리 또는 15 이하 10진, Bool 전용 |
| `D30:16` | `D30:16` | 문자열 글자 수 (생략 시 16), 워드 디바이스만 |
| `DHS100:20` | `DHS100:20` | 상위 바이트 먼저인 문자열 (DLS는 하위 먼저) |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `M10` | Int16 | 비트 디바이스를 워드 형식(Int16 등)으로 읽으려면 번호가 16의 배수 |
| `D100.F` | Int16 | 비트 지정은 Bool 형식만 (Int16으로는 거부) |
| `M10.3` | Bool | 비트 디바이스에는 .비트 불가 |
| `Q100` | Int16 | 없는 디바이스 이름 |

<a id="siemens-s7"></a>

## Siemens S7 (S7-300·400·1200·1500)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Bool | `DB1.DBX0.3` | DB1 바이트 0 비트 3 |
| Bool | `M10.0` | M 바이트 10 비트 0 |
| Bool | `I0.7` | 입력 0.7 |
| Byte, SInt | `DB1.DBB2` | 1바이트 |
| Word, Int16, UInt16, BCD | `DB10.DBW4` | 2바이트 |
| Int32, UInt32, Float, LBCD | `DB2.DBD8` | 4바이트 |
| Int64, UInt64, Double | `DB2.16` | 8바이트 |
| String | `DB1.DBB20:16` | DB1 바이트 20의 STRING\[16\] |

**알아둘 점**

- 번호는 바이트 위치 — DBW2는 바이트 2\~3, 다음 워드는 DBW4
- 크기 글자와 데이터 타입의 크기가 같아야 함 — B 1바이트, W 2바이트, D 4바이트. 8바이트(Double·Int64)는 크기 글자 없이 DB2.16
- TIA Portal의 %는 있어도 없어도 같음 — %DB1.DBW2 = DB1.DBW2. 독일식 E·A도 I·Q로 읽음
- 문자열은 TIA Portal의 STRING 타입만 — DB1.DBB20:16은 STRING\[16\]
- S7-1200·1500은 DB 속성의 「최적화된 블록 액세스」를 꺼야 이 주소로 읽힘

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `DB<n>.DBX<byte>.<bit>` | `DB1.DBX0.0` | DB 비트 (Bool, 비트 0–7) |
| `DB<n>.DBB<byte>` | `DB1.DBB20` | DB 1바이트 |
| `DB<n>.DBW<byte>` | `DB1.DBW2` | DB 2바이트 |
| `DB<n>.DBD<byte>` | `DB1.DBD4` | DB 4바이트 |
| `DB<n>.<byte>` | `DB2.16` | 크기 글자 생략 — 크기는 데이터 타입을 따름 |
| `DB<n>.DBB<byte>:<len>` | `DB1.DBB20:16` | S7 STRING, 길이 1–254 (생략 시 254) |
| `M / I(E) / Q(A)` | `MW20` | 메모리·입력·출력. 비트는 M10.0, 워드는 MW20, 바이트는 AB3 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `DB1.DBW0` | Float | 크기 글자와 형식 불일치 (Float은 DBD) |
| `DB1.DBX0` | Bool | Bool은 .비트 필요 (DB1.DBX0.0) |
| `DB1.DBX0.8` | Bool | 비트 번호 0–7 |
| `DB0.DBW0` | Int16 | DB 번호 1부터 |

<a id="keyence-kv"></a>

## 키엔스 KV (Host Link)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Bool | `R10015` | R 뱅크 100 비트 15 |
| Bool | `B1F` | B 16진 1F |
| Bool | `DM100.3` | DM100의 비트 3 |
| Bool | `T10` | 타이머 10 접점 |
| Byte, SInt | `DM100` | DM100의 아래 바이트 |
| Word, Int16, UInt16, BCD | `DM100` | DM100 (워드 1개) |
| Int32, UInt32, Float, LBCD | `DM100` | DM100\~DM101 (워드 2개) |
| Int64, UInt64, Double | `DM100` | DM100\~DM103 (워드 4개) |
| String | `DM100:16` | DM100부터 16글자 |

**알아둘 점**

- 릴레이(R·MR·LR·CR)는 마지막 두 자리가 비트 00\~15 — R10015는 100번 채널의 비트 15
- W·B·VB는 16진, DM·EM·FM은 10진
- KV STUDIO의 XYM 표기도 됨 — X10F = R1015
- 타이머·카운터(T·C·TC·TS·CC·CS)는 읽기 전용
- 32·64비트 값은 낮은 번호의 워드가 하위

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `DM100` | `DM100` | 10진 워드 (DM EM FM ZF TM CM VM) |
| `W1A` | `W1A` | 16진 워드 |
| `R10015` | `R10015` | 릴레이 (R MR LR CR): 뱅크 + 비트 두 자리 00–15 |
| `B1F` | `B1F` | 16진 비트 (B VB) |
| `DM100.3` | `DM100.3` | 워드의 비트 0–15 (10진), Bool 전용 |
| `DM100:16` | `DM100:16` | 문자열 — 길이 필수 (1–2000), String 전용 |
| `T10 / C3` | `T10` | 타이머·카운터. Bool=접점, 숫자=현재값 (읽기 전용) |
| `Z1` | `Z1` | 인덱스 레지스터 (Z1부터), Int32·UInt32·Float |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `R10005` | UInt16 | 릴레이를 숫자 형식(UInt16)으로 읽으려면 비트 00에서 시작 |
| `R1016` | Bool | 릴레이 비트 자리는 00–15 |
| `DM100` | String | String 형식은 :길이 필수 (DM100:16) |
| `Z1` | Int16 | Z는 Int32·UInt32·Float만 (Int16 거부) |

<a id="ethernet-ip"></a>

## Allen-Bradley EtherNet/IP (Logix·Micro800)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Int32 | `Motor1` | 컨트롤러 태그 |
| Float | `Motor1.Speed` | 구조체 멤버 |
| Float | `Temp[5]` | 배열 5번 요소 |
| Int16 | `Grid[2,3]` | 2차원 배열 요소 |
| Int32 | `Program:MainProgram.Count` | MainProgram의 Count |
| Bool | `Flags.3` | Flags의 비트 3 |

**알아둘 점**

- Studio 5000·CCW의 태그 이름을 그대로 씀. 데이터 타입에 따라 주소가 달라지지 않음
- 비트 번호는 맨 끝에만 (Flags.3)
- 디바이스 화면의 「태그 가져오기」로 고르면 직접 쓰지 않아도 됨

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `Tag` | `Motor1` | 컨트롤러 태그 |
| `Tag.Member` | `Motor1.Speed` | 구조체 멤버 |
| `Tag[i] / Tag[i,j]` | `Temp[5]` | 배열 요소, 인덱스 1–3개 |
| `Program:Name.Tag` | `Program:MainProgram.Count` | 프로그램 태그 |
| `Tag.n` | `Flags.3` | 맨 끝 숫자 = 비트 0–63 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `1Motor` | - | 이름은 글자 또는 \_로 시작 |
| `Temp[a]` | - | 인덱스는 숫자 |
| `Flags.64` | - | 비트 번호 0–63 |
| `Mo tor` | - | 공백 불가 |

<a id="modbus-tcp"></a>

## Modbus TCP·RTU

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Bool | `100003` | 입력 접점 오프셋 3 |
| Bool | `000007` | 코일 오프셋 7 |
| Bool | `400001.3` | 보관 레지스터 오프셋 1의 비트 3 |
| Bool | `300001.3` | 입력 레지스터 오프셋 1의 비트 3 |
| Byte, SInt | `400000` | 400000의 아래 바이트 |
| Word, Int16, UInt16, BCD | `400000` | 400000 (워드 1개) |
| Int32, UInt32, Float, LBCD | `400000` | 400000\~400001 (워드 2개) |
| Int64, UInt64, Double | `400000` | 400000\~400003 (워드 4개) |
| String | `400050:20` | 보관 레지스터 오프셋 50부터 20글자 |

**알아둘 점**

- 번호는 0부터 셈 — 400000이 첫 보관 레지스터. 매뉴얼의 40001번은 400000, 40010번은 400009
- 32비트 값은 레지스터 2개, 64비트 값은 4개. 값이 엉뚱하면 「워드 순서」(ABCD·CDAB·BADC·DCBA)를 바꿔 봄
- 문자열은 글자 수를 꼭 씀 (400050:20) — 안 쓰면 앞 2글자만 읽음
- 코일 10000번 이상은 6자리로 (010000). 5자리 10000은 입력 접점

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `4xxxxx` | `400000` | 보관 레지스터(FC3). 뒤 5자리 = 0부터 세는 오프셋 |
| `3xxxxx` | `300005` | 입력 레지스터(FC4), 읽기 전용 |
| `1xxxxx` | `100003` | 입력 접점(FC2), 읽기 전용 |
| `0xxxxx` | `000007` | 코일(FC1) |
| `4xxxxx.b / 3xxxxx.b` | `400001.3` | 레지스터의 비트 0–15. 입력 레지스터(3)의 비트는 읽기 전용 |
| `4xxxxx:n / 4xxxxx:nL` | `400050:20` | n글자 문자열(1–240, 레지스터 하나에 두 글자). L은 첫 글자가 아래 바이트 |
| `4xxxx / 3xxxx / 1xxxx` | `40001` | 5자리 표기. 40000–49999 보관, 30000–39999 입력 레지스터, 10000–19999 입력 접점 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `D100` | - | 숫자 아님 |
| `400001.16` | Bool | 비트 번호 0–15 |
| `100001.3` | Bool | 비트 지정은 레지스터(4·3)만 |
| `400050:20` | Int16 | 글자 수는 데이터 타입 String만 |
| `465536` | - | 오프셋 65535 초과 |

<a id="opc-ua-client"></a>

## OPC UA 클라이언트

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `ns=2;s=Device1.Tag1` | 문자열 NodeId |
| Float | `ns=2;s=Line1.Speed` | 문자열 NodeId |
| Int32 | `ns=2;i=1001` | 숫자 NodeId |
| Float | `ns=3;s="DB_Process"."Temp"` | Siemens 서버의 따옴표 포함 NodeId |

**알아둘 점**

- NodeId는 대소문자·따옴표까지 서버와 같게
- 디바이스 화면의 「태그 Browse」로 고르면 직접 쓰지 않아도 됨

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `ns=<n>;s=<문자열>` | `ns=2;s=Device1.Tag1` | 문자열 NodeId |
| `ns=<n>;i=<숫자>` | `ns=2;i=1001` | 숫자 NodeId |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `Device1.Tag1` | - | NodeId 형식 아님 — ns=2;s=… 필요 |

<a id="bacnet-ip"></a>

## BACnet/IP

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `AI:1` | 아날로그 입력 1 현재값 |
| Float | `AV:12.present-value` | 아날로그 값 12 현재값 |
| Bool | `BO:3@8` | 바이너리 출력 3, 우선순위 8로 쓰기 |
| UInt32 | `MSV:2` | 멀티스테이트 값 2 |
| Float | `AV:1.priority-array[8]` | 우선순위 배열 8번 |
| Bool | `AI:1.status-flags.fault` | fault 플래그 |

**알아둘 점**

- 속성을 안 쓰면 현재값(present-value)을 읽음
- 아날로그(AI·AO·AV)는 Float, 바이너리(BI·BO·BV)는 Bool
- 디바이스 화면의 「객체 가져오기」로 고르면 직접 쓰지 않아도 됨

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `<type>:<instance>` | `AI:1` | present-value. type: AI AO AV BI BO BV MSI MSO MSV 등 |
| `<type>:<instance>.<property>` | `AV:12.present-value` | 다른 속성 (이름 또는 번호) |
| `…@<priority>` | `BO:3@8` | 쓰기 우선순위 1–16 |
| `….<property>[n]` | `AV:1.priority-array[8]` | 배열 속성의 n번째 |
| `….status-flags.<flag>` | `AI:1.status-flags.fault` | in-alarm \| fault \| overridden \| out-of-service |
| `OBJ<n>:<instance>.<번호>` | `OBJ128:5.85` | 번호로 지정하는 오브젝트 형식·속성 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `AI1` | - | 형식과 인스턴스 사이 ':' 필요 |
| `XX:1` | - | 없는 오브젝트 형식 |
| `BO:3@17` | - | 우선순위 1–16 |
| `AV:1[8]` | - | \[n\] 앞에 속성 이름 필요 |

<a id="snmp"></a>

## SNMP

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| UInt32 | `1.3.6.1.2.1.1.3.0` | 가동 시간 (sysUpTime) |
| String | `1.3.6.1.2.1.1.5.0` | 장비 이름 (sysName) |
| UInt32 | `.1.3.6.1.2.1.2.2.1.10.1` | 1번 포트 수신 바이트 (ifInOctets) |

**알아둘 점**

- 값 하나짜리 OID는 끝에 .0을 붙임 (1.3.6.1.2.1.1.3.0)

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `OID` | `1.3.6.1.2.1.1.3.0` | 숫자 OID, 앞의 점 허용. MIB 이름(sysUpTime.0)은 받지 않음 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `sysUpTime.0` | UInt32 | MIB 이름은 받지 않음 — 숫자 OID로 |
| `1.3.x` | UInt32 | 숫자와 점만 |

<a id="mqtt-client"></a>

## MQTT 클라이언트

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `sensors/temp` | 숫자 메시지 |
| Float | `factory/line1;json=temperature` | JSON의 temperature |
| Float | `factory/line1;json=$.data.speed` | JSON 경로 지정 |
| String | `factory/line1;json=status` | 글자 값 |

**알아둘 점**

- 토픽은 대소문자까지 브로커와 같게. 철자는 저장할 때 검사하지 않음
- 와일드카드(+, #) 토픽은 읽기만

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `topic` | `sensors/temp` | 메시지 전체가 값 |
| `topic;json=경로` | `factory/line1;json=temperature` | JSON 메시지 안의 값 |
| `와일드카드 topic` | `factory/+/temp` | + · # 사용 가능 (읽기만) |

<a id="http-json"></a>

## HTTP/JSON (REST 호출)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `$.data.temperature` | data.temperature 값 |
| Float | `data.items[0].value` | 첫 항목의 value |
| Float | `$.e[name=CH-01].healthScore` | name이 CH-01인 항목의 healthScore |
| String | `$.e[name=CH-01].healthStatus` | 상태 글자 |
| Float | `X-Axis_OAVelocity` | 이름으로 찾는 값 |

**알아둘 점**

- 경로는 저장할 때 검사하지 않음 — 틀린 경로는 값이 Bad로 표시됨
- 이름은 대소문자까지 응답과 같게

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `$.a.b` | `$.data.temperature` | JSON 경로. $ 생략 가능 |
| `a.b[0].c` | `data.items[0].value` | 배열 순번 |
| `$.list[field=value].x` | `$.e[name=CH-01].healthScore` | 필드 값으로 배열 항목 선택 |
| `필드이름` | `X-Axis_OAVelocity` | 점·대괄호 없는 이름. 키 또는 {name,value} 쌍에서 검색 |
| `a\|b` | `temp\|temperature` | 앞에서부터 먼저 찾은 값 |
| `요청이름:필드` | `health:score` | requests의 해당 요청 응답에서 읽기 |

<a id="http-push"></a>

## HTTP Push (받기)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `temp` | 본문의 temp |
| Float | `line.speed` | line 안의 speed |
| Float | `$.values.VELOCITY_X` | values 안의 VELOCITY\_X |
| Float | `values.VELOCITY_X` | $ 생략형 |

**알아둘 점**

- 경로는 저장할 때 검사하지 않음 — 만든 뒤 값이 들어오는지 확인

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `필드` | `temp` | 본문 최상위 필드 |
| `a.b` | `line.speed` | 중첩 필드 |
| `$.a.b` | `$.values.VELOCITY_X` | JSON 경로 |
| `[n].필드` | `[0].temp` | 배열 본문의 n번째 |

<a id="sql-query"></a>

## 데이터베이스 조회 (SQL)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `temperature` | 첫 행의 temperature 칸 |
| Float | `[sensor_id=T1].value` | sensor\_id가 T1인 행의 value |
| String | `[sensor_id=T1].status` | 같은 행의 글자 칸 |
| Bool | `[line=A].running` | line이 A인 행의 running |

**알아둘 점**

- 칸 이름은 쿼리 결과의 열 이름 그대로
- 없는 칸 이름은 저장할 때 걸러지지 않음 — 값이 Bad로 표시됨

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `COLUMN` | `temperature` | 첫 행의 해당 칸 |
| `[key=value].COLUMN` | `[sensor_id=T1].value` | key 칸이 value인 행의 칸 |

<a id="custom-protocol"></a>

## 사용자 정의 프로토콜 (TCP·UDP·시리얼)

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `read_main.@3:i16be*0.1` | 바이트 3부터 부호 16비트(빅엔디언) × 0.1 |
| Bool | `read_main.@12:bit0` | 바이트 12의 비트 0 |
| String | `read_main.@0:str8` | 바이트 0부터 8글자 |
| Float | `status.#2:float` | 나눈 칸 중 세 번째 |
| Int16 | `status.#0:map(ST=1,US=0)` | 상태 글자를 수로 |
| Float | `scale.~1:number` | 정규식 그룹 1의 수 (단위 글자 무시) |
| Int32 | `scale.$count` | 받은 줄 수 |

**알아둘 점**

- 바이트 위치와 칸 순번은 모두 0부터
- 없는 트랜잭션 이름은 저장할 때 걸러지지 않음 — 그 태그만 Bad로 표시됨

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `<트랜잭션>.@<바이트위치>:<형식>[*배율][+더할값]` | `read_main.@3:i16be*0.1` | 바이너리 칸. 형식: u8 i8 u16be u16le i16be i16le u32be u32le i32be i32le f32be f32le f64be f64le bcd\<N\> bit\<0-7\> str\<N\> num\<N\> hex\<N\> |
| `<트랜잭션>.#<순번>:<형식>` | `status.#2:float` | 구분자로 나눈 칸 (첫 칸 #0). 형식: int float number str hex map(글자=수,…) |
| `<트랜잭션>.~<번호\|이름>:<형식>` | `scale.~1:number` | 트랜잭션 pattern(정규식)이 잡은 그룹 |
| `<트랜잭션>.$count \| $age \| $bad \| $raw` | `scale.$count` | 받은 줄 수, 마지막 수신 뒤 초, 체크섬 오류 줄 수, 마지막 응답 글자 |

**받지 않는 주소**

| 주소 | 데이터 타입 | 이유 |
|---|---|---|
| `read_main` | - | '트랜잭션이름.칸' 형식 필요 |
| `read_main.@3` | - | 칸 형식 없음 (예: @3:u16be) |
| `read_main.@3:bit9` | - | 비트 번호 0–7 |
| `read_main.3:u16be` | - | 칸은 @ # \~ $ 로 시작 |

<a id="simulator"></a>

## 시뮬레이터

**데이터 타입별**

| 데이터 타입 | 주소 | 읽는 값 |
|---|---|---|
| Float | `SINE(0,100,60)` | 0–100 사이 60초 주기 사인파 |
| Float | `RAMP(0,100,1)` | 초당 1씩 오르는 톱니파 |
| Float | `RANDOM(0,100)` | 0–100 난수 |
| Bool | `TOGGLE(1)` | 1초마다 반전 |
| Float | `CONST(42)` | 고정값 42 |
| Float | `USER` | 쓰기로 넣는 값 |

**알아둘 점**

- 함수 이름을 잘못 쓰면 오류 없이 태그 이름·단위로 추정한 값이 나옴

**주소 형식**

| 형식 | 예 | 뜻 |
|---|---|---|
| `SINE(min,max,period_s)` | `SINE(0,100,60)` | 사인파. 생략 시 0,100,60 |
| `RAMP(min,max,step)` | `RAMP(0,100,1)` | 톱니파. step은 초당 증가량. 생략 시 0,100,1 |
| `RANDOM(min,max)` | `RANDOM(0,100)` | 난수. 생략 시 0,100 |
| `TOGGLE(period_s)` | `TOGGLE(1)` | 주기마다 반전하는 Bool. 생략 시 1초 |
| `CONST(value)` | `CONST(42)` | 고정값. 숫자, true, 그 외는 문자열 |
| `USER` | `USER` | 쓴 값을 그대로 유지. 쓰기 전 0 |
| `그 외 글자` | `400001` | 태그 이름·단위로 추정한 범위의 그럴듯한 값 |
