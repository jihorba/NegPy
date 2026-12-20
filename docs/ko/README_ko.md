<div align="center">
  <img src="../../media/icons/icon.svg" width="96" height="96" alt="NegPy Logo"><h1>NegPy</h1>

  [![CI](https://github.com/marcinz606/NegPy/actions/workflows/ci.yml/badge.svg)](https://github.com/marcinz606/NegPy/actions/workflows/ci.yml)
  [![Release](https://img.shields.io/github/v/release/marcinz606/NegPy)](https://github.com/marcinz606/NegPy/releases)
  [![Downloads](https://img.shields.io/github/downloads/marcinz606/NegPy/total)](https://github.com/marcinz606/NegPy/releases)
  [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](../../LICENSE)

  [![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey)](#getting-started)
  [![Film](https://img.shields.io/badge/film-C41%20%7C%20B%26W%20%7C%20E6-red?logo=googlephotos&logoColor=white)](../PIPELINE.md)
  [![Languages](https://img.shields.io/badge/languages-EN%20%7C%20日本語%20%7C%20한국어%20%7C%20中文%20%7C%20DE%20%7C%20VI%20%7C%20NB%20%7C%20IT-informational)](USER_GUIDE_ko.md)

  [![Python](https://img.shields.io/badge/python-3.13%2B-blue)](../../pyproject.toml)
  [![Rust](https://img.shields.io/badge/rust-negpy__core-orange?logo=rust)](../../negpy_core)
  [![GPU](https://img.shields.io/badge/GPU-WebGPU-005A9C)](../PIPELINE.md)
  [![Qt](https://img.shields.io/badge/UI-PyQt6-41CD52?logo=qt&logoColor=white)](https://www.riverbankcomputing.com/software/pyqt/)
  [![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
  [![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

  [![Stars](https://img.shields.io/github/stars/marcinz606/NegPy?style=flat&logo=github)](https://github.com/marcinz606/NegPy/stargazers)
  [![Contributors](https://img.shields.io/github/contributors/marcinz606/NegPy)](https://github.com/marcinz606/NegPy/graphs/contributors)
  [![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/JySNzUWgwy)
</div>

NegPy는 필름 네거티브와 슬라이드 스캔을 완성된 사진으로 바꿔 줍니다. 단순히 색을 반전하는 데서 그치지 않는, 필름 스캔 전용 도구가 필요해서 만들었습니다. 필름과 인화지의 동작을 모델링하고, 랩 스캐너의 편의 기능을 더했습니다. Linux, macOS, Windows에서 동작합니다.

![NegPy 메인 창](../media/0680.webp)

> 이 문서는 [marcinz606/NegPy](https://github.com/marcinz606/NegPy) 공식 저장소의 `README.md`(0.71.1 기준)를 한글로 번역한 것입니다. 원문과 내용이 다를 경우 원문이 우선합니다.

[사용자 가이드](USER_GUIDE_ko.md)는 모든 패널과 컨트롤을 설명합니다(앱에서는 각 패널의 ⓘ를 누르면 열립니다). [PIPELINE.md](../PIPELINE.md)(영문)는 수학적 원리를 설명합니다.

## 언어

데스크톱 인터페이스는 영어, 중국어 간체(简体中文), 일본어(日本語), 한국어, 독일어(Deutsch), 베트남어(Tiếng Việt), 노르웨이어 보크몰(Norsk bokmål), 이탈리아어(Italiano)를 지원합니다. 패널 가이드는 베트남어를 제외한 모든 언어로 번역되어 있습니다. **Preferences → Interface → Language**에서 언어를 고른 뒤 NegPy를 다시 시작하세요. **System Default**는 시스템 언어를 따르며, 지원하지 않는 언어는 영어를 사용합니다. 번역되지 않은 패널은 영어로 표시됩니다. 번역을 갱신하거나 추가하려면 [CONTRIBUTING.md](../../CONTRIBUTING.md#translations)를 참고하세요.

## 기능

### 변환 (Conversion)

* 오렌지 마스크를 각 채널 고유의 감광도(sensitometry)로 제거합니다. 카메라 프로파일도, 가장자리 색상 추출도 필요 없습니다.
* 프린트는 밀도 공간에서 H&D 곡선(toe, 직선 구간, shoulder)으로 만들고, 암실 인화지처럼 ISO-R 단위로 등급을 매깁니다.
* Auto Density와 Auto Grade가 각 프레임을 조정 가능한 목표값에 맞춰 측광합니다.
* Ilford, Kodak, Foma, Fuji 데이터시트에서 가져온 인화지 프로파일.
* 컬러 네거티브, 흑백, 슬라이드 모드. 슬라이드는 촬영된 그대로 열리며, 바랜 필름용 Auto Density/Auto Grade와 브래킷 노출의 HDR 병합을 선택적으로 쓸 수 있습니다.

### 롤 (Rolls)

* 라이브러리는 롤의 목록입니다. 가져온 폴더이거나, 임의의 프레임으로 만든 가상 롤입니다.
* 필름 모드, 크롭, 캘리브레이션, 측광, RAW 디코드, 렌즈, 메타데이터에 대한 롤 단위 기본값이 있으며, 프레임별로 재정의할 수 있습니다.
* Roll Analysis는 롤 전체 또는 그 안의 한 장면에 속한 모든 프레임에 같은 기준선을 적용합니다.
* Keep/reject 선별, 하프 프레임 분할, 스티칭, 메타데이터 또는 (선택 사항인) 콘텐츠 기반 검색.

### 캡처 (Capture)

* 필름 스캐너: USB 연결의 Plustek OpticFilm 8200i SE, 8200i, 8100 V2, 8300i SE, 7600i v1, 7600i v2, 그리고 Nikon Coolscan, Reflecta, Pacific Image와 SANE이 지원하는 모든 스캐너.
* 테더링 카메라 스캐닝(macOS와 Linux). [Scanlight](https://github.com/jackw01/scanlight)를 이용한 협대역 RGB 캡처와 서브픽셀 Trichrome 병합 포함([가이드](CAMERA_SCANNING_ko.md)).
* 플랫필드 보정, 협대역 광원용 센서 캘리브레이션, 파일에서 읽은 렌즈 보정.
* 카메라 RAW, TIFF, DNG, JPEG XL, 그리고 Pakon, Coolscan NEF, Flextight FFF, Noritsu 같은 스캐너 포맷.

### 편집 (Editing)

* 다각형, 타원, 카드 가장자리 마스크를 이용한 Dodge & Burn. 마스크마다 강도, 페더, 콘트라스트 등급, 톤 제한을 따로 설정합니다.
* 먼지, 머리카락, 스크래치 제거: 자동, IR 채널 기반 또는 직접 칠하기 방식이며, 필름 그레인은 유지합니다.
* 암실 도구: 테스트 스트립, 링어라운드, 스텝 웨지, 존 오버레이, 스팟 덴시토미터, 존 배치.
* 콘트라스트 마스크, 틸트와 스윙, 가장자리 번, 필드 캐리어(filed carrier)와 프린트 매트.
* 흑백용 리스(lith), 사이아노타입, 토너.
* wgpu(Vulkan, Metal, DX12)를 통한 GPU 렌더링과, 같은 결과를 내는 Rust 기반 멀티코어 CPU 경로.

### 출력 (Output)

* ICC 색상 관리, 모니터 프로파일 감지, 소프트 프루핑.
* JPEG, TIFF, PNG, WebP, JPEG XL로 익스포트. 테두리, 프리셋, 콘택트 시트, [파일명 템플릿](TEMPLATING_ko.md)을 지원합니다.
* 다른 편집기용 플랫 16비트 TIFF 마스터, 또는 파이프라인을 거치지 않는 리니어 익스포트.
* 장비와 촬영 메타데이터를 EXIF와 XMP에 기록.

### 데이터 (Your data)

* 비파괴: 원본 파일은 절대 수정하지 않습니다.
* 편집 내용은 파일 내용을 키로 하는 로컬 SQLite 데이터베이스에 저장되므로 파일을 옮겨도 됩니다. 선택적으로 `.negpy` 사이드카를 스캔 옆에 둘 수 있습니다.
* 실행취소 히스토리와 이름 붙인 work print는 재시작 후에도 유지됩니다.
* [단축키](KEYBOARD_ko.md)는 재설정할 수 있습니다.

## 시작하기

소스에서 직접 실행하는 방법을 권장합니다. 수정 사항이 `main`에 올라오는 즉시 받을 수 있고, 서명되지 않은 앱에 대한 시스템 경고도 뜨지 않습니다. 절차는 [CONTRIBUTING.md](../../CONTRIBUTING.md#development-setup)에 있습니다. `uv`와 `rustup`을 설치한 뒤 `make install`과 `make run`을 실행하세요.

[Releases 페이지](https://github.com/marcinz606/NegPy/releases)에서 OS에 맞는 빌드를 내려받을 수도 있습니다. 새 버전이 나오면 ⋯ 메뉴에 점이 표시되고, Help 메뉴의 **Update to vX.Y.Z…**로 설치합니다. 빌드는 서명되지 않았으므로 처음 실행할 때 경고가 표시됩니다.

### Linux

`.AppImage` 파일에 `chmod +x`로 실행 권한을 주고 실행하세요.

SANE과 카메라 스캐닝을 쓰려면(선택 사항):
```
sudo apt install libsane        # Debian/Ubuntu
sudo pacman -S sane libgphoto2  # Arch
```

### Nix

```bash
nix run github:marcinz606/NegPy
```
또는 flake 입력으로 추가하세요:
```nix
{
  inputs.negpy.url = "github:marcinz606/NegPy";
  outputs = { self, nixpkgs, negpy, ... }: {
    # negpy.packages.<system>.default
  };
}
```

### macOS

1. `.dmg`를 열어 NegPy를 `/Applications`로 드래그합니다.
2. 터미널에서 `xattr -cr /Applications/NegPy.app`을 실행합니다.
3. 앱을 실행합니다.

SANE과 카메라 스캐닝을 쓰려면(선택 사항, [Homebrew](https://brew.sh/)):
```
brew install sane-backends libgphoto2
```

DMG를 직접 빌드하려면 `NEGPY_MACOS_ARCH=x86_64`(Intel) 또는 `NEGPY_MACOS_ARCH=arm64`(Apple Silicon)를 설정하세요.

### Windows

경고를 넘기고 설치 프로그램을 실행하세요.

Plustek OpticFilm 스캐너는 SilverFast 드라이버 대신 [Zadig](https://zadig.akeo.ie/)로 설치하는 WinUSB 드라이버가 필요합니다. [PLUSTEK_WINDOWS.md](../PLUSTEK_WINDOWS.md)(영문)를 참고하세요. 카메라 스캐닝은 Windows에서 쓸 수 없습니다.

## 데이터 위치

모든 데이터는 `Documents/NegPy`에 있습니다. Windows에서 이 폴더가 차단되면 NegPy가 다른 폴더를 물으며 Local AppData를 제안합니다. `NEGPY_USER_DIR`로 둘 다 재정의할 수 있습니다.

* `edits.db`: 편집 내용.
* `settings.db`: 앱 설정.
* `cache/`: 썸네일. 삭제해도 안전합니다.
* `export/`: 기본 익스포트 폴더.
* `icc/`: 인화지 및 프린터 프로파일.
* `override.toml`: 시작 시 재정의 설정(아래 참고).

## 문제 해결

NegPy가 시작할 때 충돌하거나 화면이 잘못 렌더링되면 `override.toml`(첫 실행 때 생성됨)을 편집하세요. `[performance]` 값 대부분은 Preferences(`Ctrl + ,`)에도 있지만, 파일의 값이 우선합니다.

```toml
[rendering]
# Options: "auto", "vulkan" (Linux/Win), "dx12" (Win), "metal" (macOS), "cpu"
backend = "vulkan"

[display]
# Qt scene-graph backend. Options: "auto", "vulkan", "d3d12", "metal", "opengl", "software"
qt_rhi_backend = "auto"

# Window system plugin (Linux only). Options: "auto", "xcb", "wayland"
qt_platform = "auto"

[performance]
# Cap GPU texture size in pixels — useful on low-VRAM cards. "auto" = no limit.
max_texture_size = "auto"

# Force HQ preview on/off. Uncomment to override saved preference.
# force_hq_preview = false

# Long edge of the interactive preview in pixels (512-8192). Higher is a sharper
# canvas and more VRAM per frame.
# preview_render_size = 1600

# Preview cache size — keeps recently-viewed photos in memory for instant navigation.
# Lower these on low-RAM machines. Uncomment to override defaults (~1.2 GB / 8 photos).
# preview_cache_max_bytes = 1200000000
# preview_cache_max_entries = 8

[logging]
# "debug", "info", "warning", "error"
level = "info"
```

GPU 백엔드가 충돌하면 `backend = "cpu"`로 GPU 렌더링을 끌 수 있습니다.

## 더 보기

* [로드맵](../ROADMAP.md)(영문)
* [변경 이력](../CHANGELOG.md)(영문)
* [기여하기](../../CONTRIBUTING.md)

## 라이선스

[GPL-3](../../LICENSE).

## 후원

NegPy가 마음에 드신다면 필름 한 롤을 사 주세요. 테스트 데이터가 더 늘어납니다 :)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/marcinzawalski)
