# MCP (AI 연동)

AI 도구(Claude Code, Claude Desktop 등)가 `POST /mcp`로 게이트웨이를 읽고 고칩니다. 설정 → 외부 접속 → 「AI 연동 (MCP)」(Admin). 도구는 모두 게이트웨이의 REST 경로를 그대로 부르므로, 토큰을 만든 계정이 화면에서 할 수 있는 것만 됩니다(메뉴 권한·라이선스 그대로).

## 토큰의 도구 범위

| 범위 | 도구 | 쓰는 곳 |
|---|---|---|
| 전체 (`full`) | 읽기 + 고치기 전부. 태그 리스트를 계획 번호로 적용하는 도구만 「태그 구성」에 따로 | 기본. 이 설정 전에 만든 토큰도 전체 |
| 태그 구성 (`tagSetup`) | 22개: 채널·디바이스 만들기, 태그 리스트를 계획으로 미리보고 적용하기, 적용 뒤 확인 | 태그 리스트를 넣어 등록시킬 AI. 아래 「태그 리스트 등록하기」 |
| 읽기 전용 (`readOnly`) | 읽기 도구 전부 | 보기만 시킬 AI |
| 요약 (소형 모델용, `compact`) | 12개, 설명 한 줄 | 로컬 소형 모델 |

- 토큰 만들 때 「도구」에서 고릅니다. 목록의 「도구」 칸에서 언제든 바꿉니다(비밀값은 그대로). 바꾼 것은 설정 변경 이력에 남습니다.
- 화면 없이(설치부터 AI에게 맡길 때): 서버 PC에서 아래 명령으로 만듭니다. 서버를 다시 켤 필요가 없습니다. 표준 출력에는 토큰만 나오고(한 번만, 저장하지 않음), 접속 방법은 표준 오류에 나옵니다. 구성 DB의 주인 계정만 실행할 수 있어 네트워크에서는 부를 수 없습니다. 만든 토큰은 화면 목록에 보이고 거기서 지웁니다.

| 설치 형태 | 명령 (`--tools` 없으면 `full`, `--account` 없으면 `master`) |
|---|---|
| Linux 서비스 | `sudo -u semantiq env SEMANTIQ_INSTALL_KIND=systemd /opt/semantiq/semantiq-api account mcp-token claude --tools tagSetup` |
| Windows 서비스 | 관리자 PowerShell: `$env:SEMANTIQ_INSTALL_KIND='windows-service'; & "$env:ProgramFiles\SemantiQ\semantiq-api.exe" account mcp-token claude --tools tagSetup` |
| Docker | `docker exec -u semantiq <api 컨테이너> /app/semantiq-api account mcp-token claude --tools tagSetup` |

- API: `POST /api/settings/mcp-tokens {name, profile}`, `PATCH /api/settings/mcp-tokens/{id} {profile}`.
- 범위 밖 도구를 부르면 `Tool not in this token's set (compact): …`.
- 요약 범위의 도구: `get_overview`, `search_tags`, `read_tag_values`, `query_history`, `list_active_alarms`, `alarm_history`, `get_device_diagnostics`, `health_list`, `health_alerts`, `health_source`, `health_loop_list`, `health_energy_list`.

## 자체 서명 인증서로 접속하기

AI 도구는 브라우저와 달리 경고를 넘길 수 없으므로 서버 인증서를 믿게 해야 합니다. 새 설치의 자체 서명 인증서에는 `localhost`, 서버 PC의 이름, 첫 시작 때의 IPv4 주소가 들어 있습니다. 그중 하나로 접속합니다.

1. 인증서 받기: 설정 → 보안 → 「웹 인증서」 → 「인증서 내려받기」, 또는 서버 PC의 `<데이터 폴더>/web-tls/server.crt`(Linux 서비스 `/var/lib/semantiq/local/web-tls/server.crt`). 키 파일(`server.key`)은 복사하지 않습니다.
2. Claude Code: `NODE_EXTRA_CA_CERTS=<받은 파일> claude`, 등록은 `claude mcp add --transport http semantiq https://<이름 또는 IP>:8443/mcp --header "Authorization: Bearer <토큰>"`

`ERR_TLS_CERT_ALTNAME_INVALID`가 나오면 인증서에 그 이름이 없는 것입니다(IP가 바뀌었거나, 2026-12-30 전에 설치함). 「웹 인증서」 → 「자체 서명 이름」에 넣으면 인증서를 새로 만듭니다. 그러면 1부터 다시 합니다.

## 라이선스와 남은 시간

`get_overview`의 `license`에 라이선스가 있는지(`isLicensed`, `isTrial`, `expiresAt`), 없을 때 이번에 켠 뒤 남은 데모 시간(`demoRemainingSeconds`), 멈췄는지(`stopped`), 설명(`message`)이 있습니다. 데모 시간이 끝나 수집이 멈춘 뒤의 `query_history`는 이력이 없는 이유로 라이선스를 말합니다.

## 답의 크기

- 읽기 도구의 답은 24 KB(요약 범위 6 KB)까지입니다. 넘으면 가장 긴 목록을 잘라 `page: {total, offset, returned, truncated, next}`를 붙입니다. 다음 쪽은 `offset`, 또는 필터로 좁힙니다.
- `limit`을 크게 줘도 이 한도는 그대로입니다(2026-12-14부터. 전에는 `limit`을 주면 150 KB까지).
- 고쳐서 다시 보내는 문서(`get_dashboard`, `get_hmi_screen`, `get_config {id}`)와 안내(`get_hmi_guide`, `get_driver_guide`, `get_guide`)는 자르지 않습니다(150 KB 넘으면 끝을 자르고 표시).

2026-12-14에 바뀐 기본값:

| 도구 | 기본 답 | 더 받기 |
|---|---|---|
| `search_tags` | 짧은 줄(`id`, `device`, `tag`, `dataType`, `unit`, `value`, `quality`; 빈 칸 생략) 50개와 `total`, `offset`, `returned`, `next` | `detail: true` 모든 칸, `offset`(= `next.offset`) 다음 쪽 |
| `list_alarm_rules` | 짧은 줄(`id`, `tagId`, `tag`, `type`, `limit`, `severity`, `enabled`) 50개와 `total`·`next` | `tagId`, `deviceId`, `enabledOnly`, `limit`(최대 500), `offset`. 규칙 전체는 `get_config {area:"alarm-rules", id}` |
| `get_config` (id 없이, 목록 영역) | 짧은 줄 50개, `count`(전체 수), `total`·`next`, 영역의 `note` | `limit`(최대 500), `offset` |
| `get_hmi_guide` | 절 목록(1 KB 이하) | `topic`(예: `objects`, `iso`) 한 절, `topic: "all"` 전체 |
| `list_config_areas` | `key`, `title`과 안 되는 작업만(`create`·`update`·`delete: false`, `single: true`) | `area` 주면 그 영역의 형식·주의점 |
| `get_guide` (새 도구) | 안내 목록 | `topic`: `dashboard`(대시보드 문서 형식), `tag-changes`(`apply_tag_changes` 항목), `quality`(`reasonKind`), `history`(이력을 파일·SQL로 많이 받기) — 전에는 도구 설명에 있던 것 |

- `get_hmi_screen`·`delete_hmi_screen`은 `screenId`, `get_dashboard`·`delete_dashboard`는 `dashboardId`도 `id`로 받습니다.
- 인자가 빠지거나 틀리면 오류 끝에 그 도구의 인자(`id(필수)` 등)와 모르는 인자를 붙입니다.

## AI가 바꾸지 않는 설정

`save_config`는 아래를 거절하고 아무것도 저장하지 않습니다(「보안 설정은 AI가 바꾸지 않습니다 — …」). 빼고 보내면 지금 값이 유지됩니다.

| 영역 | 항목 |
|---|---|
| `opcua-settings` | 접속 정책, 보안 정책, 보안 없음 허용, 모든 클라이언트 인증서 신뢰, 사용자 이름·비밀번호, 익명 쓰기 허용 |
| `mqtt-publish` | 브로커의 사용자 이름·비밀번호·TLS, 비밀번호가 저장된 브로커의 주소 |
| `mqtt-publish` | Sparkplug 「받는 쪽에서 값 쓰기 허용」(`allowCommands`) 켜기와 쓰기 계정(`commandAccount`). 장비에 값을 쓰게 하는 설정이라서입니다. 끄기는 됩니다(2026-12-22부터) |

## 태그 리스트 등록하기 (「태그 구성」 범위)

AI가 엑셀 같은 리스트를 읽어 태그를 만들 때는 이 범위의 토큰을 씁니다. AI가 미리보기에서 본 내용을 적용할 때 다시 적어 보내지 않고 **계획 번호**만 보내므로, 확인한 것과 저장되는 것이 같습니다.

1. `preview_tag_import` — 리스트 전체를 검사합니다. 저장하지 않습니다. 줄마다 `sourceRow`(원본의 줄 번호)를 넣고, 등록하지 않는 줄은 `skippedRows`에 이유와 함께, 원본의 전체 줄 수는 `expectedRowCount`에 넣습니다. 모르는 타입은 `dataType: "unknown"`.
2. AI가 `counts`와 `problems`를 사용자에게 보여 줍니다.
3. `apply_tag_plan {planId}` — 저장합니다. 확인이 필요한 문제가 있었으면 그 `code`를 `acknowledged`에 넣습니다.
4. `check_tag_readings {planId}` — 값이 읽히는지, 안 읽히면 왜인지 봅니다.

고치기는 `preview_tag_update` → `apply_tag_plan`, 지우기는 `preview_tag_delete` → `apply_tag_delete {planId, confirm: true}`입니다. 지우기를 따로 둔 것은 AI 앱이 「지우는 도구」를 따로 물어볼 수 있게 하기 위해서입니다.

| `problems`의 `level` | `code` |
|---|---|
| `block` (고쳐야 적용됨) | `ROW_COUNT_MISMATCH` 줄 수가 안 맞음, `MISSING_NAME`, `DUPLICATE_NAME`, `DATA_TYPE_UNKNOWN`, `BAD_DATA_TYPE`, `BAD_ADDRESS`, `MISSING_ADDRESS`, `UNKNOWN_FIELD`, `BAD_VALUE`, `DUPLICATE_SOURCE_ROW`, `MISSING_SOURCE_NUMBER`, `TAG_NOT_FOUND` 등 |
| `confirm` (사용자가 괜찮다고 하면 적용됨) | `DUPLICATE_ADDRESS` 같은 주소, `OVERLAPPING_ADDRESS` 겹치는 주소(예: `D100`이 Float이면 `D101`과 겹침), `DIRECTION_UNKNOWN` 방향을 모름, `MISSING_SOURCE_ROW` 원본의 줄 번호가 빔 |

- 계획은 만든 토큰만, 미리본 뒤 30분 동안, 한 번만 적용할 수 있습니다. 서버를 다시 켜면 없어집니다. 그 사이 그 디바이스나 태그가 바뀌면 `PLAN_STALE`로 거절합니다.
- 전부 저장되거나 하나도 저장되지 않습니다. 한 번에 2,000줄까지.
- `semanticLabel`(뜻이 드러나는 이름), `normalMin`·`normalMax`(정상 범위)도 줄에 넣을 수 있습니다. 고칠 때 `normalMin: null`은 비우기입니다. 원본에 없는 값을 AI가 지어내지 않게 하십시오.
- `direction`은 계획에 적어 둘 뿐 태그에 저장하지 않습니다. 「쓰기 허용」은 이 도구로 켤 수 없습니다.
- 주소 겹침은 비트끼리, 워드끼리만 봅니다. 워드 태그와 그 워드의 비트 태그를 같이 두는 것은 흔한 방식이라 알리지 않습니다. 시뮬레이터로 도는 디바이스는 보지 않습니다.
- `test_device_connection`, `browse_opcua_server`는 저장된 디바이스에만 접속합니다. 주소나 비밀번호를 인자로 받지 않습니다. 수집 중인 디바이스에는 따로 접속하지 않습니다(연결 수가 적은 PLC의 수집을 끊지 않게).

**서버가 막지 못하는 것**: 사용자가 정말 보았는지는 서버가 알 수 없습니다. `expectedRowCount`와 `acknowledged`도 AI가 채우는 값이라 실수는 잡지만 일부러 건너뛰는 것은 못 막습니다. 주소와 타입이 형식에 맞아도 원본을 잘못 읽었을 수 있으므로 적용 뒤 값을 현장 값과 비교해야 합니다. 리스트의 내용은 AI 회사의 서버로 나갑니다 — 고객의 자료이면 먼저 고객의 동의를 받으십시오.

## 태그의 뜻 (`search_tags`)

AI가 값을 해석하려면 그 태그가 무엇인지 알아야 합니다. `search_tags`는 이름·주소·코드와 함께 설명, 의미 이름, 표시 이름에서도 찾습니다.

| 항목 | 어디서 넣나 | 답에 나오는 곳 |
|---|---|---|
| `unit`, `description` | 태그 창, 리스트 등록 | 기본 답 |
| `normalMin`·`normalMax` 정상 범위 | 태그 창 「스케일」의 「정상 범위」, 태그 표, CSV(`Normal Min`, `Normal Max`), 리스트 등록 | 기본 답 |
| `semanticLabel` 의미 이름, `displayName` | 리스트 등록·고치기, CSV | `detail: true` |
| `rangeMin`·`rangeMax` 값 범위(계기의 유효 범위) | 태그 창 | `detail: true` |
| `equipment` `[{name, role}]` 어느 설비의 무엇인가 | 라이브러리의 설비 인스턴스(`save_config {area: "equipment-instances"}`), Health의 설비 | `detail: true` |

- **정상 범위는 정보일 뿐입니다.** 벗어나도 알람이 나거나 값이 버려지지 않습니다. 알람은 알람 규칙으로, 튀는 값 버리기는 「범위 밖 값 거부」로 합니다.
- `equipment`는 그 토큰의 계정이 볼 수 있는 것만 나옵니다. Health의 설비는 예지보전 라이선스가 있을 때 나옵니다. `health_source`의 `tags`는 그 설비가 쓰는 태그와 역할입니다.
- SQL 접속의 `tags` 표에도 `description`, `semantic_label`, `normal_min`, `normal_max`가 나옵니다. 이력을 PostgreSQL에 저장하는 설치에서는 그 PostgreSQL의 `tags` 표에 설명과 정상 범위가 아직 들어가지 않습니다.

## 미리보기 후 저장 (`dryRun`)

| 도구 | 기본 |
|---|---|
| `apply_tag_changes` | 미리보기 |
| `create_channel`, `create_device`, `update_device` | 미리보기 (2026-12-30부터) |
| `save_config` 모든 영역 | 미리보기 (2026-12-30부터) |
| `save_hmi_screen` | 미리보기 (2026-12-14부터) |
| `save_dashboard` | 미리보기 (2026-12-14부터) |

1. 도구를 `dryRun` 없이 부릅니다 → 저장하지 않고 미리보기를 받습니다: `action`(`create`·`update`·`unchanged`), 바뀌는 칸 `fields`, 오브젝트·패널의 `added`·`removed`·`changed`(id, 종류, 이름; 목록은 40개까지, 넘으면 `more`), 제어 조건이 바뀌면 `controlConditionChanged`.
2. AI가 미리보기를 사용자에게 보여 줍니다.
3. 사용자가 확인하면 같은 내용(같은 id)에 `dryRun: false`를 붙여 다시 부릅니다 → 저장됩니다.

- 미리보기도 저장과 같은 검사를 다 합니다(권한, 제어 조건 Admin 전용, 이름 중복, 폴더 이동, 개수 한도). 거절 문구도 같습니다.
- 미리보기는 저장도, 설정 변경 이력도 남기지 않습니다.
- REST: `PUT /api/hmi/screens/{id}?dryRun=true`, `PUT /api/v2/dashboards/{id}?dryRun=true`. 웹 화면의 저장은 그대로입니다.
- 이전처럼 바로 저장하던 스크립트는 `dryRun: false`를 붙여야 합니다.
- `create_channel`·`create_device`·`update_device`와 `save_config`의 나머지 영역은 지금 값과 보낸 값의 비교(`fields`)만 보여 줍니다. 권한·값 검사는 저장할 때 합니다. 보낸 문서에 없는 칸은 `leftOut`, 디바이스를 고칠 때 수집이 멈추거나 다시 접속하면 `impact`에 적힙니다.
- 고치는 도구는 모르는 인자를 거절합니다(전에는 말없이 무시). `settings`·`changes`의 모르는 칸도 거절합니다.

`apply_tag_changes`는 2026-12-30부터 다음을 거절하고, 틀린 줄을 한꺼번에 모두 알려 줍니다: 모르는 칸(`datatype` → 「'dataType'?」), 새 태그의 `dataType` 누락, 값의 형식 오류, `isWritable: true`(「쓰기 허용」은 사람이 화면에서), `confirm: true` 없는 지우기. 전에는 `datatype`처럼 잘못 적은 칸을 버리고 Float로 저장했습니다. 미리보기의 줄마다 이름·주소·타입과, 같은 주소를 읽는 다른 태그(`warnings`)가 나옵니다.

## 알람 이력 (`alarm_history`)

| 인자 | 뜻 |
|---|---|
| (없음) | 최신 20건, 짧은 줄: `t` 시각, `state`, `tag`, `sev` 등급, `msg`, `v` 값, `rule`, `id` |
| `limit` | 1~2000 |
| `before` | 이 `id`보다 이전 (앞 답의 `next`) |
| `hours` / `from` / `to` | 기간 |
| `tagIds`, `state` | 거르기 |
| `fields: "full"` | 예전의 전체 줄 |
| `summary: true` | 기간(기본 24시간)의 건수만: 상태별, 발생의 규칙·등급·디바이스별 상위 `top`개(기본 5). 2 KB 이하. 2000건 넘으면 `capped` |

발생 = `ActiveUnacked`·`Active`·`ActiveAcked` 줄(알람 요약 화면과 같은 기준). 디바이스 = 태그 이름의 첫 `.` 앞.

## 태그 이력 (`query_history`, 2026-12-14부터)

| 인자 | 뜻 |
|---|---|
| `tagIds` | 태그 id, 최대 64 |
| `hours` / `from` / `to` | 기간 (기본 최근 24시간) |
| `maxPoints` | 태그당 series 구간 수, 기본 60 (1~1000) |
| `bucketSeconds` | 구간 초를 직접 지정 (`maxPoints` 대신) |
| `raw: true` | 저장된 원본 값, 쪽 단위 |
| `offset` | raw 다음 쪽 (앞 답의 `next.offset`) |

기본 답 (트렌드 화면과 같은 `POST /api/historian/trend-batch` 구간 집계):

- `tags`: 태그별 요약. `n` 저장 건수, `bad` Bad 건수, `min`·`max`, `avg` 시간가중 평균, `last` 마지막 값, `firstT`·`lastT` 값이 있는 첫·끝 구간의 시작 시각(정확한 시각이 아니라 구간 단위).
- `series`: 태그별 행 `[t, avg, min, max, n]` (`columns`). 구간마다 최소·최대를 그대로 둬서 짧은 튐도 보입니다.
- 요약·series 숫자는 유효숫자 6자리입니다. 원본 값은 `raw: true`.
- 답이 한도(24 KB, 요약 범위 6 KB)를 넘으면 이웃 구간을 둘씩 합칩니다(`merged`, `bucketSeconds` 2배). 그래도 넘으면 series를 빼고, 그다음 뒤 태그를 빼고 `leftOut`에 적습니다.
- 크기: 4태그 × 1시간 약 14 KB (전에는 태그당 300구간으로 21.8 KB).

`raw: true` 답 (`GET /api/historian/range/{tagId}`): `rows` 행 `[tagId, t, v, q]`, 요청한 태그 순서로 태그마다 오래된 것부터. 한도 안에서 끊고 `next.offset`을 줍니다. 그 태그의 디바이스를 볼 수 없으면 `refused`에 적습니다.

이력 수정·삭제 도구는 없습니다.

## 이력을 많이 받기 (파일·SQL, 2026-12-30부터)

`query_history`의 원본 값은 한 번에 500줄쯤입니다. 1초마다 저장하는 태그의 한 달은 260만 줄이라, 그만큼은 파일이나 SQL로 받습니다. AI에게는 `get_guide {topic: "history"}`가 같은 내용을 알려 줍니다.

**파일** — MCP와 같은 주소, 같은 토큰입니다. 토큰의 도구 범위와 상관없이 됩니다.

```
curl -H "Authorization: Bearer <토큰>" -o history.parquet \
  "https://<서버>/mcp/history?tagIds=1,2&from=2026-12-01T00:00:00%2B09:00&to=2026-12-02T00:00:00%2B09:00&format=parquet"
```

| 인자 | 뜻 |
|---|---|
| `tagIds` | 태그 id를 쉼표로, 최대 500개 |
| `from`, `to` | ISO 8601. 없으면 `to`는 지금, `from`은 `to`의 24시간 전 |
| `format` | `csv`(기본) 또는 `parquet` |

- 열은 `tag_id`, `ts`(UTC), `value`(없으면 빈칸·null), `quality`(Good, Uncertain, Bad)입니다. 태그 순서, 그 안에서 시간 순서입니다. 글자 값은 들어가지 않습니다.
- 줄 수 제한이 없습니다. 읽으면서 보내므로 서버 메모리에 쌓지 않습니다. 도중에 읽기가 실패하면 연결을 끊어, 잘린 파일이 온전한 것처럼 끝나지 않습니다.
- 볼 수 없는 태그와 없는 태그는 404(파일 없이 이유), 이력이 꺼졌거나 라이선스가 없으면 409와 이유입니다.

**SQL** — PostgreSQL 방식의 읽기 전용 접속입니다. 켜져 있는지와 포트는 `get_overview`의 `sql`에 나옵니다. 사용자와 비밀번호는 웹 계정이고, **MCP 토큰으로는 접속할 수 없습니다.**

## Health

| 도구 | 답 |
|---|---|
| `health_list` | 설비마다 상태, 점수(0~100, 높을수록 정상), 열린 알림 수, 가장 큰 기여 입력 |
| `health_alerts` | 최신 알림(기본 10): 설비, 시작·발생·끝, 최저 점수, 근거 문장 |
| `health_source` | 설비 하나: 상태·점수·기여 입력(실제·예상)·센서·조건·학습·모델과 최근 알림 5건 |
| `health_loop_list` | 제어 루프마다 판정(`normal`·`tuning`·`saturated`·`unknown`), 헌팅 %·주기, 오버슈트, 정착 시간, 편차, 출력 포화 %, 평가 시각 |
| `health_loop_detail` | 루프 하나(`loopId` 또는 `name`, `hours`): 판정 근거(항목·값·기준), 헌팅 구간 5개, 최근 SP 변경 5건, 튜닝 제안 요약(`tuning`: 그룹마다 판단 불가 이유 또는 모델 K·T·L, 적합도, SIMC PI 값 빠름·보수적, 모델 예측 대 기록). 제안은 사람이 제어기에 직접 입력하며 기기에 쓰지 않음. 곡선은 없음 |
| `health_energy_list` | 에너지 분석마다 회차 수, 기준(중앙값), 기준 초과 회차, 마지막 회차의 기준 대비 %, 동시 가열·냉각 % |
| `health_energy_detail` | 분석 하나(`studyId` 또는 `name`, `days`, `limit` 기본 20): 기준·상한, 최근 회차, 동시 가열·냉각 |

- AI 참고 의견이 켜져 있고 의견이 있으면 `health_alerts`·`health_source`의 알림, `health_loop_detail`, `health_energy_detail`에 `aiOpinion`이 붙습니다: `class`·`className`, 근거 `lines`(최대 3줄, 줄마다 300자), `numbersNotInFacts`, `model`, `at`, `referenceOnly: true`. 의견이 없었던 요청은 `status`만(`format`·`timeout`·`unreachable`·`skipped` 등). 모델 원문·사실표는 넣지 않습니다. 의견을 요청하는 MCP 도구는 없습니다(LLM 호출은 화면의 「의견 요청」이나 자동 요청 설정만).
- Health 메뉴 보기 권한이 있어야 합니다(기본: Viewer 이상).
- 예지보전 모듈 라이선스가 없으면 「예지보전 모듈 라이선스 없음」(Health 화면과 같음).
- 루프·에너지 상세 도구는 그 자리에서 기록을 읽어 평가합니다(화면의 행을 연 것과 같음). 게이트웨이 부하가 높으면 「게이트웨이 부하」로 거절합니다. 진단·비교만 하며 기기에 쓰지 않습니다.

## SQL 작업

| 도구 | 인자 | 답 |
|---|---|---|
| `run_sql_job` | `jobId`, `confirm` | 작업 하나를 지금 실행(화면의 「지금 실행」). `confirm: true` 없이 부르면 실행하지 않고 작업 이름과 대상 DB만 알려 줍니다. 답: `status`(`Executed`·`Failed`), `message`, 그 실행의 기록 `run`(결과, 반영 행 수, 걸린 시간, 오류), `next` |
| `list_sql_job_runs` | `jobId`, `failedOnly`, `limit`(기본 20, 최대 200) | 실행 기록, 최신순: 작업, 트리거, 결과, 대상 DB, 시작 시각, 걸린 시간, 반영 행 수, 메시지·오류 |
| `list_sql_job_failures` | `jobId`, `limit`(기본 20, 최대 200) | 못 쓴 기록(재시도 대기열): 작업, 발생 시각, 오류, 재시도 횟수, 다음 재시도. `summary`에 전체·`due`·`scheduled`·`parked` 수 |
| `get_sql_targets_status` | `schedule`(기본 true) | 대상 DB마다 종류·DB 이름·사용 여부·연결 결과·확인 시각과 쓰는 작업, 실행기 상태, 주기 작업의 마지막·다음 실행 |

- 「아카이브」 메뉴 보기 권한으로 읽습니다(화면과 같음). 읽기 도구는 전체·읽기 전용 범위에 있고 요약 범위에는 없습니다.
- `run_sql_job`은 전체 범위에만 있습니다. 실행 권한은 REST 경로(`POST /api/archiving/actions/{id}/execute`)가 정합니다: **Admin 이상**. Editor 토큰은 「지금 실행: 권한 없음 (Admin)」을 받고 아무것도 실행되지 않습니다.
- 지금 실행은 화면에서든 MCP에서든 운영 이벤트(분류 `Archive`)에 누가 했는지 남습니다: 「SQL 작업 '이름' 지금 실행 (완료|실패) — 계정 (web)」. MCP 토큰이면 토큰의 계정과 토큰 이름: 「— kim (api-token:토큰이름, mcp)」(2026-12-14부터. 전에는 `api-token:토큰이름 (mcp)`만). 실행 기록(`list_sql_job_runs`)에는 트리거 `Manual`로 남습니다.
- 설정 변경 이력의 「누가」는 MCP 토큰이면 지금도 `api-token:토큰이름`만입니다(이력 거르기가 이름 전체로 맞추기 때문).
- 넣지 않는 것: 대상 DB의 호스트·계정·비밀번호, 못 쓴 값(payload). 오류 문구 안의 비밀번호(`Password=…`, URL의 비밀번호)는 `********`로 가립니다.
- `get_sql_targets_status`는 사용 중인 대상에 실제로 연결해 봅니다(대상마다 몇 초 걸릴 수 있음).
- 실패 기록의 재시도·삭제와 대상 DB 등록은 MCP로 하지 않습니다. 화면에서 합니다.

## 채널·디바이스·태그 만들기 (`get_driver_guide`)

AI가 채널부터 태그까지 만들 때 읽는 안내입니다.

| 호출 | 답 |
|---|---|
| `get_driver_guide` | 만드는 순서, 공통 디바이스·태그 필드, 자료형, 드라이버 16개 목록 |
| `get_driver_guide {driver: "SIEMENS_S7"}` | 접속 주소 형식, 디바이스 설정 항목(기본값·선택값), 태그 주소 형식과 예, 틀리기 쉬운 주소, 주의점 |

순서: `get_driver_guide` → `create_channel` → `create_device`(드라이버 전용 설정은 `settings.driverProperties`) → `apply_tag_changes`(미리보기 후 적용), 「태그 구성」 토큰이면 `preview_tag_import` → `apply_tag_plan`.

- `create_channel`은 모르는 `driverKey`를 거절합니다(전에는 말없이 시뮬레이터 채널이 생김).
- 태그 저장 때 주소 검사: Modbus, S7, OPC UA, LS, EtherNet/IP, BACnet, MQTT, MELSEC(시리즈·프레임 기준), KEYENCE(기종 기준, 기종 미지정이면 어느 기종으로도 못 읽는 주소만 거절), 사용자 정의 프로토콜(「트랜잭션이름.칸」 형식만).
- 읽기 전용 설치(`SEMANTIQ_READ_ONLY`)에서는 구성은 만들 수 있지만 디바이스 쓰기는 거절됩니다.

## 권한이 없을 때

| 경우 | 답 |
|---|---|
| 토큰 없이 읽기(「토큰 없이 읽기 허용」)로 숨긴 메뉴를 읽음 | 「… 「설정」 메뉴를 볼 수 없음. MCP 토큰 필요」 |
| 토큰 계정에 그 메뉴 권한이 없음 | 「403 … 토큰 계정에 「설정」 메뉴 권한 없음」 |
| 메뉴 권한은 있으나 그 작업이 Admin 전용 등 | 「403 …」 서버 문구 그대로(2026-12-14부터. 전에는 여기에도 메뉴 권한 안내가 붙음) |

`get_server_logs`는 「설정」 메뉴 읽기입니다(기본 Editor 이상). Viewer·Operator 토큰은 위 403이 맞는 답입니다. 전에는 모든 401 뒤에 「MCP 토큰 설정 필요」가 붙어, 토큰을 보낸 경우에도 토큰 문제처럼 보였습니다.
