# MOTTA FM27 출전시간 알림 & 단톡방

Football Manager 27 BepInEx 모드. 출전시간을 약속받은 선수들이 실제로 그만큼 뛰는지 경기마다 기록하고, 모자라는 선수를 게임의 메시지함으로 알려 줍니다. 선수들이 경기·부상·생일·이적설로 떠드는 **선수단 단톡방**과, 출전시간에 불만이 생긴 선수가 감독에게 보내는 **DM**이 함께 들어 있습니다.

> **베타 버전**입니다. 문제가 생기면 [버그 제보](https://github.com/wakoop/fm27-playtime-chat-kr/issues/new/choose)에 진단 ZIP과 함께 알려 주세요.

## 다운로드

[Releases](https://github.com/wakoop/fm27-playtime-chat-kr/releases/latest)에서 `MOTTA-FM27-PlaytimeChat-v….zip`을 받으세요. GitHub가 자동으로 붙이는 *Source code* 파일은 설치 파일이 아닙니다.

## 필요한 것

- Windows, Steam판 Football Manager 27 (27.1.1에서 확인)
- BepInEx 6 IL2CPP (be.793 이상). 설치한 뒤 게임을 한 번 켰다 꺼야 준비됩니다.

## 설치

1. ZIP을 **모두 압축 풀기** 합니다.
2. FM27을 끄고 `Install_FM27.cmd`를 실행합니다. Steam 게임 폴더를 스스로 찾고, 이전 버전은 백업한 뒤 바꿉니다.

직접 설치하려면 ZIP의 `files\BepInEx` 폴더를 게임 폴더(`fm.exe`가 있는 곳)에 덮어 넣으면 됩니다.

## 쓰는 법

| 키 | 하는 일 |
|---|---|
| `Ctrl+F10` | 단톡방 창 열기/닫기 (화면 오른쪽 아래 아이콘으로도). 단톡방을 꺼 두었으면 설정 창 |

- 설정 창은 단톡방 창 위쪽의 **설정** 버튼으로 엽니다.
- 아이콘에 마우스를 올리면 나오는 작은 **×**로 아이콘만 숨길 수 있습니다(단톡방은 그대로). `Ctrl+F10`, 답장을 기다리는 DM, 게임 재시작 때 다시 나옵니다.
- 다른 단축키(지금 바로 점검 등)는 기본으로 꺼져 있고, 설정 파일에서 켤 수 있습니다.

### 출전시간 점검
- 경기마다 선수별 출전 시간을 기록하고, **5경기마다**(1~20경기로 변경 가능) 주의·경고 단계 선수를 모아 메시지함에 넣습니다. 주의·경고 선수가 없으면 메시지를 만들지 않습니다.
- 그 사이에도 단계가 오르면(정상→주의, 주의→경고) 바로 알려 줍니다.
- 약속된 출전 지위별 기대 비율과 최근 10경기 실제 비율을 비교하고, 게임 자체의 판단(약속 부합 여부·만족도)도 함께 봅니다.
- 메시지의 선수 이름을 누르면 프로필이 열립니다.

### 선수단 단톡방
- 선수들이 성격과 나이에 맞는 말투로 경기 결과, 부상, 생일, 이적설, 영입·이탈, 벤치 생활, 복귀를 이야기합니다.
- 주의·경고로 오른 선수는 감독에게 DM을 보냅니다. 버튼으로 답하면 선수가 반응하고, 그 반응에 다시 답하며 **2~3번 주고받습니다**.
- "다음 경기에 기회 줄게"라고 약속하면 기억했다가, 2경기 안에 선발로 쓰지 않으면 선수가 다시 따집니다.
- 단톡방을 꺼도 출전시간 알림은 메시지함으로 계속 옵니다.

### AI 대화 (선택, 기본 꺼짐)
- 켜면 DM에 버튼 대신 직접 쓴 말로 답할 수 있고, 선수의 답은 AI가 씁니다.
- AI FM Chat과 같은 방식: 쓰고 있는 **ChatGPT · Claude · Gemini(구글)** 구독 계정으로 각 회사의 공식 프로그램(Codex · Claude Code · Antigravity)에 로그인해 씁니다. API 키도 종량 과금도 없습니다(구독 사용량 한도 안에서).
- 켜면 직접 쓴 말과 선수 이름·상황 설명이 고른 AI 회사로 전송됩니다. 끄면 아무것도 보내지 않습니다.

## 호환성

- AI FM Chat, ELEVENFORM, FM Scoreboards, FM Media Desk Bridge, EGO, FaceDrop, MOTTA 시즌 결산·이적 마감 알림 등 플러그인 34개와 함께 켜서 확인했습니다.
- Nero 스킨에서 확인했습니다. 화면 구조는 스킨과 상관없이 같고 글꼴·여백은 게임에서 읽어 오지만, 기본 스킨 화면은 아직 직접 확인하지 못했습니다.
- 세이브 파일은 건드리지 않습니다.

## 모드가 저장하는 것

- `BepInEx\PromiseKeeper\careers` — 커리어별 출전 기록과 단톡방 대화
- `BepInEx\PromiseKeeper\logs` — 날짜별 기록(14일 뒤 자동 삭제)
- `BepInEx\config\fm27mods.promisekeeper.cfg` — 설정

## 버그 제보

1. 문제 화면을 스크린샷으로 찍습니다.
2. 게임을 끄고 ZIP의 `Collect_Diagnostics.cmd`를 실행 → 바탕화면에 진단 ZIP이 생깁니다(사용자 이름·PC 이름·경로·Steam ID·메일은 가림, 자동 전송 없음).
3. [버그 제보](https://github.com/wakoop/fm27-playtime-chat-kr/issues/new/choose)에 스크린샷과 ZIP을 첨부해 주세요.

## 지우기

게임을 끄고 `BepInEx\plugins\PromiseKeeper` 폴더를 지웁니다. 기록까지 지우려면 `BepInEx\PromiseKeeper`와 설정 파일도 지웁니다.

## 고지

일부 게임 읽기 코드는 Season Recap KR(MIT)에서 가져왔습니다. 자세한 내용은 ZIP의 `THIRD-PARTY-NOTICES.md`.
