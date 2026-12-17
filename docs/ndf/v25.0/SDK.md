# 독립 SDK · Python 3.13

ZIP 전체를 푼 폴더에서 실행한다. 기본 기능은 표준 라이브러리와 포함된 기존 NDF 모듈을 쓴다. NDS 설치, Qt, 계정, 네트워크는 필요 없다.

```bat
python -m ndf_reality first.ndf --create
python -m ndf_reality first.ndf --index
python -m ndf_reality first.ndf --object buffer
python -m ndf_reality first.ndf --event transfer
python -m ndf_reality first.ndf --checkpoint end
python -m ndf_reality first.ndf --section manifest
python -m ndf_reality first.ndf
```

```python
from pathlib import Path
import ndf_reality as nr
from ndf_reality.examples import arithmetic

d = arithmetic()
nr.write(Path("model.ndf"), d)
with nr.Reader("model.ndf") as reader:
    print(reader.definition, reader.ids)
    print(reader.section("laws"), reader.section("clock"))
    print(reader.item("objects", "x"))
    print(reader.checkpoint("end"))
    model = reader.read()
    print(reader.result)
assert nr.state_values(model, "end") == {"x": 27}
```

Reader.section의 키는 spaces, clock, laws, programs, channels, messages, branches, manifest, extensions, evidence다. Reader.item은 objects, events, states, resources와 실제 ID를 받는다. Reader.groups로 ID 목록을 열람한다. 개별 요청은 해당 블록만 읽는다. checkpoint는 기준 체인의 해시와 변경 전 값을 대조한다. 전체 상태와 다른 사건의 일관성은 read에서 확인한다. 실제로 실행할 수 없는 외부 의존성도 선언을 보존한다.

별도로 실행할 때만 아래 독립 참조 계산을 요청한다. 이 예제는 등록된 정수 연산만 수행하며 다른 환경에 권한을 주지 않는다.

```python
from ndf_reality.reference import verify
from ndf_continuum.model import stamp
report = verify(model, {"x": 27})
model["evidence"] = [report]
assert nr.validate(model)["level"] == "R3"
assert nr.validate(model, attestations=[stamp(report)])["level"] == "R5"
```

검증 기록의 단순 해시는 신뢰의 근거가 아니다. 위 코드는 현재 프로세스가 직접 재실행한 결과만 승인한다. 참조 실행기의 범위는 add, multiply 및 같은 단위의 정수 transfer로 제한한다. 명령행 Reader는 참조 실행기를 불러 실행하지 않는다.

`nr.migrate(Path("old.ndf"), Path("new.ndf"), approved=True)`는 V24를 검사하고 원본 바이트를 resources/original로 저장하거나 기존 V25를 재인코딩한다. 원본 복사는 Reader.item("resources", "original")로 읽어 새 경로에 직접 저장한다. 구조·값·근거 오류는 ValueError 계열, 작업 중단은 InterruptedError, 기한 종료는 TimeoutError, 저장 권한·용량 실패는 OSError로 처리한다. 손상 자료를 자동 보정하지 않는다.
