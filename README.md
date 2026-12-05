<div align="center">

# quilleaf

**Obsidian 볼트를 그대로 여는 마크다운 노트 앱**

<a href="https://github.com/dohyun06/quilleaf-releases/releases/latest"><img alt="latest release" src="https://img.shields.io/github/v/release/dohyun06/quilleaf-releases?style=flat-square&label=release&color=4c8c6a"></a> <a href="https://github.com/dohyun06/quilleaf-releases/releases"><img alt="downloads" src="https://img.shields.io/github/downloads/dohyun06/quilleaf-releases/total?style=flat-square&label=downloads&color=5b6fb3"></a> <img alt="platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Android-6b7280?style=flat-square">

[다운로드](#다운로드) · [기능](#기능) · [처음 열 때 막히면](#처음-열-때-막히면) · [릴리스 노트](https://github.com/dohyun06/quilleaf-releases/releases)

<img src="docs/screenshots/editor.png" alt="라이브 프리뷰로 콜아웃과 수식이 있는 노트를 편집하는 화면" width="900">

</div>

이 저장소에는 설치 파일과 릴리스 노트만 올라갑니다. 소스 코드는 비공개입니다.

## 다운로드

[최신 릴리스](https://github.com/dohyun06/quilleaf-releases/releases/latest)의 Assets에서 내 기기에 맞는 파일을 받습니다.

| 기기 | 파일 | 비고 |
| --- | --- | --- |
| Windows (x64) | `quilleaf_<버전>_x64-setup.exe` | |
| macOS (Apple Silicon) | `quilleaf_<버전>_aarch64.dmg` | v0.5.0부터. Homebrew로도 설치할 수 있습니다 |
| Android (arm64) | `quilleaf_<버전>_arm64.apk` | |

macOS는 Homebrew로 설치하면 아래의 Gatekeeper 경고 없이 바로 열립니다.

```sh
brew install --cask dohyun06/tap/quilleaf
```

- 지금 macOS 빌드는 Apple Silicon(M 시리즈)용뿐입니다. Intel Mac용 `universal.dmg`는 v0.2.4까지만 있고, v0.3.0~v0.4.4에는 macOS 파일이 없습니다.
- Linux 빌드는 없습니다.

## 화면

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/reading.png" alt="어두운 테마의 읽기 보기. 수식, 콜아웃, 머메이드 다이어그램, 할 일 목록"></td>
    <td width="50%"><img src="docs/screenshots/kanban.png" alt="세 개의 열로 된 칸반 보드"></td>
  </tr>
  <tr>
    <td align="center">읽기 보기: 수식, 콜아웃, 머메이드, 할 일</td>
    <td align="center">칸반 보드</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/graph.png" alt="노트 사이의 링크를 보여 주는 그래프 보기" width="60%"></td>
  </tr>
  <tr>
    <td colspan="2" align="center">그래프 보기</td>
  </tr>
</table>

## 기능

### 노트

- **Obsidian 호환 볼트**: 위키 링크, 임베드, 콜아웃, 태그, 표, 프런트매터 속성을 라이브 프리뷰와 읽기 보기로 보여 줍니다. 쓰던 볼트 폴더를 그대로 엽니다.
- **수식과 다이어그램**: KaTeX 수식과 머메이드 다이어그램. 수식을 입력할 때 `x^2` 뒤 Space로 `x^{2}`가 되는 입력 도우미가 있습니다.
- **탐색**: 백링크, 개요, 태그 사이드바, 전문 검색, 그래프 보기, 퀵 스위처, 명령 팔레트.
- **작업 공간**: 탭, 분할 창, 창 분리. 단축키는 Obsidian 기본값을 따르고 설정에서 바꿀 수 있습니다.
- **템플릿과 데일리 노트**: Obsidian의 템플릿·데일리 노트 설정을 읽고, Templater 문법 일부를 지원합니다.
- **테마**: 다섯 가지 테마와 라이트/다크 모드, CSS 스니펫.

### 할 일과 대시보드

- **할 일**: Obsidian Tasks 형식의 체크박스 줄. 마감일, 반복, 알림, 한국어 빠른 추가, 할 일 보기 패널.
- **칸반 보드**: Obsidian Kanban 플러그인 파일과 호환됩니다.
- **대시보드**: 콜아웃과 ` ```dataview `, ` ```tasks `, ` ```todoist ` 쿼리 블록, `dataviewjs` 위젯으로 만드는 보통 노트입니다. 읽기 보기에서 마우스로 칸을 넣고 옮길 수 있습니다.
- **연동**: Todoist, Google Calendar(보기와 편집, 일정 알림).
- **뽀모도로**: 타이머와 스톱워치 모드, 집중 기록. 사이드바에서 지금 재생 중인 음악도 보여 줍니다.

### 파일 종류

- **그림**: Obsidian Excalidraw 플러그인 파일(`.excalidraw.md`)을 열고 고칩니다. 노트에 `![[그림.excalidraw]]`로 넣을 수 있습니다.
- **LaTeX**: `.tex` 파일을 열면 왼쪽에 원본, 오른쪽에 실시간 PDF 미리보기가 나옵니다. MiKTeX/TeX Live가 없으면 설정에서 Tectonic을 설치해 씁니다. (컴퓨터 앱)
- **웹 페이지 탭**: 링크를 Ctrl/Cmd+클릭하면 노트 옆 탭에서 웹 페이지를 엽니다. (컴퓨터 앱)
- **PDF, 이미지, 오디오, 동영상, YouTube** 임베드.

### AI와 자막

- **AI 패널**: 컴퓨터에 설치된 Claude Code나 Codex와 대화합니다. 지금 노트와 선택 영역을 첨부하고, 답변의 노트 줄 링크를 누르면 그 줄로 이동합니다. 에이전트가 쓰는 MCP 서버와 quilleaf 작업 안내(스킬)를 함께 제공합니다.
- **실시간 자막**: 마이크 소리를 녹음하면서 Whisper로 받아 적고, 영어는 한국어 번역을 붙입니다. 인식과 번역은 모두 이 컴퓨터에서 돌고, 녹음 파일과 기록 노트를 남깁니다. 기록을 Claude로 정리하는 기능은 선택입니다. (컴퓨터 앱)

### 동기화

- **서버 동기화**: quilleaf 동기화 서버를 거쳐 여러 기기의 노트를 실시간으로 맞춥니다. 같은 노트를 동시에 고쳐도 글자 단위로 합쳐지고, 다른 기기의 커서가 보입니다. `.md` 노트만 동기화하고 첨부 파일은 동기화하지 않습니다. 서버 주소, 볼트 ID, 토큰은 서버 관리자에게서 받습니다.
- **Git 동기화**: 컴퓨터 앱에서 커밋·push·pull로 동기화하고, Git 패널에서 변경 사항과 커밋 그래프를 봅니다. 서버 동기화와 함께 켜면 백업용(커밋과 push만)으로 동작합니다.
- **Android 앱**: 서버 동기화로 컴퓨터와 같은 볼트를 씁니다. 실시간 자막, 웹 페이지 탭, LaTeX PDF 빌드는 폰 앱에 없습니다.

## 처음 열 때 막히면

앱이 Apple 공증과 Windows 코드 서명을 받지 않았기 때문에 처음 한 번 경고가 뜹니다.

- **Windows**: SmartScreen 창에서 "추가 정보" → "실행"
- **macOS** (dmg로 설치한 경우): 앱을 한 번 열어 본 뒤 시스템 설정 → 개인정보 보호 및 보안 → "그래도 열기". 또는 터미널에서 `xattr -dr com.apple.quarantine /Applications/quilleaf.app`. Homebrew로 설치했다면 이 단계가 필요 없습니다.
- **Android**: 설치할 때 "출처를 알 수 없는 앱" 설치를 허용

## 릴리스 노트

버전마다 바뀐 점은 [Releases](https://github.com/dohyun06/quilleaf-releases/releases)에 한국어로 적습니다. 앱 안에서는 명령 팔레트의 "quilleaf 만들기 문서 열기"로 대시보드, 쿼리, 할 일, 동기화 사용법 문서를 볼 수 있습니다.
