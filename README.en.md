# NOEUL Document Studio & NDF

[한국어](README.md) · [Release notes](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/tag/nds-v30.0) · [SHA-256](SHA256SUMS.txt)

Choose **[Studio 30.0](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/nds-v30.0/Studio-30.0-Windows-x64-NDF25.zip)** to edit documents and run calculations. It includes the Viewer. Choose the **[standalone Viewer 26.6](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/ndf-v25.0/Viewer-26.6-Windows-x64-NDF25.zip)** to read, search and extract saved information. Studio 30.0 and the NDF25 Viewer can both open Reality Format files.

Extract the entire Windows x64 ZIP. Keep the executable beside its runtime folder. Start `run.bat` in Studio or `run-viewer.bat` in Viewer. The system needs Visual C++ v14 x64 runtime 14.51.36247.0 or later. Core features work offline.

## Create a digital reality

In Studio, choose **파일 → 디지털 현실 만들기…** to inspect objects, constraints and event order. Open `examples/processing.ndf` to see the stored checkpoint after three transfers. Choose **구조 검사** and **승인 후 시작** to start a new session. Opening a file never starts a simulation. The [guide](docs/nds/v30.0/) covers independent Windows packages and offline design changes.

## Keep a maintainable copy

Choose **파일 → 독립 프로그램 만들기… → 유지보수 ZIP 만들기…**. Keep Continuity.zip and your data backups separately. The archive contains an editable design, runtime source, pinned environment, verification inputs and rebuild instructions. Rebuilding requires a preinstalled Windows x64 development environment. A new export starts at UNVERIFIED.

## Compare builds for a standalone program

Choose **파일 → 독립 프로그램 만들기… → 배포 최적화**. Select **SIZE FIRST** for the smallest verified ZIP, then choose **EXE + ZIP 만들기**. Compare the folder size, memory, startup and first result before saving. Keep the entire extracted folder together.

Across eight example designs on Windows x64, the combined size of generated ZIPs fell by 30.61% compared with Studio 29.4. Building both candidates takes longer, and the time from clicking Run to seeing output increased in these trials. The sample describes generated programs, not the Studio download. Results depend on the design and machine.

## Disable shipping when inventory runs out

Open **File → 독립 프로그램 만들기… → 상태와 반응…** and select **재고 입출고와 부족 알림**. Start **검사 및 시뮬레이션** with 50 units. Ship 30 with **출고** to reach low stock, then ship 20 to disable shipping. Receive five with **입고** to enable it again. Review the rules and permissions, then approve the design. The generated app starts at 50. The simulation has no file access.

## Change a calculator’s input scale

Open **File → 독립 프로그램 만들기…**. The default calculator returns 25 for input 10. Save the original, then open **프로그램 변환…**. Enter a purpose and select **입력 배율 변경과 원래 계산 유지**. Choose x and a factor of 2. Review changes with **변환 검사 및 실행**. In the preview, input 20 now gives 25. Approve the new design and save its NDF report. Session migration requires separate approval and writes a new file. Keep the original design and session.

## Connect two calculators

In **File → 독립 프로그램 만들기…**, save a calculation with multiplier 3 and offset 0 as triple.sgo.json. Start a new calculation with the defaults 10, 2 and 5. Open **프로그램 합성…**, add the saved design and choose **순차 연결**. The B.x input should receive A.result.

Choose **연결 검사 및 실행**. The two results should be 25 and 75. Apply the reviewed design, then use **EXE + ZIP 만들기**. Keep the entire extracted folder together. Review all source designs and default data before sharing. The package includes the full design snapshots, including unselected definitions.

## Derive an application from a document

In Studio 29.6, create a table with the headers **상품명**, **수량**, and **단가** (product, quantity and unit price). Add a row with **Notebook**, **12**, and **8**. Open **File → 독립 프로그램 만들기… → 현재 문서에서 설계 도출…**. Compare search, statistics and a proposed amount calculation. The last option returns 96. The proposal is labelled separately because the table contains no formula.

Run the preview, review its inputs and limits, then approve the chosen design. Keep the original document with the saved design. Studio checks the source revision before building. A packaged application runs from its own copy.

## Build your first calculator

Open **File → 독립 프로그램 만들기…** in Studio. Select the calculation template, then choose **미리보기 → 실행**. The default expression returns 25 for an input of 10. Edit the form and save the design before choosing **EXE + ZIP 만들기**. Start `app/Program.exe` or extract the complete `Portable.zip`. Keep `genesis-runtime.zip` next to the Studio folder for subsequent builds.

The twelve starting designs cover calculations, analysis, unit conversion, document generation, validation, decisions, simulations, optimization, educational plots, SVG graphics, SET and VECTOR operations, and table processing. Programs use a shared runtime with registered operations. To revise one, open `design.sgo.json`, keep the input schema compatible and build to a new folder. Keep saved NDF data separate.

## Try the Viewer

Open the [multi-workform sample](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/examples/density24-workforms.ndf) with Ctrl+O. Pick FIBER, WAVE or MOSAIC from the document tree. The inspector follows each selection. To export two vectors, open the extraction dialog, filter by VECTOR, press Space on each row and review the limits before saving JSON. Preserve the original for future editing.

[![A sample path and its endpoints](demos/05-media/step-1.png)](demos/05-media/)

## Watch the demos

[Download the gallery](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/archive/refs/heads/main.zip), extract it and open `gallery.html` locally. The videos show the Korean Windows UI, with English captions and separate Korean subtitles. The gallery archive contains documentation and media. Use the release links above for the applications.

| # | WebM video | App | Illustrated guide |
|---|---|---|---|
| 01 | [Write, save and reopen a field note](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/01-notes/demo.webm) | Studio 28.6 | [Steps](demos/01-notes/) |
| 02 | [Find SET and calculate an intersection](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/02-intersection/demo.webm) | Studio 28.6 | [Steps](demos/02-intersection/) |
| 03 | [Navigate vector components with the keyboard](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/03-vector/demo.webm) | Studio 28.6 | [Steps](demos/03-vector/) |
| 04 | [Read stages, linked records and lineage](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/04-relations/demo.webm) | Viewer 26.6 | [Steps](demos/04-relations/) |
| 05 | [Explore paths, samples and regions](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/05-media/demo.webm) | Viewer 26.6 | [Steps](demos/05-media/) |
| 06 | [Export two vectors as JSON](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/06-extract/demo.webm) | Viewer 26.6 | [Steps](demos/06-extract/) |
| 07 | [Verify a lossless NDF 24 copy](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/raw/refs/heads/main/demos/07-density/demo.webm) | Studio 28.6 | [Steps](demos/07-density/) |

## Use the SDK without Studio

Extract the [Python SDK](https://github.com/sunset3684-glitch/NOEUL-DOCUMENT-RELEASES/releases/download/ndf-v25.0/NDF-25.0-SDK.zip). Open a terminal in its root and run the following commands with Python 3.13. Choose an unused name for each new file.

```console
python -m ndf_reality demo.ndf --create
python -m ndf_reality demo.ndf
python -m ndf_reality demo.ndf --checkpoint end
```

A selected read checks only the requested blocks. Use full validation to inspect the complete archive. See the [SDK guide](docs/ndf/v25.0/SDK.md) and [NDF 25 physical format](docs/ndf/v25.0/README.md). Static validation reaches R3. Explicit reference replay reached R5 for three integer examples.

## Storage and compatibility

V24 ULTRA reduced total file bytes by 11.69% across 22 project fixtures and by 57.63% across 13 synthetic cases. Regular sequences strongly influenced the combined result. Verified writes took 31.72 s versus 5.72 s for V23 across the 35 inputs. [Per-file results](docs/ndf/v24.0/sizes24.csv). A different document may grow. Keep original files for older readers.

Windows packages include corresponding source and third-party notices. See [GPL-3.0-or-later](LICENSE) for Studio and Viewer, [MIT](LICENSES/MIT.txt) for the NDF reference implementation and specification, and the package licensing notes for the scope of each license.
