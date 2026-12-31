# Crack Reader

**크랙AI에서 나눈 대화를 내 PC에 책처럼 보관하고, 읽던 장면부터 다시 펼쳐 보세요.**

Crack Reader의 **첫 Windows 독립판 공개 베타**입니다. 서재와 독서는 Windows 앱에서, 대화 저장은 Chrome 수집기에서 담당합니다. 개인이 개발한 비공식 프로그램이며 CrackAI 공식 서비스와 제휴한 제품이 아닙니다. 무료로 사용할 수 있고 **Basic 일반 기능에는 API 키나 유료 AI 구독이 필요하지 않습니다.**

### [Windows용 설치·업데이트 파일 받기 · 128.69 MiB](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Windows-x64-Setup.exe)

**[RC1 공개 베타 내역·모든 파일](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/tag/v2.0.0-rc.1)**　·　[처음 설치하기](docs/Install.md)　·　[기존 Chrome 자료 옮기기](docs/Migration.md)　·　[실행 화면 17장](docs/Screens.md)

> [!IMPORTANT]
> **기존 Chrome 확장판을 먼저 삭제하지 마세요.** 원래 Chrome 프로필에서 통합 백업을 만들어 설치 폴더 밖에 보관하세요. 옛 확장의 `Update.cmd`로는 독립판으로 이전할 수 없습니다. [이전 순서와 지원 형식 확인](docs/Migration.md)

![Crack Reader 서재에서 책을 고르는 화면](docs/images/library.png)

## 무엇을 받으면 되나요?

**Windows 10·11 x64**용입니다. 수집은 **데스크톱 Google Chrome 120 이상**에서 사용하세요. 가능하면 최신 Chrome을 권장합니다. 기본 설치에는 EXE 하나만 있으면 됩니다. 안에 든 수집기를 Chrome에 직접 등록해 주세요.

|파일|용도|
|---|---|
|[Windows 앱 2.0.0-rc.1 · EXE](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Windows-x64-Setup.exe)|처음 설치하거나 기존 PC판을 업데이트할 때|
|[Chrome Connector 2.0.0.28 · ZIP](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-Connector-2.0.0.28.zip)|수집기를 별도 폴더에서 관리할 때만 사용합니다. PC 앱도 필요합니다.|
|[설치·사용 안내 PDF](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Install-and-Use-KO.pdf) · [이전 안내 PDF](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Migration-KO.pdf)|화면을 보며 따라 하거나 파일로 보관할 때|
|[개인정보처리방침 PDF](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Privacy-KO.pdf) · [제3자 고지 ZIP](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-Licenses.zip)|저장 범위, 외부 연결과 라이선스를 확인할 때|
|[SHA-256 목록](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/download/v2.0.0-rc.1/Crack-Reader-2.0.0-rc.1-SHA256SUMS.txt)|다운로드 결과를 [설치 안내](docs/Install.md)에 따라 비교할 때|

베타 설치기는 **코드 서명이 없어** Windows에서 ‘알 수 없는 게시자’ 경고가 나타날 수 있습니다. 출처와 해시가 일치하지 않거나 보안 정책상 허용되지 않으면 실행하지 마세요. GitHub가 표시하는 **Source code**는 이 안내 저장소의 사본입니다. 설치할 때는 위 EXE를 선택하세요.

## 처음 설치하고 한 화면 저장하기

1. Chrome을 종료하고 설치 파일을 열어 **설치**를 누르세요. 앱에서 **새 서재 만들기**를 누르고 **수집 확장 폴더 열기**로 폴더 위치를 확인하세요.
2. 대화를 보관할 Chrome 프로필에서 주소창에 `chrome://extensions`를 입력하세요. **개발자 모드 → 압축해제된 확장 프로그램을 로드**에서 앱이 열어 준 **Connector** 폴더를 선택하세요.
3. Chrome 확장 메뉴에서 **Crack Reader Connector → PC 연결 허용**을 누르세요. 작성 중인 글을 보관한 뒤 기존 대화 탭을 새로고침하세요.
4. 대화방의 **Reader → 지금 저장**을 누르세요. **PC 연결됨**은 저장 준비 상태입니다. 실제 저장 결과와 PC 서재의 마지막 문장을 대조하세요. 서재는 **F5**로 갱신할 수 있습니다.

[설치 화면부터 따라 하기](docs/Install.md) · [Chrome 연결 단계](docs/Install.md#connector)

### 기존 Chrome Basic을 사용했다면

1. **기존 Basic → 설정 → 데이터 관리 → 통합 백업**에서 전체 백업을 만들고 별도의 안전한 위치에 복사하세요. 암호는 따로 보관하세요.
2. 기존 확장은 **사용 중지**해 두세요. 새 수집기와 동시에 사용하면 같은 대화를 두 번 모을 수 있습니다.
3. Windows 독립판을 설치하고 **백업에서 시작하기**로 통합 백업을 가져오세요.
4. 작품과 진행, 기록 수, 이전 답변, 책갈피·메모와 설정을 확인하세요. 새 PC 백업을 만든 뒤 수집기를 연결하고 한 화면만 저장해 보세요. 모두 확인한 뒤에만 원래 확장을 정리하세요.

기존 공개판 [Basic 1.11.2 Beta RC2](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/tag/basic-v1.11.2-beta)와 RC32 형식으로 만든 합성 통합 백업을 시험했습니다. 더 오래된 판이나 개별 내보내기 파일의 호환성은 보장하지 않습니다. [옮겨지지 않는 자료와 수량 차이 확인](docs/Migration.md)

## 서재를 이렇게 사용해 보세요

**이어 읽기**로 마지막 장면을 찾고, 글자 크기와 행간을 바꾸거나 집중 모드를 켜세요. 저장한 내용은 오프라인에서도 읽을 수 있습니다.

![그림이 포함된 독서 화면](docs/images/illustrated.png)

- **기억나는 문장으로 찾기**　대화 기록에서 검색어와 작성자, 번호 범위를 조합하고 같은 위치의 이전 답변을 비교하세요. 좋아하는 장면에는 책갈피와 메모를 남길 수 있습니다.
- **이야기 정리하기**　등장인물과 관계도, 세계관, 사건, 기억과 규칙을 진행별로 정리하고 필요한 자료를 로어팩으로 묶으세요.
- **외부 AI와 직접 작업하기**　AI 작업에서 기록과 참고 자료를 고르고 요청을 미리 봅니다. 복사하거나 파일로 저장해 직접 전달하세요. 답변을 가져온 뒤 원문 근거를 대조하고 필요한 항목만 승인합니다. 앱이 외부 AI를 자동으로 호출하지 않습니다. 외부 서비스의 요금과 보관 정책은 별도입니다.

![대화 기록에서 작성자와 범위를 고르고 원문을 확인하는 화면](docs/images/search.png)

이미지는 가상 자료로 실행한 화면입니다. [관계도, 장기기억, 로어팩, 수집기와 백업 화면 보기](docs/Screens.md)

## 자동 저장과 그림 권한

- **지금 저장**으로 한 화면을 먼저 확인하세요. 과거 기록은 **이전 대화 수집**으로 불러오고, 이후 기록은 해당 진행에서 **자동 저장**을 켜세요. 사이트에서 전체 건수를 알려 주지 않는 경우 처음과 마지막 장면을 직접 확인하세요.
- **그림**은 서버 이름을 보고 필요한 곳만 허용하세요. 같은 서버를 쓰는 다른 작품에도 적용됩니다. 거절해도 본문을 저장할 수 있습니다. 나중에 **Reader → 추가 기능 → 빠진 그림 보완**을 사용할 수 있습니다.
- PC의 **앱 설정 → 대화 그림 → 이미지 서버 관리**에서 저장과 Chrome 권한을 따로 관리합니다. 권한을 해제해도 이미 저장한 파일은 남습니다. [권한과 외부 통신 안내](docs/Privacy.md)

## PC판 업데이트와 백업

**현재 PC판을 업데이트할 때**는 수집을 멈추고 전송 대기가 없는지 확인하세요. 서재와 Chrome 초안을 백업하고 Chrome과 앱을 모두 종료한 뒤 같은 Windows 계정에서 새 EXE를 실행하세요. Chrome의 확장 관리에서 수집기를 새로고침하고 대화 탭도 새로고침하세요. [별도 폴더 업데이트와 제거 안내](docs/Install.md#update)

서재는 기본적으로 `%LOCALAPPDATA%\CrackReader\Library`에 있습니다. **데이터 관리 → 서재 백업 만들기**로 다른 저장 장치에도 보관하세요. 새 PC의 빈 서재에서 백업을 복원할 수 있습니다. 분할 백업은 목록과 모든 조각을 함께 옮기세요. Chrome 초안·문구·사이트 기억 사본·용어장은 **Chrome 자료 옮기기**를 통해 따로 선택하세요.

**서재와 새 백업은 평문입니다.** 기존 암호화 백업도 가져온 사본은 복호화됩니다. 개인 파일은 공유 폴더에 두지 마세요. PC의 서재를 지워도 원래 사이트 대화가 삭제되지 않습니다. [개인정보처리방침](docs/Privacy.md) · [라이선스와 고지](docs/Licenses.md)

## 자주 묻는 질문과 알려진 제한

**Chrome 확장만 설치해도 되나요?**  
이번 버전은 Windows 앱에 서재를 저장합니다. PC 앱을 설치하고 같은 Windows 계정의 Chrome에서 수집기를 연결해 주세요.

**‘비공개 출시 후보판’이라고 표시됩니다.**  
공개 베타는 검증했던 파일을 그대로 사용합니다. 앱에 ‘비공개 출시 후보판 1’, Chrome에 ‘수집기 28 비공개 시험’ 문구가 남을 수 있습니다. 버전과 파일 지문을 확인하세요.

**연결됐는데 책이 안 보입니다.**  
사이트 탭을 새로고침한 뒤 저장 결과, 진행 이름, **상세 진단 → 전송 대기**를 확인하세요. 대기 중인 자료가 있다면 확장을 지우지 말고 연결을 확인한 뒤 재전송하세요.

**기기 번역이 되지 않습니다.**  
운영체제, 브라우저, 언어 조합과 언어팩에 따라 제한됩니다. 수집기의 **설정 안내 → 기기 번역**에서 지원 여부를 확인하세요. 처음에는 언어팩 다운로드가 필요할 수 있습니다.

**어디까지 시험했나요?**  
격리된 환경에서 합성 자료, Linux Electron, Chromium 모의 대화방과 Wine 설치기로 점검했습니다. 실제 Windows PC의 설치·업데이트와 Chrome 연결, 실제 사이트의 수집과 이미지 권한, 언어팩 동작은 추가 확인이 필요합니다. 이용 권한이 있는 자료만 저장해 주세요.

## 오류 제보와 개선 요청

[GitHub Issues](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/issues)에 **Windows·Chrome·앱과 수집기 버전, 누른 순서, 기대한 결과와 실제 현상**을 남겨 주세요. 공개 게시판입니다. 개인 대화, 계정명, 파일 경로, 백업과 그림 주소가 보이는 화면은 올리지 마세요.

[공개 베타 다운로드](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases/tag/v2.0.0-rc.1) · [전체 버전 기록](https://github.com/jamonghuh0918-bit/Crack-Reader-Beta/releases) · [화면으로 보는 사용법](docs/Screens.md)
