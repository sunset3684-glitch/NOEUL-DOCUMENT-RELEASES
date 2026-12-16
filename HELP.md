[처음으로](README.md) · [English](README.en.md)

# 설치와 파일 열기

### 다운로드한 ZIP에서 실행 파일이 보이지 않습니다

GitHub의 **Code → Download ZIP**에는 문서와 데모가 들어 있습니다. [릴리스의 Assets](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/tag/ndf-v24.0)에서 `Studio-28.6-Windows-x64-NDF24.zip` 또는 `Viewer-26.6-Windows-x64-NDF24.zip`을 선택하세요.

### 다운로드한 파일을 확인하고 싶습니다

다운로드 폴더의 PowerShell에서 다음 명령을 실행합니다. 표시된 값을 [체크섬](SHA256SUMS.txt)의 같은 파일명 옆 값과 비교하세요. 값이 다르면 실행하지 말고 공식 릴리스에서 다시 받으세요.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Viewer-26.6-Windows-x64-NDF24.zip
```

### 실행 파일을 옮겼더니 프로그램이 열리지 않습니다

ZIP 전체를 새 폴더에 풀고 함께 들어 있는 배치 파일을 실행하세요. Visual C++ 런타임과 함께 배포된 라이브러리가 필요합니다. 자세한 요건은 ZIP의 `READ_FIRST.md`에 있습니다.

### 이전 버전에서 열리지 않습니다

NDF 24를 지원하는 빌드를 사용하세요. 이전 버전으로 전달해야 한다면 원본을 보관하세요. 지원되는 V21·22 보존 사본은 원래 바이트로, V23은 지원되는 논리 레코드로 복원합니다. 일부 V24 전용 문서는 V23으로 내보낼 수 없습니다.

### 추출 파일로 다시 편집할 수 있나요?

선택 추출은 일부 값과 출처를 전달하는 기능입니다. 원본의 나머지 객체나 편집·실행 기능은 포함하지 않습니다. 전체 문서가 필요하면 NDF 원본을 함께 보관하세요.

### 영상이 다운로드되거나 자막이 보이지 않습니다

WebM을 지원하는 브라우저에서 파일을 여세요. 한국어 안내가 필요하면 [데모 모음](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/archive/refs/heads/main.zip)을 모두 풀고 `gallery.html`을 엽니다. 개별 VTT 파일과 [단계별 이미지](demos/)도 제공됩니다.
