# NOEUL DOCUMENT FORMAT 25.0 · REALITY FORMAT

NRFE/1은 디지털 환경의 선언, 인과관계, 현재 상태와 필요한 실행 조건을 저장한다. 파일을 읽는 행위에는 프로그램 기동, 법칙 평가, 메시지 송신, 빌드, 외부 자원 획득이 포함되지 않는다. 기존 [NDF 24.0 블록 규격](../v24.0/README.md)과 [연속체](../v23.0/README.md)를 참조한다. 독립 구현은 [SDK 안내](SDK.md)와 함께 제공되는 예제, ndf_reality/model.py의 필드 및 한도 검사를 따른다.

## 물리 구조

모든 정수 필드는 별도 표시가 없으면 무부호 리틀 엔디언이다. 헤더는 50바이트이며 Python struct 표현은 `<8sBBII32s`다.

| 오프셋 | 길이 | 의미 |
|---|---:|---|
| 0 | 8 | 4E 44 46 32 35 0D 0A 1A |
| 8 | 1 | 압축 디렉터리 규격 1 |
| 9 | 1 | NRFE 레코드 종류 25 |
| 10 | 4 | 복원된 인덱스 길이 n |
| 14 | 4 | 저장 인덱스 길이 m |
| 18 | 32 | 저장 인덱스 m바이트의 SHA-256 |
| 50 | m | 인덱스. m=n이면 원문, m<n이면 zlib 스트림 |
| 50+m | 가변 | 물리 블록을 인덱스 순으로 이어 붙인 데이터 |

0<m≤n≤1 MiB를 먼저 검사한다. 인덱스의 가변 정수는 NDF 24의 7비트 하위 그룹 우선 uvar다. 첫 정수는 레코드 수다. 레코드마다 이름의 UTF-8 바이트 수, 이름, 논리 바이트 길이, 블록 참조 개수, 0부터 시작하는 블록 번호들을 둔다. 이후 물리 블록 수와 각 블록의 `<BII32s` 기술자가 이어진다. 순서대로 방법 코드, 저장 길이, 복원 길이, SHA256(저장 바이트 || 복원 바이트)다. 블록 코덱과 상위 비트의 zlib 결합은 NDF 24와 동일하다. 최소 Writer는 방법 0으로 비압축 저장할 수 있다. 참조되지 않은 블록, 길이 불일치, 범위 밖 참조와 파일 끝의 잉여 데이터는 거부한다. 같은 바이트를 가진 블록은 공유해도 각 레코드 이름과 논리 정체성을 유지한다.

레코드 1~4096개, 참조 최대 8192개, 전체 논리 데이터 최대 32 MiB, 선언 본문 합과 논리 구조의 정규 JSON 각각 최대 8 MiB다. 식별자는 ASCII 영숫자, 점, 밑줄, 하이픈 1~96자로 한정하고 단독 점과 이중 점은 거부한다. 레코드 이름 중복을 금지하며 임의 경로로 추출하지 않는다.

## 선언과 데이터

resources/ID만 원본 바이트다. 나머지는 BOM 없는 UTF-8 JSON이며 중복 키, 비유한 수치와 불필요한 공백을 허용하지 않는다. 참조 정규화는 Python 3.13 json.dumps의 ensure_ascii=False, sort_keys=True, allow_nan=False, separators=(',', ':')를 따른다. 정수는 부호 있는 64비트, 실수는 유한 binary64, 절댓값 10¹⁵⁰ 이하다. 정밀한 유리수와 연속 모델은 NDF 23의 문자열 표현을 보존한다. 구조 깊이 32, 최대 500,000개 값, 개별 문자열 1,048,576자, JSON 키 256자 이하다.

| 물리 레코드 | 논리 단위 및 필수 내용 |
|---|---|
| definition | RFO. format=NRFE/1, id, revision, name, boundary, profiles, required, initial, current |
| objects/ID | ERO. type, unit, medium, value, relations. 선택 필드 born, ended, parents, attributes, resource, continuum |
| spaces | SRO 사전. kind, dimension, unit, points, metric, edges. 선택 필드 bounds, coordinates, transform |
| clock, events/ID | TRO. model, unit, order와 사건 time, branch, source, kind, type, payload, causes |
| laws | LRO 사전. operation, version, targets, priority, parameters. 선택 필드 definition, before, after, failure, permissions |
| programs, channels, messages | ECO 프로그램, 연결, 전달 기록 사전 |
| states/ID, branches | RSO. 체크포인트, 변경량, 분기 부모와 대표 상태 |
| manifest | RMO. dependencies, run, build, engine, platform, restore, replay. 선택 필드 limitations |
| 헤더와 디렉터리 | RDO. 개별 블록, 압축 비용, 논리 길이와 복원 순서 |
| evidence | FVE 배열. 외부 검증 주장과 관측 범위 |
| extensions, resources/ID | 선택 확장 사전과 포함 자료 |

단일 레코드와 각 사전은 비어 있어도 존재해야 한다. 객체·상태·분기는 각각 하나 이상 필요하다. 표에 /ID가 있는 사전은 레코드 이름의 ID를 키로 재구성한다. 선언 순서는 의미를 부여하지 않는다. 목록의 순서, 자료형, 단위와 자원 원문은 보존한다. required에는 nrfe-1을 포함한다. 지원 기능은 nrfe-1, matter-1, continuum-1, nsge-1, density-1이다. 미지원 필수 기능은 UNKNOWN_REQUIRED로 전체 해석을 거부한다. extensions의 각 키는 mode=OPTIONAL과 data를 가진다. 알 수 없는 선택 데이터는 해석하지 않고 정규 JSON으로 보존한다.

## 정체성, 매개체와 프로파일

boundary.external은 외부 환경 ID 목록이다. 관계는 kind, target과 선택 environment를 쓴다. 내부 대상은 존재해야 한다. 다른 환경 참조는 경계에 선언해야 하며 주소를 찾거나 데이터를 요청하지 않는다. 부모 계보는 비순환이다. born이 있으면 그 사건부터, ended가 있으면 해당 사건 전까지 존재하고 역사적 참조는 유지한다. 두 사건을 모두 명시하면 생성이 종료의 인과 선행이어야 한다.

medium은 NDF 21의 FORMS 등록부 24종이다. type은 integer, number, text, boolean, vector, set, record, series, table, document, graphic, choice 중 하나다. 벡터와 수열은 비지 않은 수치 배열, 집합은 정규 값이 중복되지 않는 배열이다. record는 원천 매개체의 고유 구조를 담는다. workforms.ndf는 실제 NDF 21 native-map 구조와 원본 24개를 각각 연결한다. 원 형식 편집 및 내부 의미 전체 검사는 해당 버전 Reader가 담당한다. continuum은 NDF 23 CIO와 실제 모델, 표본, 단위, 근사를 보존한다.

profiles는 아래 소문자 이름의 중복 없는 목록이며 각 조건을 모두 검사한다.

| 프로파일 | 요구 조건 |
|---|---|
| mathematical | 수치 객체 또는 VECTOR, SET, SYMBOL, DIMENSION |
| scientific | 단위가 있는 객체 또는 CIO |
| engineering | 공간과 법칙 |
| business | 프로그램과 통신 연결 |
| information | 객체 |
| knowledge | 객체 관계 |
| creative | 글, CHROMA, PRISM, LAYER, WAVE, MOSAIC, FACET, RESOLUTION, FIBER 중 하나 |
| temporal | 사건 기록 |
| spatial | 공간 |
| computational | 프로그램 또는 법칙 |
| educational | 법칙과 사건 |
| composite | 함께 검사하는 다른 프로파일 둘 이상 |

## 공간, 시간과 법칙

좌표계는 euclidean 또는 grid에서 1~32차원이다. 격자는 정수다. finite와 graph는 0차원이며 위치 키마다 빈 좌표를 둔다. points의 키는 객체 ID, edges는 두 점의 쌍이다. bounds는 축별 닫힌 구간이다. metric=null은 거리 없음, euclidean은 좌표 거리다. transform은 같은 점 집합과 차원에서 유효한 단위 대응이 있는 대상 공간 목록이다. NDF 21 transfer.convert의 정확한 변환만 인정한다. 일반 비선형 변환은 지원하지 않는다.

clock.model은 logical, ordinal, sampled, continuous-reference다. 시간은 음이 아닌 정수 tick이다. 시간 단위 null은 물리 시간이 없다. s, ms, us, ns와 양의 interval, 시간대가 있는 ISO 시각 epoch 또는 사건 wall, 외부 시간 참조를 보존한다. 연속 시간은 참조와 표본으로 한정한다. causes는 직접 선행 사건 ID 목록이다. 선행 시각이 늦거나 순환이 있으면 거부한다. clock.order가 null이면 가능 순서만 보고한다. 확정 순서는 사건 전체를 한 번씩 포함하고 시간과 인과 순서를 지켜야 한다.

NIPE-01~NIPE-30은 ndf_matter.registry.LAWS의 1판 정의와 parameters, ndf_matter.semantics.job의 입력 조건을 따른다. 선택 definition이 있으면 등록부와 일치해야 한다. operation=range, version=1은 min과 max를 모두 포함하는 수치 구간이다. NIPE-05와 range의 동일 대상 교집합이 비면 INFEASIBLE이다. NIPE-02의 total은 십진 표현의 유리수 합으로 확인한다. 같은 단위의 모든 대상이 존재하는 저장 상태에서 검사한다. 다른 법칙은 입력과 정의를 보존하며 실행 결과는 UNKNOWN이다. priority, before, after는 선언으로 보존한다. 임의 수식의 모순, 권한 부여와 실행 시 불변성은 판정하지 않는다.
## 생태계와 체크포인트

programs의 각 프로그램은 version, inputs, outputs, permissions, dependencies, failure와 reference 또는 design을 가진다. 포트는 ID에서 [형, 단위]로 가는 사전이다. 외부 reference의 integrity는 SHA-256 64자리 소문자 16진수다. 설계는 NSGE/1의 ID·버전·입력·출력 이름·권한·설계 해시를 대조한다. maintenance가 있으면 NSSE 소스 해시 및 출력 형·단위와 결합한다. 선언을 읽어서 실행하거나 임의 바이너리를 복원하지 않는다.

channels의 sender, receiver, output, input은 양 끝의 동일 형·단위를 요구한다. protocol은 로컬 식별자다. delivery는 at-most-once, retry, at-least-once 중 하나다. order는 fifo, causal, unordered다. failure 및 permissions는 선언이다. 권한은 open, save, file.read, file.write, process, system, network, irreversible 중 양쪽이 요구한 것만 연결에 명시할 수 있다. 승인은 항상 별도다.

messages에서 channel과 send를 필수로, receive, complete, failed, retries, duplicates, idempotent를 선택으로 둔다. send에서 receive, complete로 이어지는 실제 인과 경로를 검사한다. 완료와 실패는 공존할 수 없다. 중복·재시도는 명시적 멱등성과 송신 선행을 요구한다. 정확히 한 번 전달, 실제 프로세스 연결, 외부 효과는 보증하지 않는다.

branches 항목은 parent에 분기 기준 상태 또는 null, head에 자기 분기의 대표 상태, 선택 event에 시작 사건을 쓴다. 자동 병합은 없다. states의 각 상태는 revision, time, branch, cut, components, pending, hash와 전체 snapshot 또는 base, base_hash, changes를 가진다. 선택 필드는 resources, external, queued다. cut은 선행 사건이 모두 포함된 집합이다. 기록 순서가 있으면 그 접두 집합이어야 한다. 분기는 기준의 이력을 포함하며 추가 사건은 자기 분기에 속해야 한다. pending은 송신 후 완료·실패가 기록되지 않은 모든 메시지다. 모든 프로그램은 같은 tick의 version, time, data를 제공한다. 프로세스의 메모리를 복원하지 않는다.

초기 상태는 빈 사건 집합과 객체의 초기 값을 쓴다. 변경은 대상 ID별 [이전 값, 새 값]이며 이전 값까지 대조한다. 존재 객체 구성 변경은 전체 스냅샷을 사용한다. 서로 다른 분기에서는 공통 부모만 변경 기준으로 사용할 수 있다. 최대 64개 상태를 따라간다. 상태 hash는 [복원된 객체 값 사전, 현재 상태에서 hash·snapshot·changes를 제외한 사전]의 정규 JSON SHA-256이다. 기준 해시, 리비전, 시각, 존재 조건 및 불변 조건을 함께 검사한다. 이 검사는 기록된 상태의 내부 일관성에 한정한다.

## 재구성 및 근거

manifest.dependencies는 needs, mode, version, sha256, license와 내장 resource 또는 외부 acquire를 가진다. mode는 embedded, external, optional, conditional, dynamic, unsupported 중 하나다. run과 build는 별도 루트다. 프로그램 의존성은 run에 포함한다. 필요한 조건부 의존성을 명시적으로 루트나 간선에 넣는다. 순환을 허용하지 않는다. 외부 파일은 자동 탐색하지 않는다. 호출자가 검토한 (버전, 해시) 쌍을 available에 제공할 수 있다. 확보 여부가 ABI 호환성을 보증하지 않는다.

replay는 kind, precision과 선택 rng, inputs, tolerance, scope로 구성한다. DETERMINISTIC, RECORDED_INPUT, APPROXIMATE, PARTIAL, NON_REPLAYABLE을 보존한다. rng에는 algorithm, version, state, order가 필요하다. external 사건에 recorded가 없으면 재실행 판정을 NON_REPLAYABLE로 낮춘다. APPROXIMATE는 음이 아닌 tolerance가 있어야 한다. 일반 근사 동등성 검사는 실행기의 책임이다.

evidence는 최대 128개며 각 항목은 id, revision, subject, engine, platform, scope, method, input, expected, actual, status, checks를 가진다. subject는 [evidence와 resources를 제외한 전체 문서, 자원별 SHA-256 사전]의 정규 JSON 해시다. 별도로 신뢰한 검증자가 대조한 보고서의 정규 해시만 attestations에 전달한다. 파일 자체의 값을 승인 목록으로 재사용하면 안 된다. 전자서명이나 검증자 인증 프로토콜을 제공하지 않는다.

R1 구조 및 참조, R2 의미, R3 상태와 체크포인트, R4 실행 구성 재구성, R5 재실행, R6 법칙·전이·상호작용·보호 범위 검증을 순서대로 요구한다. Reader는 전체 정적 검사 실패 시 예외를 반환하며 손상 파일에 부분 성공을 부여하지 않는다. 부분 열람에는 등급이 없다. 상태는 PASSED, FAILED, BLOCKED, NOT_RUN, STALE, NOT_APPLICABLE, UNSUPPORTED, UNKNOWN이며 연속 PASSED만 누적한다. R4부터는 현재 환경의 근거, 대상 해시, 입출력, 지원 엔진·플랫폼, 요구 의존성이 필요하다. checks에 reconstruction과 순차적으로 replay, laws, transitions, interactions, preservation의 확인 결과를 쓴다. 서로 다른 보고서를 임의로 합치지 않는다. 제공하는 정수 참조 모형의 상한은 R5다.

## 보안, 복구, 호환성

제한은 ndf_reality/model.py에 정의한다. 기본 작업 기한 120초를 블록 및 검사 지점에서 확인한다. 상태·객체·사건·메시지 점검량과 법칙 대상 검사량은 각각 500,000, 인과 순회는 계약별 1,000,000 이하로 제한한다. 압축과 객체 수 한도는 OS 수준 메모리 격리와 다르다. 손상 시 Reader.damage()는 읽을 수 없는 블록과 영향을 받은 레코드를 열거한다. 인덱스 전체가 깨지면 부분 복구를 확정하지 않는다. 임시 파일 쓰기와 fsync 후 역검증하고 같은 볼륨에서 새 이름으로 연결한다. 기존 파일 교체나 모든 장치의 전원 차단 내구성은 보장하지 않는다.

V1~24의 이전 버전별 계약과 Reader를 유지한다. 기존 형식의 모든 기능이 독립 SDK에서 편집 가능하다는 의미는 아니다. V24의 검증된 원본은 새 V25의 자원으로 보존한다. V25의 기능을 하위 형식으로 자동 축소하지 않는다. 하위 버전 데이터가 V25의 전체 의미를 담지 못하면 원본을 유지한다. V30 환경 제작기에는 검증된 선언과 상태, 실행 가능 여부와 별도인 요구 조건을 전달한다. 실제 IPC, 권한 승인, 법칙 실행, 전이 및 재실행 검증은 이후 환경의 책임이다.
