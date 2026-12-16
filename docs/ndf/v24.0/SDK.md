# NDF 24.0 · 오프라인 SDK와 사용자 안내

[물리 파일 명세](README.md) · NDS 28.6 · Viewer 26.6 · Python 3.13

## 압축된 문서 읽기

NDF 24를 지원하는 빌드의 Viewer 폴더에서 **run-viewer.bat**을 실행해. Ctrl+O로 파일을 열고 F6과 방향키로 저장된 객체와 계산 결과를 탐색할 수 있어. 버전 번호가 같은 이전 Viewer에도 V24 Reader가 들어 있다는 뜻은 아니야. 열기만 해서는 저장된 작업 규칙을 실행하지 않아.

Studio에서는 **파일 → NDF 24 고밀도 사본 저장**으로 새 기본 문서 또는 지원되는 연속체를 새 경로에 저장해. 기본 압축은 BALANCED야. 지원되지 않는 문서에서 전용 정보가 빠질 수 있으면 작업을 중단해.

**NDF 관리 3.7 → NDF 파일 관리자**에서는 저장본을 선택하고 FAST, BALANCED, HIGH, ULTRA, ADAPTIVE 중 하나를 골라 **선택 파일 압축**을 눌러. 저장하지 않은 변경은 포함되지 않아. 압축 중에는 작업 취소를 사용할 수 있어. ESSENTIAL에서는 파일 크기와 검증 결과, STANDARD에서는 감소율과 처리 시간, ADVANCED에서는 코덱과 블록별 비용까지 표시해. 공유된 블록의 비용은 멤버별 합계에 중복 포함될 수 있어.

**이전 형식으로 복원**은 원본과 다른 경로를 사용해. 21·22의 보존 사본은 원본 바이트를 복원한 다음 편집해. 23은 논리 레코드를 되살려 종전 Writer로 다시 저장해. 24의 모델 없는 문서는 23 강등을 거부해. 파일 크기가 늘어나면 원본을 그대로 선택할 수 있어.

## Python SDK

ZIP 전체를 새 폴더에 풀고 그 폴더에서 실행해. 별도 GUI 설치나 외부 서비스는 필요 없어. 쓰기는 새 경로에만 허용해.

```powershell
python -m ndf_continuum.example24 demo.ndf --create --approve
python -m ndf_continuum.example24 demo.ndf
python -m ndf_continuum.example24 demo.ndf --validate
python -m ndf_continuum.example24 demo.ndf --member document
python -m ndf_continuum.example24 demo.ndf --damage
python -m ndf_continuum.example24 vectors/model23.ndf --compress new.ndf --mode ULTRA --approve
python -m ndf_continuum.example24 new.ndf --restore restored.ndf --approve
```

```python
from pathlib import Path
from ndf_continuum import density
from ndf_continuum.packing import restore

with density.Reader("vectors/model24.ndf") as r:
    print(r.inspect())
    obj = r.object(r.ids[0])
    assert obj.model.data["coefficients"] == [[0, 0, 1]]
    assert r.raw("object/" + obj.id) == Path("vectors/object-" + obj.id + ".json").read_bytes()
    assert r.inspect(full=True)["integrity"] == "VERIFIED"

payload = Path("vectors/square-500-codec05.bin").read_bytes()
expected = Path("vectors/square-500.json").read_bytes()
assert restore(5, payload, len(expected)) == expected
```

## API and limits

The SDK is an offline reference implementation. Start in the extracted directory with Python 3.13. Keep the source when exchanging documents. The CLI requires explicit approval for new files. It never overwrites a destination.

- `density.Reader(path)` parses the index. `entries` maps member names to physical block IDs. `block(i)` verifies one block. `iter_raw(name)` streams one member. `raw(name)` materializes it. `object(id)` reads a model and its sample references in profile 23. Use `inspect(full=True)` to validate the archive. A single selection does not verify unrelated blocks.
- `density.read(path)` returns a logical Archive for profile 23 or verified original bytes for preservation profiles 21 and 22. `density.write(path, archive, mode)` checks a newly staged copy. Binary members ending in .i64le or .f64le are eligible for exact little-endian transforms without changing their payload. Arbitrary native members still require the corresponding application contract.
- `density.migrate(source, target, mode, approved=True)` accepts 23 and supported non-paged 21 or 22 inputs. `density.downgrade(source, target, approved=True)` restores the corresponding original version if representable. Optional expected SHA-256 rejects stale plans. The application retains its previous readers for generations 1–23.
- Unrecognized codecs and invalid lengths fail with ValueError. Treat timeouts, interrupted operations, file collisions and operating system errors as unsuccessful. A check callback may raise or return False to cancel a density operation. Never persist a partial result as a complete document.
- The analytical reference object has ID 33333333333333333333333333333333. Its domain is [0,10] and its unit is 1. The second-order difference vector consists of hexadecimal bytes 00 F4 03 02 00 02 04. It must yield the compact JSON array of i² for 0 ≤ i < 500.
