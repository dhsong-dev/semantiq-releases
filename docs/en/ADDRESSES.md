# How to write tag addresses, by driver

[한국어](../ko/ADDRESSES.md)

What to write in the address field of a tag, for each driver. The forms apply from 1.0.0-rc.4.

The **data type** of the tag decides how much one address reads. On an LS PLC, `D100` reads 1 word as Int16, 2 words as Float (D100, D101) and 4 words as Double (D100 to D103).

## At a glance

Typical addresses for PLCs and Modbus. The other drivers use names or paths as addresses; see their sections below.

| Driver | Bool | Int16 | Float | Double | String |
|---|---|---|---|---|---|
| [LS Electric XGT (FEnet)](#ls-fenet) | `D100.A` | `D100` | `D100` | `D100` | `D30:16` |
| [Mitsubishi MELSEC (MC protocol 3E, 4E, 1E)](#melsec-mc) | `D100.F` | `D100` | `D100` | `D100` | `D30:16` |
| [Siemens S7 (S7-300, 400, 1200, 1500)](#siemens-s7) | `DB1.DBX0.3` | `DB10.DBW4` | `DB2.DBD8` | `DB2.16` | `DB1.DBB20:16` |
| [KEYENCE KV (Host Link)](#keyence-kv) | `R10015` | `DM100` | `DM100` | `DM100` | `DM100:16` |
| [Modbus TCP, RTU](#modbus-tcp) | `100003` | `400000` | `400000` | `400000` | `400050:20` |

## Drivers

- [LS Electric XGT (FEnet)](#ls-fenet)
- [Mitsubishi MELSEC (MC protocol 3E, 4E, 1E)](#melsec-mc)
- [Siemens S7 (S7-300, 400, 1200, 1500)](#siemens-s7)
- [KEYENCE KV (Host Link)](#keyence-kv)
- [Allen-Bradley EtherNet/IP (Logix, Micro800)](#ethernet-ip)
- [Modbus TCP, RTU](#modbus-tcp)
- [OPC UA client](#opc-ua-client)
- [BACnet/IP](#bacnet-ip)
- [SNMP](#snmp)
- [MQTT client](#mqtt-client)
- [HTTP/JSON (REST poll)](#http-json)
- [HTTP Push (inbound)](#http-push)
- [Database query (SQL)](#sql-query)
- [Custom protocol (TCP, UDP, serial)](#custom-protocol)
- [Simulator](#simulator)

<a id="ls-fenet"></a>

## LS Electric XGT (FEnet)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Bool | `D100.A` | Bit 10 of D100 |
| Bool | `M0010A` | Bit A of M word 10 |
| Bool | `P00001` | Bit 1 of P word 0 |
| Bool | `%MX163` | Bit 3 of M word 10 |
| Byte, SInt | `D100` | Low byte of D100 |
| Word, Int16, UInt16, BCD | `D100` | D100 (1 word) |
| Int32, UInt32, Float, LBCD | `D100` | D100–D101 (2 words) |
| Int64, UInt64, Double | `D100` | D100–D103 (4 words) |
| String | `D30:16` | 16 characters from D30 |

**Good to know**

- XGK · XGB: no %, as XG5000 shows it (D100, M0010A). XGI: with the size letter (%MW100)
- With a size letter (X · B · W · D · L) the % may be left out — %MW100 = MW100. Do not write % without a size letter — as a Bool, %M5 and M5 are different bits
- With a size letter the number counts in that size — %MW100 is word 100, %MD10 words 20–21, %MX163 bit 3 of word 10
- As a Bool, the last digit of P · M · K · F · L is the bit in hex — M5 (Bool) is bit 5 of word 0, M5 (UInt16) is word 5
- The XGI I/O form %IX0.0.0 is not read — write one bit number (%IX10)
- 32- and 64-bit values: the lower-numbered word is the low one

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `D100` | `D100` | Word device (P M K F T C U Z S L N D R ZR; on XGI also I Q W A) |
| `D100.A` | `D100.A` | Bit of a word. One hex digit or 0–15, Bool only |
| `M0010A` | `M0010A` | P · M · K · F · L as Bool: word number + one hex digit for the bit (bit A of word 10) |
| `%MW100` | `%MW100` | IEC form, word. X = bit, B = byte, W = word, D = 2 words, L = 4 words |
| `%MX163` | `%MX163` | IEC form, bit number (bit 3 of word 10), Bool only |
| `D30:16` | `D30:16` | Text, length 1–1400 (16 if left out), String only |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `D21.1` | Int16 | Only Bool takes a bit (refused for Int16) |
| `%MX5` | Int16 | %…X is for Bool only |
| `D10:5` | UInt16 | :length is for String only |
| `M001G` | Bool | The bit digit is hex 0–F |

<a id="melsec-mc"></a>

## Mitsubishi MELSEC (MC protocol 3E, 4E, 1E)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Bool | `D100.F` | Bit 15 of D100 |
| Bool | `M10` | Contact M10 |
| Bool | `X1F` | X, hex 1F (Q · L · iQ-R) |
| Bool | `X17` | X17 (counted in hex on Q · L · iQ-R, in octal on iQ-F · FX3) |
| Byte, SInt | `D100` | Low byte of D100 |
| Word, Int16, UInt16, BCD | `D100` | D100 (1 word) |
| Int32, UInt32, Float, LBCD | `D100` | D100–D101 (2 words) |
| Int64, UInt64, Double | `D100` | D100–D103 (4 words) |
| String | `D30:16` | 16 characters from D30 |

**Good to know**

- Numbers count differently per device — D · R · ZR · M · L in decimal, W · B · SW · SB in hex
- X · Y: hex on Q · L · iQ-R (X1F), octal on iQ-F · FX3 (X17)
- A bit device such as M · X · Y read as a number starts at a multiple of 16 (M16)
- Timers · counters: current value TN · CN, contact TS · CS
- iQ-F has no V · DX · DY · ZR; FX3 has only X · Y · M · S · TS · CS · TN · CN · D · R
- CN200–CN255 of an FX over the 1E frame are Int32 · UInt32
- 32- and 64-bit values: the lower-numbered word is the low one

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `D100` | `D100` | Word device, decimal (D R ZR SD Z TN SN CN) |
| `W1A0` | `W1A0` | Device numbered in hex (X Y B W SB SW DX DY) |
| `M10` | `M10` | Bit device (SM X Y M L F V S B …); as a Bool, one contact |
| `D100.F` | `D100.F` | Bit of a word. One hex digit, or decimal up to 15, Bool only |
| `D30:16` | `D30:16` | Text length (16 if left out), word devices only |
| `DHS100:20` | `DHS100:20` | Text with the high byte first (DLS: low byte first) |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `M10` | Int16 | A bit device read as a word (Int16 …) starts at a multiple of 16 |
| `D100.F` | Int16 | Only Bool takes a bit (refused for Int16) |
| `M10.3` | Bool | A bit device takes no .bit |
| `Q100` | Int16 | No such device name |

<a id="siemens-s7"></a>

## Siemens S7 (S7-300, 400, 1200, 1500)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Bool | `DB1.DBX0.3` | Bit 3 of byte 0 in DB1 |
| Bool | `M10.0` | Bit 0 of M byte 10 |
| Bool | `I0.7` | Input 0.7 |
| Byte, SInt | `DB1.DBB2` | 1 byte |
| Word, Int16, UInt16, BCD | `DB10.DBW4` | 2 bytes |
| Int32, UInt32, Float, LBCD | `DB2.DBD8` | 4 bytes |
| Int64, UInt64, Double | `DB2.16` | 8 bytes |
| String | `DB1.DBB20:16` | STRING\[16\] at byte 20 in DB1 |

**Good to know**

- Numbers are byte positions — DBW2 is bytes 2–3, the next word is DBW4
- The size letter must match the data type — B 1 byte, W 2 bytes, D 4 bytes. 8 bytes (Double · Int64): no size letter, DB2.16
- The % of TIA Portal makes no difference — %DB1.DBW2 = DB1.DBW2. German E · A are read as I · Q
- Strings: only the STRING type of TIA Portal — DB1.DBB20:16 is a STRING\[16\]
- On S7-1200 · 1500, “Optimized block access” of the DB must be off for these addresses

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `DB<n>.DBX<byte>.<bit>` | `DB1.DBX0.0` | DB bit (Bool, bits 0–7) |
| `DB<n>.DBB<byte>` | `DB1.DBB20` | DB, 1 byte |
| `DB<n>.DBW<byte>` | `DB1.DBW2` | DB, 2 bytes |
| `DB<n>.DBD<byte>` | `DB1.DBD4` | DB, 4 bytes |
| `DB<n>.<byte>` | `DB2.16` | No size letter — the size follows the data type |
| `DB<n>.DBB<byte>:<len>` | `DB1.DBB20:16` | S7 STRING, length 1–254 (254 if left out) |
| `M / I(E) / Q(A)` | `MW20` | Memory · inputs · outputs. Bit M10.0, word MW20, byte AB3 |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `DB1.DBW0` | Float | The size letter does not match the type (Float is DBD) |
| `DB1.DBX0` | Bool | A Bool needs a .bit (DB1.DBX0.0) |
| `DB1.DBX0.8` | Bool | Bits are 0–7 |
| `DB0.DBW0` | Int16 | DB numbers start at 1 |

<a id="keyence-kv"></a>

## KEYENCE KV (Host Link)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Bool | `R10015` | R bank 100, bit 15 |
| Bool | `B1F` | B, hex 1F |
| Bool | `DM100.3` | Bit 3 of DM100 |
| Bool | `T10` | Contact of timer 10 |
| Byte, SInt | `DM100` | Low byte of DM100 |
| Word, Int16, UInt16, BCD | `DM100` | DM100 (1 word) |
| Int32, UInt32, Float, LBCD | `DM100` | DM100–DM101 (2 words) |
| Int64, UInt64, Double | `DM100` | DM100–DM103 (4 words) |
| String | `DM100:16` | 16 characters from DM100 |

**Good to know**

- Relays (R · MR · LR · CR): the last two digits are the bit 00–15 — R10015 is bit 15 of channel 100
- W · B · VB count in hex, DM · EM · FM in decimal
- The XYM notation of KV STUDIO works too — X10F = R1015
- Timers · counters (T · C · TC · TS · CC · CS) are read-only
- 32- and 64-bit values: the lower-numbered word is the low one

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `DM100` | `DM100` | Decimal word (DM EM FM ZF TM CM VM) |
| `W1A` | `W1A` | Hex word |
| `R10015` | `R10015` | Relay (R MR LR CR): bank + two digits for the bit, 00–15 |
| `B1F` | `B1F` | Hex bit (B VB) |
| `DM100.3` | `DM100.3` | Bit 0–15 of a word (decimal), Bool only |
| `DM100:16` | `DM100:16` | Text — length required (1–2000), String only |
| `T10 / C3` | `T10` | Timer · counter. Bool = contact, number = current value (read only) |
| `Z1` | `Z1` | Index register (from Z1), Int32 · UInt32 · Float |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `R10005` | UInt16 | A relay read as a number (UInt16) starts at bit 00 |
| `R1016` | Bool | Relay bits are 00–15 |
| `DM100` | String | String needs a :length (DM100:16) |
| `Z1` | Int16 | Z is Int32 · UInt32 · Float only (Int16 refused) |

<a id="ethernet-ip"></a>

## Allen-Bradley EtherNet/IP (Logix, Micro800)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Int32 | `Motor1` | Controller tag |
| Float | `Motor1.Speed` | Member of a structure |
| Float | `Temp[5]` | Element 5 of an array |
| Int16 | `Grid[2,3]` | Element of a two-dimensional array |
| Int32 | `Program:MainProgram.Count` | Count in MainProgram |
| Bool | `Flags.3` | Bit 3 of Flags |

**Good to know**

- Tag names as in Studio 5000 · CCW. The address does not change with the data type
- A bit number goes at the very end only (Flags.3)
- “Import tags” on the device page picks tags, so nothing has to be typed

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `Tag` | `Motor1` | Controller tag |
| `Tag.Member` | `Motor1.Speed` | Member of a structure |
| `Tag[i] / Tag[i,j]` | `Temp[5]` | Array element, 1–3 indexes |
| `Program:Name.Tag` | `Program:MainProgram.Count` | Program tag |
| `Tag.n` | `Flags.3` | A number at the very end = bit 0–63 |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `1Motor` | - | A name starts with a letter or \_ |
| `Temp[a]` | - | An index is a number |
| `Flags.64` | - | Bits are 0–63 |
| `Mo tor` | - | No spaces |

<a id="modbus-tcp"></a>

## Modbus TCP, RTU

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Bool | `100003` | Discrete input, offset 3 |
| Bool | `000007` | Coil, offset 7 |
| Bool | `400001.3` | Bit 3 of the holding register at offset 1 |
| Bool | `300001.3` | Bit 3 of the input register at offset 1 |
| Byte, SInt | `400000` | Low byte of 400000 |
| Word, Int16, UInt16, BCD | `400000` | 400000 (1 word) |
| Int32, UInt32, Float, LBCD | `400000` | 400000–400001 (2 words) |
| Int64, UInt64, Double | `400000` | 400000–400003 (4 words) |
| String | `400050:20` | 20 characters from the holding register at offset 50 |

**Good to know**

- Counted from 0 — 400000 is the first holding register. 40001 in a manual is 400000, 40010 is 400009
- A 32-bit value takes 2 registers, a 64-bit value 4. If the value makes no sense, try another word order (ABCD · CDAB · BADC · DCBA)
- A string needs its length (400050:20) — without it only the first 2 characters are read
- Coils from 10000 on are written with six digits (010000). Five-digit 10000 is a discrete input

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `4xxxxx` | `400000` | Holding register (FC3). The last 5 digits are the offset, counted from 0 |
| `3xxxxx` | `300005` | Input register (FC4), read only |
| `1xxxxx` | `100003` | Discrete input (FC2), read only |
| `0xxxxx` | `000007` | Coil (FC1) |
| `4xxxxx.b / 3xxxxx.b` | `400001.3` | Bit 0–15 of a register. Bits of an input register (3) are read only |
| `4xxxxx:n / 4xxxxx:nL` | `400050:20` | Text of n characters (1–240, two per register). L: the first character is in the low byte |
| `4xxxx / 3xxxx / 1xxxx` | `40001` | Five-digit form. 40000–49999 holding, 30000–39999 input registers, 10000–19999 discrete inputs |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `D100` | - | Not a number |
| `400001.16` | Bool | Bits are 0–15 |
| `100001.3` | Bool | Only registers (4 · 3) have bits |
| `400050:20` | Int16 | A length is for the data type String only |
| `465536` | - | Offset above 65535 |

<a id="opc-ua-client"></a>

## OPC UA client

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `ns=2;s=Device1.Tag1` | Text NodeId |
| Float | `ns=2;s=Line1.Speed` | Text NodeId |
| Int32 | `ns=2;i=1001` | Numeric NodeId |
| Float | `ns=3;s="DB_Process"."Temp"` | NodeId with quotes, from a Siemens server |

**Good to know**

- The NodeId matches the server exactly: upper and lower case, quotes
- “Browse tags” on the device page picks nodes, so nothing has to be typed

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `ns=<n>;s=<text>` | `ns=2;s=Device1.Tag1` | Text NodeId |
| `ns=<n>;i=<number>` | `ns=2;i=1001` | Numeric NodeId |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `Device1.Tag1` | - | Not a NodeId — ns=2;s=… is needed |

<a id="bacnet-ip"></a>

## BACnet/IP

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `AI:1` | Present value of analog input 1 |
| Float | `AV:12.present-value` | Present value of analog value 12 |
| Bool | `BO:3@8` | Binary output 3, written with priority 8 |
| UInt32 | `MSV:2` | Multi-state value 2 |
| Float | `AV:1.priority-array[8]` | Slot 8 of the priority array |
| Bool | `AI:1.status-flags.fault` | Fault flag |

**Good to know**

- Without a property the present value is read
- Analog (AI · AO · AV) is Float, binary (BI · BO · BV) is Bool
- “Import objects” on the device page picks objects, so nothing has to be typed

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `<type>:<instance>` | `AI:1` | present-value. type: AI AO AV BI BO BV MSI MSO MSV and others |
| `<type>:<instance>.<property>` | `AV:12.present-value` | Another property (name or number) |
| `…@<priority>` | `BO:3@8` | Write priority 1–16 |
| `….<property>[n]` | `AV:1.priority-array[8]` | Item n of an array property |
| `….status-flags.<flag>` | `AI:1.status-flags.fault` | in-alarm \| fault \| overridden \| out-of-service |
| `OBJ<n>:<instance>.<number>` | `OBJ128:5.85` | Object type and property given by number |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `AI1` | - | A ':' is needed between type and instance |
| `XX:1` | - | No such object type |
| `BO:3@17` | - | Priority is 1–16 |
| `AV:1[8]` | - | \[n\] needs a property name before it |

<a id="snmp"></a>

## SNMP

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| UInt32 | `1.3.6.1.2.1.1.3.0` | Uptime (sysUpTime) |
| String | `1.3.6.1.2.1.1.5.0` | Device name (sysName) |
| UInt32 | `.1.3.6.1.2.1.2.2.1.10.1` | Bytes received on port 1 (ifInOctets) |

**Good to know**

- The OID of a single value ends in .0 (1.3.6.1.2.1.1.3.0)

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `OID` | `1.3.6.1.2.1.1.3.0` | Numeric OID, a leading dot is fine. MIB names (sysUpTime.0) are not taken |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `sysUpTime.0` | UInt32 | MIB names are not taken — use the numeric OID |
| `1.3.x` | UInt32 | Digits and dots only |

<a id="mqtt-client"></a>

## MQTT client

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `sensors/temp` | Numeric message |
| Float | `factory/line1;json=temperature` | temperature in the JSON |
| Float | `factory/line1;json=$.data.speed` | With a JSON path |
| String | `factory/line1;json=status` | Text value |

**Good to know**

- The topic matches the broker exactly, upper and lower case too. Spelling is not checked when saved
- A topic with a wildcard (+, #) is read-only

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `topic` | `sensors/temp` | The whole message is the value |
| `topic;json=path` | `factory/line1;json=temperature` | A value inside a JSON message |
| `topic with a wildcard` | `factory/+/temp` | + · # may be used (read only) |

<a id="http-json"></a>

## HTTP/JSON (REST poll)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `$.data.temperature` | Value of data.temperature |
| Float | `data.items[0].value` | value of the first item |
| Float | `$.e[name=CH-01].healthScore` | healthScore of the item whose name is CH-01 |
| String | `$.e[name=CH-01].healthStatus` | Status text |
| Float | `X-Axis_OAVelocity` | A value found by name |

**Good to know**

- A path is not checked when saved — a wrong one shows as a Bad value
- Names match the reply exactly, upper and lower case too

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `$.a.b` | `$.data.temperature` | JSON path. $ may be left out |
| `a.b[0].c` | `data.items[0].value` | Position in an array |
| `$.list[field=value].x` | `$.e[name=CH-01].healthScore` | Picks an array item by the value of a field |
| `fieldname` | `X-Axis_OAVelocity` | A name without dots or brackets. Searched among keys and {name,value} pairs |
| `a\|b` | `temp\|temperature` | The first of them that is found |
| `request:field` | `health:score` | Reads the reply of that entry in requests |

<a id="http-push"></a>

## HTTP Push (inbound)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `temp` | temp in the body |
| Float | `line.speed` | speed inside line |
| Float | `$.values.VELOCITY_X` | VELOCITY\_X inside values |
| Float | `values.VELOCITY_X` | Without the $ |

**Good to know**

- A path is not checked when saved — check that values arrive

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `field` | `temp` | Top-level field of the body |
| `a.b` | `line.speed` | Nested field |
| `$.a.b` | `$.values.VELOCITY_X` | JSON path |
| `[n].field` | `[0].temp` | Item n of a body that is an array |

<a id="sql-query"></a>

## Database query (SQL)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `temperature` | temperature of the first row |
| Float | `[sensor_id=T1].value` | value of the row whose sensor\_id is T1 |
| String | `[sensor_id=T1].status` | Text column of the same row |
| Bool | `[line=A].running` | running of the row whose line is A |

**Good to know**

- Column names as in the query result
- A column that does not exist is not caught when saved — the value shows as Bad

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `COLUMN` | `temperature` | That column of the first row |
| `[key=value].COLUMN` | `[sensor_id=T1].value` | Column of the row whose key column is value |

<a id="custom-protocol"></a>

## Custom protocol (TCP, UDP, serial)

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `read_main.@3:i16be*0.1` | Signed 16-bit (big-endian) from byte 3, × 0.1 |
| Bool | `read_main.@12:bit0` | Bit 0 of byte 12 |
| String | `read_main.@0:str8` | 8 characters from byte 0 |
| Float | `status.#2:float` | The third of the split fields |
| Int16 | `status.#0:map(ST=1,US=0)` | Status text as a number |
| Float | `scale.~1:number` | Number in regex group 1 (unit letters ignored) |
| Int32 | `scale.$count` | Lines received |

**Good to know**

- Byte positions and field numbers both start at 0
- A transaction name that does not exist is not caught when saved — only that tag shows as Bad

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `<transaction>.@<byte position>:<type>[*scale][+offset]` | `read_main.@3:i16be*0.1` | Binary field. Types: u8 i8 u16be u16le i16be i16le u32be u32le i32be i32le f32be f32le f64be f64le bcd\<N\> bit\<0-7\> str\<N\> num\<N\> hex\<N\> |
| `<transaction>.#<field number>:<type>` | `status.#2:float` | Field split by the separator (the first is #0). Types: int float number str hex map(text=number,…) |
| `<transaction>.~<number\|name>:<type>` | `scale.~1:number` | Group caught by the transaction's pattern (regular expression) |
| `<transaction>.$count \| $age \| $bad \| $raw` | `scale.$count` | Lines received, seconds since the last one, lines with a wrong checksum, text of the last reply |

**Addresses that are refused**

| Address | Data type | Why |
|---|---|---|
| `read_main` | - | It must be 'transaction.field' |
| `read_main.@3` | - | No field type (e.g. @3:u16be) |
| `read_main.@3:bit9` | - | Bits are 0–7 |
| `read_main.3:u16be` | - | A field starts with @ # \~ or $ |

<a id="simulator"></a>

## Simulator

**By data type**

| Data type | Address | What it reads |
|---|---|---|
| Float | `SINE(0,100,60)` | Sine wave from 0 to 100 over 60 seconds |
| Float | `RAMP(0,100,1)` | Sawtooth rising by 1 per second |
| Float | `RANDOM(0,100)` | Random number from 0 to 100 |
| Bool | `TOGGLE(1)` | Flips every second |
| Float | `CONST(42)` | Fixed value 42 |
| Float | `USER` | The value written to it |

**Good to know**

- A misspelt function name gives no error: a value guessed from the tag name and unit comes instead

**Address forms**

| Form | Example | Meaning |
|---|---|---|
| `SINE(min,max,period_s)` | `SINE(0,100,60)` | Sine wave. Default 0,100,60 |
| `RAMP(min,max,step)` | `RAMP(0,100,1)` | Sawtooth. step is the rise per second. Default 0,100,1 |
| `RANDOM(min,max)` | `RANDOM(0,100)` | Random number. Default 0,100 |
| `TOGGLE(period_s)` | `TOGGLE(1)` | Bool that flips every period. Default 1 second |
| `CONST(value)` | `CONST(42)` | Fixed value. A number, true, anything else is text |
| `USER` | `USER` | Keeps the value written to it. 0 before the first write |
| `Any other text` | `400001` | A plausible value in a range guessed from the tag name and unit |
