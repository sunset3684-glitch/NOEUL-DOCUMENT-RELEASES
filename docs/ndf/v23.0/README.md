# NDF 23.0 · INFORMATION CONTINUUM

정보 연속체 · SEASON 4 · [사용 방법](Viewer.md)

이 문서와 ndf_continuum의 CONTINUUM/1이 로컬 구현의 규격이다. Studio 27.6, VIEWER 26.6, NDF의 버전은 독립적이다. manifest.json의 ndf 값은 회귀 기준 파일 native-map/result.ndf의 판독값이며 ndfReadRange가 현재 리더 범위다.

## 저장 계약

NDF 22의 인덱스 방식과 ndf_permanent.contract의 정규 JSON, 경로·수치·깊이 검사를 사용한다. 23은 별도 매직으로 판별한다. 파일은 유한한 선언과 실제 결과를 담는다. 함수나 외부 파일을 열어서 얻을 수 있을 것으로 예상되는 값을 생성하지 않는다.

1. 선두 구조체는 little endian <8sI32s이다. 8바이트 매직 4e444632330d0a1a, 디렉터리 바이트 길이, 디렉터리의 SHA-256 원시 바이트가 이어진다.
2. 디렉터리는 UTF-8 정규 JSON이다. 키를 정렬하며 공백, 중복 키, 비유한 숫자를 허용하지 않는다. schema는 CONTINUUM/1이다. index 배열의 각 행은 이름, 데이터 시작점 기준 오프셋, 저장 길이, 원래 길이, raw 또는 zlib, 원래 바이트의 SHA-256 소문자 16진수다. 빈틈·중첩·후행 데이터·미참조 항목을 거부한다.
3. document는 독립 모델이면 null, 편집 문서이면 content, styles, metadata이다. native/ 아래 기존 멤버를 원래 바이트로 보존한다. object/{CIO ID}는 샘플 대신 CSO ID 목록을 참조하고 sample/{CIO ID}/{CSO ID}가 샘플 전체를 저장한다. Studio의 views/information-continuum/objects.json은 메모리 편집용으로만 사용한다.
4. 파일 및 비압축 항목 합계 각각 32 MiB, 디렉터리 1 MiB, 최대 4096항목, CIO 최대 128개, CIO당 4 MiB, 샘플 집합 32개와 총 8192점, CVE 128개로 제한한다. Studio 편집용 연속체 목록은 24 MiB까지 허용한다. Reader.model과 sample은 지연 접근이다. 전체 구조를 확인할 때는 read를 쓴다. 해시는 변경 검출에 사용한다. 작성자 인증은 별도 영역이다.
5. SDK write는 동일 폴더에서 임시 파일을 기록·동기화하고 재독해해 일치한 경우에만 새 이름에 하드링크한다. 기존 파일과 하드링크 미지원 환경에는 쓰지 않는다. Studio는 blueprint22.save의 편집 잠금, 기존 지문, 문서 ID, 재개방, 백업, 원자 교체를 공유한다. 실패 시 이전 파일을 유지한다. 전용 원본·암호·외부 연계 등 이 경로에서 보존할 수 없는 자료는 변환을 거부한다. 기존 형식은 원래 판독기를 거친다. 연속체가 있는 문서의 하위 형식 저장은 차단한다.

## 모델과 경계

CIO가 정의역 D, 실수 또는 실수 벡터 공역 Y, 유한 모델 f, 단위, 경계, 샘플, 오차와 실행 조건을 묶는다. 스키마 필드와 기본값은 ndf_continuum/model.py의 데이터 클래스 정의를 따른다. ID는 영문자·숫자·점·밑줄·하이픈 1~96자다. 계수와 좌표는 정수 또는 90자 이하 정수·십진·분수 문자열이다. 좌표계는 cartesian, parameter, time이다. 물리량 차원 전반을 추론하지 않는다. 단위는 명시된 축과 출력에 적용하며 다항식 i차 계수 단위는 출력 단위 / 축 단위의 i제곱이다.

- CDO는 1~4개 축, 각 [하한,상한,왼쪽포함,오른쪽포함], 축 단위와 제외점, 초기·경계·지정점 조건을 담는다. null 끝점은 열린 무한 경계이다. 조건의 point와 value는 모델의 정의역과 공역에 맞아야 한다. 조건의 실제 일치는 명시적 검산에서 확인한다.
- CMO는 ID·리비전, family, 유한 data와 regularity 선언이다. 일반적인 연속성·미분 가능성을 선언만으로 증명하지 않는다. 다항식은 낮은 차수부터 12차까지다. 출력은 최대 4성분이다.
- CSO는 coordinates, values, units, 균일·비균일·적응형 방식, 유효 마스크, 불확도, 출처, 리비전을 둔다. observed, user, native, computed를 구분한다. 유효하지 않은 점을 건너뛰어 보간하지 않는다. 계산 샘플은 모델 지문을 요구한다. 이산 원본을 바꾸지 않고 새 집합을 추가한다.
- COC는 허용 목록의 연산, 버전, 조건, 매개변수이다. CAO는 샘플 ID, 보간 방법, 절대 오차 상태와 근거, 허용 오차와 달성 여부이다. CVE는 증거 ID와 연결 지문, 방식, 기대 조건과 실제 결과, 판정, 검증기 버전이다. 지문은 증거 외 CIO 전체를 포함한다. 다른 샘플 추가도 이전 CVE를 보수적으로 STALE 처리한다. 이전 상한은 해당 모델과 샘플의 지문을 별도로 검산한다.

| 표현 | 실제 저장 범위 | Studio에서 명시적으로 요청 가능한 연산 예 |
|---|---|---|
| analytical | 스칼라 다항식, 1/x, 절댓값, sin, exp, log, 선택적 opaque | 유리수 평가, 초월함수 근삿값, 다항식 미분·적분 |
| piecewise | 최대 64개 구간의 스칼라 다항식 | 끝점 소유와 구간 누락 검사, 접합점 좌우 도함수 |
| parametric | 공통 매개변수의 벡터 다항식 | 성분 평가, 단위가 같은 직선 길이 |
| geometric | [0,1] 위 2D·3D 베지에 제어점 2~5개 | 드카스텔조 평가 |
| field | 다변수 다항식, 성분당 최대 32개 항 [계수,각 축 지수…] | 점 평가, 스칼라장 내부 기울기 |
| temporal | 시간 다항식 또는 초 단위 사인파 | WAVE 평가기와 저장된 표본 구분 |
| sampled | 원본 미상 samples 및 이산 자료 | 제한 구간 선형 보간과 사다리꼴 근사 |
| hybrid | 다항식·구간식·파형 또는 선택 모델과 이산 자료·참조 | 각 표현별 연산, 관측과 모델의 독립 보존 |

미지원 필수 모델은 거부한다. 선택적 opaque는 required=false, identifier, description만 저장하며 평가하지 않는다. 임의 함수 문자열, 외부 조회, 코드 로딩, 파일 개방 시 실행은 제공하지 않는다.

## 실행과 검산

연속 표현, 정의역, 이산 연결, 연산, 적응형 샘플링, 무결성의 여섯 영역은 SDK와 app/continuum.py를 공유한다. Studio에서 직접 실행 가능한 세부 범위는 operations와 각 함수의 사전 조건을 함께 확인한다.

- CCA와 CDA는 construct, validate, model_contract, contains, segment에서 모델·구간·단위·유효점을 판정한다. 0에서의 역수는 UNDEFINED이다. |x|와 구간식 경계에서 좌우 도함수를 구분한다.
- CSA와 CIA는 sample, uniform, linear, numerical을 사용한다. 원본을 유한 샘플로부터 유일하게 추론하지 않는다. 선형 보간은 인접 두 유효점 사이에만 적용한다. 기존 mathcore 수치 보간과 INFORMATION PHYSICS의 일차원 field_sample 대조 경로가 있다. 다항·스플라인 수치 보간은 기존 코어의 입력 제한을 따른다.
- CAA는 정확한 스칼라 다항식의 구간 [a,b]별 R=max(|a|,|b|), M=Σ i(i−1)|cᵢ|R^(i−2)로 |f″|를 제한한다. 선형 보간 상한은 M(b−a)²/8이다. 정확한 끝점, 누락 없음, 모델·표본 지문, 적용 구간과 상한을 유리수로 확인한다. 이차 이하에서는 필요한 균일 등분 수를 정수 제곱근으로 구한다. 고차에서는 조건을 초과한 구간을 이분한다. 기본 예산은 4096점, 깊이 24, 최소 간격 10⁻⁹, 계산 루프 5초이다. 부족하면 RESOURCE_LIMIT를 기록하거나 작업을 중단한다. 이 시간은 전체 입출력의 보장 시간이 아니다.
- COA는 mathcore.symbolic.Expression에 검사한 계수만 전달한다. 다항식 미분·정적분은 유리수 결과와 대조한다. 사다리꼴 적분은 APPROXIMATE이다. 스칼라 다항식 합성은 단위와 상의 구간 포함을 보수적으로 검사한다. 가역 아핀 좌표 변환과 선형 단위 변환, 제한 구간, 유한 비교를 제공한다. 아핀 외부 함수에서만 L|Ef|+|Eg|를 전제부 CONDITIONAL로 반환한다. 임의 텐서 변환과 일반 함수족의 정확한 상한은 지원하지 않는다.
- CRA와 CVA는 Reader.read, decode, verify_bound, audit에서 복원, 구조 검사와 명시 검산을 구분한다. EXACT는 지원 연산의 정확한 결과다. 선형 근사의 CERTIFIED_BOUND는 지정한 범위만 다룬다. ESTIMATED_ERROR와 SAMPLED_CHECK는 관측 범위 기록이다. UNKNOWN, UNBOUNDED, UNSUPPORTED에 임의 상한을 부여하지 않는다. 외부 파일의 저장 주장은 독립 검산 전까지 참고용이다. 계산 초안의 실제 값은 CVE에 보관하고 독립 검증 전에는 UNKNOWN으로 둔다.

## 독립 Python SDK

SDK.zip을 풀고 해당 디렉터리에서 Python 3.13으로 아래 코드를 실행한다. 표준 라이브러리만 사용한다. ndf_permanent.contract를 함께 둔다. 새 파일명으로 저장한다.

```python
import ndf_continuum as n
d = n.CDO(["x"], [[0, 10, True, True]], ["1"])
m = n.CMO("poly", {"coefficients": [[0, 0, 1]]}, "SMOOTH")
o = n.CIO("analytical", d, m, ["1"])
n.write("square.ndf", o)
assert n.read("square.ndf").objects == [o]
with n.Reader("square.ndf") as stream:
    print(stream.model(o.id)["domain"])
```

## 기존 기능과 시험 범위

글, 엑셀, WEAVE, ORBIT, FACET, VECTOR, PRISM, DIMENSION, CHROMA, RESOLUTION, LAYER, CHRONOSPACE, SET, WAVE, SYMBOL, ELASTIC, GRAVITY, EVOLUTION, VASCULAR, PARTICLE, CRYSTAL, FIBER, MEMBRANE, MOSAIC은 각 기존 매개체와 함께 보존한다. 별도 WORKFORM이나 WORKSPACE를 등록하지 않는다. 24개 매개체에 [10,20,30]을 넣어 만든 각각의 문서와 연속 모델의 공존·저장·재개방 지문을 확인했다. 모든 매개체에 모델 계산기가 있는 것은 아니다.

WAVE 사인파와 FIBER 단일 경로는 원본을 남긴 채 명시적으로 가져온다. 정수 표는 ALCHEMY, 접힌 합계, 성분 검증, DOCUMENT PROOF, 분석 LENS와 INSTRUMENT로 연결한다. Blueprint의 저장·단위 계약과 통합 편집 트랜잭션을 재사용한다. Compiler와 Surgery 등의 기존 기록은 원문과 함께 보존한다. 별도의 구간 수술이나 전체 작성 계획을 자동 구성하지 않는다.

Windows 변경 검증에서 tests/test_continuum.py의 16건과 기존 저장·복구·미디어·PDF 관련 34건을 통과했다. SDK의 x² [0,10] 단일 객체를 각 3회 측정했다. 아래 값은 빌드와 회귀가 병행된 PC에서의 중앙값이다. 메모리는 Qt 포함 프로세스의 누적 최고 작업 집합으로 최대 203,743,232바이트였다.

| 점 | 파일 B | 저장 ms | 전체 읽기 ms | 인덱스 ms | 모델 ms | 표본 ms | 검산 ms |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 879 | 155.96 | 0.91 | 0.19 | 0.17 | 해당 없음 | 0.15 |
| 51 | 1967 | 212.97 | 3.55 | 0.30 | 0.22 | 0.16 | 5.99 |
| 1001 | 8465 | 373.92 | 49.65 | 0.29 | 0.24 | 3.44 | 156.48 |

기존 developer.nvre_coverage가 전체 검증 목록을 구성하며 build.bat --system-runtime --changed-only는 변경 검증만 실행한다. 전체 회귀 판정은 별도다. 재현 입력은 tests/test_continuum.py, 이전 형식 판독 자료는 developer.nvre_audit, 실행 결과는 후보 폴더의 release23/execution.json과 FINAL.md를 참조한다.
