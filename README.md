# XLINK Claude 스킬

[XLINK](https://xlink.kr)에 게시물을 올려 주는 Claude 스킬입니다.
Claude와 대화하며 만든 카드뉴스·영상과 캡션을 XLINK에 등록하면, 연결된 Instagram, Facebook, Threads, YouTube, TikTok에 한 번에 올릴 수 있습니다.

| 스킬 | 하는 일 |
|---|---|
| [`xlink-upload`](skills/xlink-upload/SKILL.md) | XLINK 업로드 API로 게시물 등록·예약·상태 확인 |

## 가장 쉬운 설치 방법

Claude에게 아래 문장을 그대로 보내세요.

```
이 스킬 설치해줘 https://github.com/xlinkkr-bit/xlink-skills/blob/main/skills/xlink-upload/SKILL.md
```

대화에 나타나는 스킬 카드에서 **저장**을 누르면 끝입니다. 그다음 `XLINK 사용법 알려줘`라고 말하면 Claude가 준비 과정을 차례로 안내합니다.

> 회사·팀 계정이라 카드에서 저장이 안 되면 아래 "직접 설치"를 이용하세요.

## 직접 설치

### claude.ai (웹·데스크톱·모바일)

1. 이 페이지의 [`xlink-upload.zip`](xlink-upload.zip)을 내려받습니다.
2. claude.ai에서 **Customize → Skills → + → Create skill → Upload a skill**을 선택하고 zip 파일을 올립니다.

### Claude Code (터미널)

```bash
npx skills add xlinkkr-bit/xlink-skills --skill xlink-upload --agent claude-code
```

## 처음 한 번만 하는 준비

### 1. AI 키 발급

XLINK에 로그인한 뒤 AI 키(32자)를 발급받으세요.
**AI 키는 비밀번호와 같습니다.** 다른 사람에게 알려주거나 Claude 채팅창에 붙여넣지 마세요.

### 2. 내 PC에 `xlink.env` 파일 만들기 (claude.ai)

PC에 폴더를 하나 만들고(예: `XLINK홍보`), 그 안에 `xlink.env` 파일을 만들어 두 줄을 적습니다.

```
XLINK_SITE=내아이디.xlink.kr
XLINK_AI_KEY=발급받은32자키
```

Claude 데스크톱 앱에서 대화창의 **+ 메뉴 → 폴더 추가**로 이 폴더를 연결하면, Claude가 파일에서 키를 읽어 씁니다. 키는 화면이나 대화에 출력하지 않습니다.

### 3. xlink.kr 접속 허용 (claude.ai)

Claude가 작업 공간에서 xlink.kr에 접속할 수 있어야 합니다.
claude.ai 웹 → **설정 → 기능 → 파일 생성 중 인터넷 사용 → 허용된 웹사이트**에서 기본 다운로드 사이트는 그대로 두고 `xlink.kr`을 추가하세요.

### Claude Code를 쓴다면: 환경변수 설정

```bash
export XLINK_SITE=myid.xlink.kr      # 내 XLINK 사이트 주소
export XLINK_AI_KEY=발급받은32자키
```

매번 입력하지 않으려면 위 두 줄을 `~/.zshrc` 또는 `~/.bashrc`에 추가하세요.

## 이렇게 말하면 돼요

| 이렇게 말하면 | 이렇게 됩니다 |
|---|---|
| `XLINK에 업로드해줘` | XLINK에 **등록만** 됩니다. XLINK에서 내용을 확인하고 **업로드 버튼**을 눌러야 SNS에 게시됩니다. |
| `12월 12일 오후 12시 30분에 예약 업로드해줘` | 정한 시각에 **자동으로 게시**됩니다. 날짜·시·분을 말하지 않으면 Claude가 먼저 물어봅니다. 보내기 전에 이미지·캡션·예약 시각을 보여주고 확인을 받습니다. (무료 회원은 예약 최대 3개) |
| `XLINK 연결 확인해줘` | 계정과 예약 가능 개수를 확인합니다. |
| `방금 올린 거 상태 확인해줘` | 등록·예약 상태를 확인합니다. |

### 사용 예시

```
카페 겨울 신메뉴 카드뉴스 만들고 해시태그 10개 넣어서 XLINK에 업로드해줘
```

- 인스타그램 해시태그는 **대표 5개를 본문에**, 나머지는 **자동댓글 1개**로 나눠 넣습니다.
- 페이스북·스레드·유튜브·틱톡 캡션은 각 채널에 맞게 따로 만듭니다.

## 문의

XLINK 고객센터: https://xlink.kr
