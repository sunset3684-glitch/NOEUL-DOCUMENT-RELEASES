# NOEUL Document Studio & NDF

**문서를 작성하고, 관계와 수치를 탐색하고, 필요한 정보만 꺼내 보세요.** Studio에서 편집한 NDF 파일을 독립 Viewer로 읽거나 Python SDK로 처리할 수 있습니다.

[English](README.en.md)　·　[Studio 30.0 릴리스](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/tag/nds-v30.0)　·　[영상 7편과 화면 22장](demos/)　·　[NDF 25 명세](docs/ndf/v25.0/)

## 어떤 파일을 받으면 되나요?

| 목적 | 다운로드 | 시작 방법 |
|---|---|---|
| 문서 편집·프로그램·디지털 현실 제작 | **[Studio 30.0](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/nds-v30.0/Studio-30.0-Windows-x64-NDF25.zip)** · 734 MiB | Studio 폴더의 `run.bat` 실행. Viewer도 포함됩니다. |
| 문서 열람·검색·추출 | **[Viewer 26.6](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/ndf-v25.0/Viewer-26.6-Windows-x64-NDF25.zip)** · 286 MiB | Viewer 폴더의 `run-viewer.bat` 실행 |
| 프로그램에서 직접 읽고 쓰기 | **[NDF 25.0 SDK](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/ndf-v25.0/NDF-25.0-SDK.zip)** · 1.41 MiB | Python 3.13에서 [예제 실행](docs/ndf/v25.0/SDK.md) |

Windows x64용 ZIP을 새 폴더에 모두 풀어 주세요. 실행 파일과 `_internal` 폴더는 함께 두세요. Visual C++ v14 x64 런타임 14.51.36247.0 이상이 필요합니다. 핵심 기능은 로그인 없이 오프라인으로 작동합니다.

## Studio 30.0 · DIGITAL REALITY

**파일 → 디지털 현실 만들기…**에서 자원 처리를 선택하고 구조를 검사하세요. 실행을 승인한 뒤 일시 정지하고 사건별로 자원의 이동을 살펴볼 수 있습니다. `examples/processing.ndf`에서는 세 단계 후의 값 70, 10, 10, 10을 확인하세요. 원래 총량 100이 유지됩니다.

[환경 제작과 독립 실행·재빌드 안내](docs/nds/v30.0/) · [Viewer 안내](docs/nds/v30.0/Viewer.md)

NDF 25 환경 파일을 여는 것만으로 사건이나 프로그램이 실행되지 않습니다. 별도 프로세스 실행은 지원되는 Genesis 수치 설계와 로컬 통신 범위로 제한합니다.

## NDF 25.0 · REALITY FORMAT

Viewer에서 `examples/reality.ndf`를 열고 초기 상태와 마지막 체크포인트를 비교하세요. SOURCE에서 BUFFER로 20이 이동하고 총량 100은 그대로입니다. `business.ndf`에서는 전송 후 처리 전인 메시지를 확인할 수 있습니다.

[파일 명세](docs/ndf/v25.0/)　·　[Python으로 읽기와 쓰기](docs/ndf/v25.0/SDK.md)　·　[읽기 전용 열람](docs/ndf/v25.0/Viewer.md)

문서를 열어도 프로그램, 법칙과 사건이 실행되지 않습니다. 전체 정적 검사는 R3까지 지원합니다. SDK의 정수 참조 모형으로 별도로 재실행한 예제 세 건에서 R5를 확인했습니다.

## 내 프로그램을 직접 수정하고 다시 빌드하기

**파일 → 독립 프로그램 만들기… → 유지보수 ZIP 만들기…**에서 편집 가능한 설계와 실행기 소스, 빌드 설정, 검증 입력을 함께 보관하세요. Windows x64 개발 환경을 미리 준비하면 Studio 없이 다시 빌드할 수 있습니다. 사용자 데이터는 별도로 백업하세요. [유지보수 안내](HELP.md)

## 독립 프로그램의 크기와 성능 비교하기

**파일 → 독립 프로그램 만들기… → 배포 최적화**에서 목적을 선택하세요. 가장 작은 ZIP을 원하면 **SIZE FIRST**를 선택하고 **EXE + ZIP 만들기**를 누르세요. 실행 결과를 검증한 뒤 두 구성의 비용을 비교할 수 있습니다.

Windows x64 예제 8개에서 생성된 ZIP 합계가 29.4의 2,085,469,122바이트에서 29.5의 1,447,136,867바이트로 30.61% 줄었습니다. 두 구성을 비교하는 데 빌드 시간이 더 들고, 일부 작업은 느려졌습니다. [측정 방법과 실행 구성 선택](HELP.md#배포-최적화)을 확인하세요.

## 재고가 0이 되면 출고를 막는 프로그램 만들기

1. **파일 → 독립 프로그램 만들기… → 상태와 반응…**을 열고 **재고 입출고와 부족 알림**을 선택합니다.
2. 초기 수량 50, 부족 기준 20, 최대 수량 100으로 **검사 및 시뮬레이션**을 시작합니다.
3. 30개를 출고하면 부족 상태가 됩니다. 남은 20개를 출고하면 출고 버튼이 잠깁니다. 5개를 입고하면 다시 출고할 수 있습니다.
4. 규칙과 권한을 확인한 후 **상태 설계 승인**을 누릅니다. 새 프로그램은 초기 수량 50에서 시작합니다.

[저장과 복구 방법](HELP.md#상태와-반응)을 확인하세요. 시뮬레이터에서는 파일 접근이 꺼져 있습니다.

## 기존 계산기의 입력 눈금 바꾸기

**파일 → 독립 프로그램 만들기…**에서 기본 계산기를 열면 10을 입력해 25를 얻을 수 있습니다. 같은 값을 두 배 눈금으로 입력하는 프로그램으로 바꿔 보세요.

1. 원본을 저장하고 **프로그램 변환…**을 누릅니다. 새 작업 목적을 적고 **입력 배율 변경과 원래 계산 유지**를 선택합니다.
2. 대상은 x, 배율은 2로 둡니다. **변환 검사 및 실행**에서 바뀌는 항목과 조건을 확인합니다.
3. **실행 미리보기**에서 입력 20의 결과가 25인지 확인합니다. 변경 범위에 동의하면 **새 설계 승인**을 누릅니다.

**근거 NDF 저장**으로 변경 내역과 설계를 보관하세요. 기존 사용자 세션은 [별도 승인 후 이전](HELP.md#프로그램-변환과-세션-이전)할 수 있습니다.

## 계산기 두 개를 연결해 75 얻기

**파일 → 독립 프로그램 만들기…**에서 계산 설계를 열고 아래 순서대로 진행하세요.

1. 곱할 값에 3, 더할 값에 0을 입력합니다. **다른 이름 저장**으로 triple.sgo.json을 만듭니다.
2. 계산 유형의 **새 설계**를 선택합니다. 기본값 10, 2, 5를 유지합니다.
3. **프로그램 합성… → 설계 추가…**에서 방금 저장한 파일을 선택합니다. **순차 연결**을 눌러 B.x에 A.result를 연결합니다.
4. **연결 검사 및 실행**에서 A의 결과 25와 B의 결과 75를 확인합니다. **검토한 설계 적용** 후 필요하면 **EXE + ZIP 만들기**를 선택합니다.

프로그램에는 원본 설계와 기본값도 포함됩니다. 공유할 때는 선택하지 않은 결과의 정보까지 확인하세요. [연결·상태·권한 도움말](HELP.md#프로그램-합성)

## 문서에서 프로그램 만들기

Studio 29.6에서 표에 **상품명 · 수량 · 단가**를 열 제목으로 넣고 다음 행에 **노트 · 12 · 8**을 입력하세요. **파일 → 독립 프로그램 만들기… → 현재 문서에서 설계 도출…**에서 같은 표를 여러 목적으로 살펴볼 수 있습니다.

| 보고 싶은 결과 | 고를 후보 | 확인할 점 |
|---|---|---|
| 노트가 포함된 행 | 표 목록 검색 | 검색어로 ‘노트’를 입력하세요. |
| 열별 평균과 분산 | 통계 제안 | 선택한 열의 숫자를 확인하세요. |
| 노트 12개의 금액 | 수량 × 단가 제안 | 기본값을 검산하면 96이 나옵니다. |

곱셈식이 없는 표에서는 금액 계산을 **새 제안**으로 표시합니다. 입고나 발주를 자동으로 실행하지 않습니다. 후보를 검산하고 **선택한 설계 승인**을 누른 뒤 설계와 원본 문서를 함께 보관하세요. [원본이 바뀌었거나 검산이 안 될 때](HELP.md#원본과-설계-확인)

## 직접 계산기 만들기

1. **파일 → 독립 프로그램 만들기…**에서 **계산**을 선택하세요. **미리보기 → 실행**을 누르면 기본값으로 10 × 2 + 5 = 25가 나옵니다.
2. 입력 이름과 기본값을 수정하세요. **검사**에서 연결과 파일 권한을 확인한 뒤 **다른 이름 저장**으로 설계 파일을 보관하세요.
3. **EXE + ZIP 만들기**를 누르세요. 새 폴더의 `app/Program.exe`로 실행하거나 `Portable.zip` 전체를 풀어 사용하세요. 프로그램을 수정할 때는 Studio에서 `design.sgo.json`을 다시 여세요.

분석, 단위 변환, 문서 생성, 검증, 조건 분기, 반복, 최적화, 교육용 그래프, SVG, SET·VECTOR 연산, 표 정제와 집계까지 12종 설계에서 시작할 수 있습니다. 빌드는 등록된 연산과 공통 Windows 런타임을 사용합니다. [설계·데이터 보존과 실행 환경 안내](HELP.md#프로그램-만들기)를 확인하세요.

## 한 문서에 담긴 세 가지 정보

[복합 예제 다운로드](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/examples/density24-workforms.ndf)　·　[▶ Viewer 시연](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/05-media/demo.webm)　·　[단계별 안내](demos/05-media/)

| FIBER · 경로 | WAVE · 표본 | MOSAIC · 영역 |
|---|---|---|
| [![서로 교차하는 경로와 끝점](demos/05-media/step-1.png)](demos/05-media/step-1.png) | [![시간에 따른 표본 값](demos/05-media/step-2.png)](demos/05-media/step-2.png) | [![네 개의 프로젝트 영역](demos/05-media/step-3.png)](demos/05-media/step-3.png) |

Viewer에서 **Ctrl+O**로 예제를 열고 왼쪽 탐색기에서 항목을 바꿔 보세요. 중앙의 도형과 오른쪽 검사기가 선택한 객체에 맞춰 바뀝니다. **선택 추출**에서 벡터 두 개만 골라 JSON으로 저장할 수도 있습니다.

## 따라 해 보기

[데모 모음 ZIP 받기](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/archive/refs/heads/main.zip) → 압축 풀기 → **`gallery.html`** 열기. 추가 설치 없이 WebM을 지원하는 브라우저에서 한국어 자막과 함께 볼 수 있습니다. 이 ZIP에는 시연 자료와 문서가 들어 있습니다. 앱은 위의 정식 릴리스에서 받으세요.

| 순서 | 데모와 단계별 이미지 | 앱 | 영상 | 자막 |
|---|---|---|---|---|
| 01 | [관찰 기록 작성과 재개방](demos/01-notes/) | Studio 28.6 | [▶ 20.6초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/01-notes/demo.webm) | [한국어](demos/01-notes/ko.vtt) |
| 02 | [목적 검색에서 교집합 계산까지](demos/02-intersection/) | Studio 28.6 | [▶ 15.1초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/02-intersection/demo.webm) | [한국어](demos/02-intersection/ko.vtt) |
| 03 | [키보드로 벡터 선택](demos/03-vector/) | Studio 28.6 | [▶ 11.9초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/03-vector/demo.webm) | [한국어](demos/03-vector/ko.vtt) |
| 04 | [순서와 관계, 계보 읽기](demos/04-relations/) | Viewer 26.6 | [▶ 13.7초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/04-relations/demo.webm) | [한국어](demos/04-relations/ko.vtt) |
| 05 | [경로와 파형, 영역 살펴보기](demos/05-media/) | Viewer 26.6 | [▶ 14.1초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/05-media/demo.webm) | [한국어](demos/05-media/ko.vtt) |
| 06 | [벡터 두 개만 JSON으로 추출](demos/06-extract/) | Viewer 26.6 | [▶ 13.6초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/06-extract/demo.webm) | [한국어](demos/06-extract/ko.vtt) |
| 07 | [NDF 24 무손실 압축과 검증](demos/07-density/) | Studio 28.6 | [▶ 14.2초](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/07-density/demo.webm) | [한국어](demos/07-density/ko.vtt) |

## NDF 24.0 · INFORMATION DENSITY

NDF 파일 관리자에서 **선택 파일 압축**을 누르고 새 파일로 저장하면 복원 검증 결과와 파일 크기를 볼 수 있습니다. FAST, BALANCED, HIGH, ULTRA, ADAPTIVE 모두 무손실 모드입니다.

| 같은 입력으로 비교 | V23 | V24 ULTRA | 감소율 |
|---|---:|---:|---:|
| 프로젝트 예제 22건 | 147,506 B | 130,258 B | 11.69% |
| 합성 자료 13건 | 3,899,568 B | 1,652,140 B | 57.63% |

35개 파일을 합치면 55.96% 줄었습니다. 규칙적인 대형 수열이 합계에 큰 영향을 주었습니다. 저장·검증 누계는 5.72초에서 31.72초로 늘었습니다. 이미 압축된 자료는 절감 폭이 작고 파일에 따라 크기가 늘어날 수도 있습니다.

[측정 조건과 한계](docs/ndf/v24.0/BENCHMARK.md)　·　[파일별 결과](docs/ndf/v24.0/sizes24.csv)　·　[예제 파일](examples/)　·　[문제 해결](HELP.md)

## 파일 확인과 라이선스

[SHA-256 목록](SHA256SUMS.txt)과 다운로드한 파일을 비교하세요. 대응 소스와 제3자 고지는 Windows ZIP에 포함됩니다. Studio와 Viewer는 [GPL-3.0-or-later](LICENSE), NDF 참조 구현과 자체 명세는 [MIT](LICENSES/MIT.txt)를 따릅니다. 구성 요소별 적용 범위는 각 배포본의 `LICENSING.md`를 확인하세요.
