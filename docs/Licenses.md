# Crack Reader RC1 이용 안내와 제3자 고지

**Windows 2.0.0-rc.1 · Chrome Connector 2.0.0.28**

Crack Reader는 개인 개발자가 무료로 제공하는 비공식 독서용 프로그램입니다. CrackAI, 원 서비스 운영사, 아래 구성요소의 저작자와 제휴하거나 이들의 인증을 받았다는 의미는 없습니다. 배포본을 직접 내려받아 설치하고 사용할 수 있습니다. 이 안내는 Crack Reader 자체의 소스 공개, 재판매나 재배포 권한을 추가로 부여하지 않습니다. 아래 구성요소에는 각 원저작자의 라이선스가 우선합니다.

- 이야기, 삽화와 대화의 권리는 각 권리자에게 있습니다. 저장하거나 내보낼 권한을 확인하세요. 다른 사람의 자료가 들어 있는 백업과 화면을 공개하지 마세요.
- 제품 화면과 설치 안내의 삽화는 이 앱에 쓰인 자체 자료입니다. 웰컴 일러스트 제작에 OpenAI 도구를 사용했습니다. 설명서 화면에는 예시로 만든 대화가 들어 있습니다.
- [라이선스 원문과 해당 제3자 소스 받기](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Licenses.zip) · 프로그램 설치에는 이 ZIP을 별도로 풀 필요가 없습니다. 설치 후에는 `%LOCALAPPDATA%\Programs\CrackReader-Phase00\current`에서도 주요 고지 원문을 읽을 수 있습니다.

## 설치본의 주요 구성요소

|구성요소|저작권과 고지 파일|
|---|---|
|Electron 45.8.2|Copyright Electron contributors 및 2013-2020 GitHub Inc. MIT 라이선스 전문은 `LICENSE`. 앱 이름, 아이콘, 파일 버전 등 제품 표시 정보를 반영했습니다.|
|Chromium 156.0.8078.159 및 포함 라이브러리|The Chromium Authors 및 각 저작자. `LICENSES.chromium.html`을 참조하세요. ZIP에는 Chromium과 Blink 고지 원문도 있습니다. 이 통합 고지는 여러 플랫폼의 구성요소를 포괄합니다.|
|Node.js 24.24.0|Node.js contributors 및 포함된 라이브러리의 저작자. Chrome과 PC를 연결하는 별도 실행 파일의 고지는 `Host\NODE-LICENSE.txt`에 있습니다.|
|FFmpeg|FFmpeg developers 및 각 기여자. Chromium에서 사용한 FFmpeg를 별도 `ffmpeg.dll`로 배포합니다. GNU LGPL 2.1 또는 이후 버전과 각 파일에 표시된 조건을 적용합니다.|
|그래픽 구성요소|Direct3D HLSL Compiler for Redistribution (`d3dcompiler_47.dll`) © Microsoft Corporation. All rights reserved. DirectX Shader Compiler, SwiftShader와 Vulkan 관련 고지는 `LICENSES.chromium.html`을 참조하세요.|
|MinGW-w64 · GCC 런타임|`mingw-w64-common-license.txt`, `gcc-mingw-w64-base-license.txt`에 포함된 저작권, 라이선스 및 GCC Runtime Library Exception을 참조하세요.|
|NSIS 3.11|Copyright 1999-2025 Contributors. `nsis-license.txt`, `nsis-common-license.txt`와 ZIP의 `nsis/COPYING`에 zlib/libpng, LZMA 관련 CPL 1.0 및 특별 예외가 들어 있습니다.|
|PDF 글꼴|Noto CJK를 문서에 포함했습니다. SIL Open Font License 1.1 관련 고지는 ZIP의 `runtime/Noto-CJK-Copyright.txt`에서 확인할 수 있습니다.|

설치본에 포함된 제3자 소프트웨어에 관한 권리, 면책 및 책임 제한은 각각 동봉한 원문을 따릅니다. 법률이 허용하는 범위에서 각 기여자는 명시적·묵시적 보증을 제공하지 않으며 사용에 따른 손해에 책임지지 않습니다. 각 라이선스가 허용하는 수정, 교체, 디버깅을 위한 역공학과 재결합 권리를 제한하지 않습니다. 개별 구성요소가 별도의 상표권 또는 특허권 허락을 뜻하지는 않습니다.

## 라이선스 ZIP과 소스 확인 방법

- `runtime/`에는 설치본의 고지 원문과 문서 글꼴 등의 추가 고지가 들어 있습니다. `LICENSES.chromium.html`은 브라우저에서 열고 구성요소 이름으로 검색하세요. [Electron 원본](https://github.com/electron/electron/tree/v45.8.2) · [Node.js 원본](https://github.com/nodejs/node/tree/v24.24.0)
- Chromium과 그 안의 Blink, Mozilla 계열 코드, Hunspell, Symphonia 등은 [해당 버전의 소스 트리](https://chromium.googlesource.com/chromium/src/+/156.0.8078.159/third_party/) 및 [정확한 외부 의존성 버전 목록](https://chromium.googlesource.com/chromium/src/+/156.0.8078.159/DEPS)에서 확인할 수 있습니다. 별도 저장소에 있는 구성요소는 목록에 지정된 저장소와 커밋을 사용하세요. [Electron의 Chromium 변경분](https://github.com/electron/electron/tree/v45.8.2/patches/chromium)과 [빌드 안내](https://github.com/electron/electron/blob/v45.8.2/docs/development/build-instructions-gn.md)도 함께 확인할 수 있습니다.
- `ffmpeg/Chromium-FFmpeg-for-Electron-45.8.2.tar.gz`는 Chromium의 [대응 버전](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+/9db86ce5b5b454dfc96c435f9f0723012980c37f/)에 Electron 45.8.2의 FFmpeg 패치를 순서대로 반영한 소스입니다. 원래의 GN 빌드 파일과 Windows x64 구성을 포함합니다. `ffmpeg/electron/`의 변경분은 이미 적용되어 있습니다. 중복으로 적용하지 마세요. `ffmpeg/COPYING.LGPLv2.1`과 `ffmpeg/CREDITS.chromium`을 참조하세요. Crack Reader에서 FFmpeg 자체를 추가로 변경하지 않았습니다.
- `nsis/`에는 설치기 압축 모듈을 포함한 NSIS 3.11 원본 및 Debian 3.11-1 패키지 변경분이 있습니다. [NSIS 배포처](https://deb.debian.org/debian/pool/main/n/nsis/)에서도 확인할 수 있습니다. Crack Reader에서 LZMA 압축 모듈을 변경하지 않았습니다.

제3자 코드의 고지나 원본 파일을 여는 데 문제가 있다면 [GitHub Issues](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/issues)에서 버전과 파일 이름을 알려 주세요. 개인 경로와 서재 자료는 첨부하지 마세요.
