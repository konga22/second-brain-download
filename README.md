# 세컨드 브레인 — 맥용 설치 파일

내가 배운 방식과 AI에게 고쳐 준 실수를 내 맥에 md 파일로 모아 두고, Claude Code가 일할 때마다 맞는 것을 꺼내 쓰게 하는 macOS 앱입니다. 이 저장소에는 설치 파일만 있습니다.

**[최신판 받기 (SecondBrain.dmg)](https://github.com/konga22/second-brain-download/releases/latest/download/SecondBrain.dmg)** · 소개 페이지: https://second-brain-cvj.pages.dev/

> 대학 기말 프로젝트로 만든 시연판(프로토타입)입니다. Apple 개발자 서명·공증을 받지 않았습니다.

## 필요한 것

- Apple Silicon(M1 이상) 맥, macOS 14 이상. 인텔 맥은 아직 안 됩니다.
- [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)가 설치돼 있고 로그인돼 있어야 합니다(`claude` 명령). 그 밖에 Xcode·Flutter·Node 같은 개발 도구는 필요 없습니다.

## 설치

1. `SecondBrain.dmg`를 열고, **세컨드 브레인** 아이콘을 **Applications** 폴더로 끌어 놓습니다.
2. 응용 프로그램 폴더에서 **세컨드 브레인**을 엽니다. 처음에는 "Apple에서 확인할 수 없음" 경고가 뜨고 열리지 않습니다. [완료]를 누릅니다.
3. **시스템 설정 → 개인정보 보호 및 보안**의 아래쪽 **보안** 칸에서 "세컨드 브레인이(가) 차단되었습니다" 옆 **[그래도 열기]**를 누르고, 맥 암호(또는 Touch ID)를 넣은 뒤 다시 **[그래도 열기]**를 누릅니다.
4. 한 번 열고 나면 다음부터는 그냥 열립니다.

## 처음 쓰기

1. 앱이 지식 폴더(`~/SecondBrain`)를 만듭니다. 다른 폴더를 쓰려면 설정에서 고릅니다.
2. 왼쪽 **연동** 화면에서 Claude Code 칸의 [연동]을 누르면 플러그인과 `brain` 명령이 깔립니다.
3. Claude Code를 새로 열고 "내 노트에서 ○○ 찾아 줘"처럼 물어 봅니다.

지식(노트·실수 노트)은 내 맥의 md 파일로만 저장되고 서버에 올리지 않습니다. Claude Code와 주고받는 내용은 내 Claude 계정으로만 갑니다.

## 지우기

응용 프로그램 폴더에서 앱을 휴지통으로 옮깁니다. 지식 폴더(`~/SecondBrain`)는 내 md 파일이라 남겨 둡니다. 플러그인은 연동 화면 [해제] 또는 `claude plugin uninstall second-brain@second-brain-local`.

## 사용 허락

Copyright © 2026 김민상. 개인·학습·비상업 목적이면 누구나 무료로 쓸 수 있습니다. 상업적 이용과 다시 배포는 허락이 필요합니다. 전체 조건은 [LICENSE.txt](LICENSE.txt)에 있고, 설치 파일 안에도 같은 파일과 글꼴(Pretendard, OFL-1.1) 고지가 들어 있습니다.

홈 배경의 움직이는 생물 화면은 [@ClaudeDevs 게시물](https://x.com/ClaudeDevs/status/2121392666244186327)의 디자인 방향을 참고했습니다(코드는 쓰지 않음).
