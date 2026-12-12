# XLINK AI 연동 스킬

[XLINK](https://xlink.kr)에 게시물을 올려 주는 AI 스킬입니다.
AI와 대화하며 만든 카드뉴스·영상과 캡션을 XLINK에 등록하면, 연결된 Instagram, Facebook, Threads, YouTube, TikTok에 한 번에 올릴 수 있습니다.
올린 게시물에 **댓글 키워드 → 자동 DM** 설정도 대화로 할 수 있습니다.

| 스킬 | 하는 일 |
|---|---|
| [`xlink-upload`](skills/xlink-upload/SKILL.md) | XLINK API로 게시물 등록·예약·상태 확인, 댓글 키워드 DM 자동발송 설정 |

## 사용할 수 있는 AI

이 스킬은 여러 AI가 함께 읽는 공개 형식인 **Agent Skills(`SKILL.md`)**로 만들었습니다. 이 형식을 지원하는 AI라면 같은 파일을 그대로 쓸 수 있습니다.

| AI | 사용하는 곳 |
|---|---|
| **Claude** (Anthropic) | Claude 앱(웹·데스크톱), Claude Code |
| **ChatGPT** (OpenAI) | ChatGPT, Codex |
| **Gemini** (Google) | Gemini CLI |
| **GitHub Copilot** | VS Code, GitHub |
| **Cursor** | Cursor 편집기 |

- 이 스킬은 XLINK API를 직접 호출하므로, **명령 실행과 인터넷 접속(xlink.kr)이 가능한 환경**이어야 합니다. 같은 AI라도 요금제나 실행 환경에 따라 스킬·명령 실행이 막혀 있을 수 있습니다.
- **Meta Muse** 등 위 표에 없는 AI에서는 사용할 수 있는지 그 AI에게 직접 확인한 뒤 사용하세요. 예를 들어 이 스킬의 `SKILL.md` 주소를 알려 주고 "이 스킬을 쓸 수 있어?"라고 물어보면 됩니다.

## 가장 쉬운 설치 방법 (Claude)

Claude에게 아래 문장을 그대로 보내세요.

```
이 스킬 설치해줘 https://github.com/xlinkkr-bit/xlink-skills/blob/main/skills/xlink-upload/SKILL.md
```

대화에 나타나는 스킬 카드에서 **저장**을 누르면 끝입니다. 그다음 `XLINK 사용법 알려줘`라고 말하면 AI가 준비 과정을 차례로 안내합니다.

> 회사·팀 계정이라 카드에서 저장이 안 되면 아래 "직접 설치"를 이용하세요.

## 직접 설치

### Claude 앱 (웹·데스크톱·모바일)

1. 이 페이지의 [`xlink-upload.zip`](xlink-upload.zip)을 내려받습니다.
2. claude.ai에서 **Customize → Skills → + → Create skill → Upload a skill**을 선택하고 zip 파일을 올립니다.

### Claude Code (터미널)

```bash
npx skills add xlinkkr-bit/xlink-skills --skill xlink-upload --agent claude-code
```

### 그 밖의 AI (Codex, Gemini CLI, Copilot, Cursor 등)

[`skills/xlink-upload`](skills/xlink-upload) 폴더를 통째로 그 AI의 스킬 폴더에 복사합니다. 대표적인 위치는 아래와 같습니다. (도구 버전에 따라 달라질 수 있으니 각 AI의 안내를 확인하세요)

| AI | 스킬 폴더 |
|---|---|
| Codex | `~/.codex/skills/` 또는 프로젝트의 `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot | 프로젝트의 `.github/skills/` |
| Cursor | 프로젝트의 `.agents/skills/` |

ChatGPT 앱은 스킬·플러그인 메뉴가 열려 있는 요금제에서 `xlink-upload.zip`을 올려 사용할 수 있습니다.

## 처음 한 번만 하는 준비

### 1. AI 키 발급

XLINK에 로그인한 뒤 AI 키(32자)를 발급받으세요.
**AI 키는 비밀번호와 같습니다.** 다른 사람에게 알려주거나 AI 채팅창에 붙여넣지 마세요.

### 2. 내 PC에 `xlink.env` 파일 만들기

PC에 폴더를 하나 만들고(예: `D:\xlink_upload`), 그 폴더의 **맨 위(최상위)**에 `xlink.env` 파일을 만들어 두 줄을 적습니다.

```
XLINK_SITE=내아이디.xlink.kr
XLINK_AI_KEY=발급받은32자키
```

AI가 이 폴더를 읽을 수 있게 해 주세요.
- **Claude 데스크톱 앱**: 대화창의 **+ 메뉴 → 폴더 추가**로 이 폴더를 연결합니다.
- **터미널·편집기에서 쓰는 AI** (Claude Code, Codex, Gemini CLI, Copilot, Cursor): 이 폴더를 작업 폴더로 열거나, 작업 폴더 최상위에 `xlink.env`를 둡니다.

알아두세요.
- AI는 폴더 **최상위에 있는 `xlink.env`와 `xlink.<이름>.env`만** 읽습니다. 하위 폴더나 다른 프로젝트의 키 파일은 찾지 않습니다.
- 처음 읽을 때 찾은 `XLINK_SITE`(사이트 주소)를 보여주고 맞는지 확인받습니다. 키는 화면이나 대화에 출력하지 않습니다.
- (개발자만 해당) 이 폴더를 깃(git)으로 관리한다면, `.gitignore` **파일 안에** `xlink.env` 한 줄을 적어 키가 저장소에 올라가지 않게 하세요. `.gitignore`는 폴더가 아니라 글자 파일이라 키 파일을 그 안에 넣는 게 아닙니다. 깃을 쓰지 않으면 이 단계는 필요 없습니다.

### 사이트를 여러 개 관리한다면

같은 폴더에 사이트마다 키 파일을 하나씩 만드세요. 파일 이름은 `xlink.<이름>.env` 모양으로, `<이름>`은 그 사이트를 부를 별명입니다. 파일 안은 똑같이 두 줄입니다.

```
xlink_upload\
├─ xlink.env          ← 기본 사이트
├─ xlink.cafe.env     ← XLINK_SITE=cafe.xlink.kr
└─ xlink.flower.env   ← XLINK_SITE=flower.xlink.kr
```

- `카페로 올려줘`, `flower 사이트에 예약 업로드해줘`처럼 별명을 말하면 그 키로 올립니다.
- 별명을 말하지 않으면 AI가 사이트 주소 목록을 보여주고 어느 사이트로 올릴지 묻습니다.
- 올리기 전에 연동된 사이트 주소와 인스타그램 계정을 보여주므로, 다른 사이트에 잘못 올리는 일을 막을 수 있습니다.

### 3. xlink.kr 접속 허용

AI가 xlink.kr에 접속할 수 있어야 합니다.
- **Claude 앱**: 웹 브라우저로 claude.ai 사이트에 접속 → **설정 → 기능 → 파일 생성 중 인터넷 사용 → 허용된 웹사이트**에서 기본 다운로드 사이트는 그대로 두고 `xlink.kr`을 추가하세요.
- **다른 AI**: 그 AI의 네트워크·인터넷 허용 설정에서 `xlink.kr` 접속을 허용하세요. 내 PC에서 바로 돌아가는 터미널 AI는 보통 따로 설정하지 않아도 됩니다.

### 터미널 AI라면: 환경변수로 넣어도 됩니다

```bash
export XLINK_SITE=myid.xlink.kr      # 내 XLINK 사이트 주소
export XLINK_AI_KEY=발급받은32자키
```

매번 입력하지 않으려면 위 두 줄을 `~/.zshrc` 또는 `~/.bashrc`에 추가하세요. 환경변수가 있으면 `xlink.env`보다 먼저 씁니다.

## 이렇게 말하면 돼요

| 이렇게 말하면 | 이렇게 됩니다 |
|---|---|
| `XLINK에 업로드해줘` | XLINK에 **등록만** 됩니다. XLINK에서 내용을 확인하고 **업로드 버튼**을 눌러야 SNS에 게시됩니다. |
| `12월 12일 오후 12시 30분에 예약 업로드해줘` | 정한 시각에 **자동으로 게시**됩니다. 날짜·시·분을 말하지 않으면 AI가 먼저 물어봅니다. 보내기 전에 이미지·캡션·예약 시각을 보여주고 확인을 받습니다. (무료 회원은 예약 최대 3개) |
| `XLINK 연결 확인해줘` | 연동된 XLINK 주소와 인스타그램·페이스북 계정, 예약 가능 개수를 보여줍니다. |
| `카페로 올려줘` | 사이트를 여러 개 관리할 때, `xlink.cafe.env` 키로 올립니다. |
| `방금 올린 거 상태 확인해줘` | 등록·예약 상태를 확인합니다. |
| `이 게시물에 'XLINK' 댓글 달면 자동 DM 보내줘` | 댓글 키워드 DM 자동발송을 설정합니다. 아래 "DM 자동발송 설정"을 참고하세요. |

### 사용 예시

```
카페 겨울 신메뉴 카드뉴스 만들고 해시태그 10개 넣어서 XLINK에 업로드해줘
```

- 인스타그램 해시태그는 **대표 5개를 본문에**, 나머지는 **자동댓글 1개**로 나눠 넣습니다.
- 페이스북·스레드·유튜브·틱톡 캡션은 각 채널에 맞게 따로 만듭니다.

### 올리기 전에 연동 계정을 보여 드려요

처음 올릴 때 AI가 어느 계정에 올라가는지 먼저 보여주고 확인을 받습니다.

```
현재 연동된 사용자 정보는 다음과 같아요.
- XLINK 주소: myid.xlink.kr
- 인스타그램: @my_instagram
- 페이스북: 내 페이지 이름

이 계정으로 올릴까요?
```

## DM 자동발송 설정

XLINK에 올린 게시물에 "이 댓글이 달리면 자동으로 DM 보내기"를 대화로 설정할 수 있습니다.

```
방금 올린 게시물에 'XLINK'라고 댓글 달면 XLINK 가입 링크를 DM으로 보내줘
```

AI가 아래 항목 중 정하지 않은 것만 물어보고, 전체 내용을 보여준 뒤 확인을 받고 등록합니다.

| 항목 | 고를 수 있는 것 |
|---|---|
| 키워드 | DM을 보낼 댓글 단어 (예: XLINK, 정보, 가격) |
| 매칭 방식 | 정확히 그 단어만 / 문장 속에 들어 있으면 / 모든 댓글 |
| DM 타입 | 텍스트 / 이미지 / 캐러셀 |
| 발신 대상 | 모두 / 팔로워만 / 팔로우별 |
| 링크 버튼 | 프로필 링크 인증 또는 프리미엄 회원은 3개, 그 외는 1개 |
| 댓글 자동 답글 | 직접 입력하거나 AI가 추천 |

- 인스타그램 인증이 만료되었으면 등록할 수 없습니다. XLINK에서 인스타그램을 다시 연결하세요.
- 등록이 끝나면 XLINK의 DM 설정 화면 주소를 알려 드리므로, 그 화면에서 확인·수정할 수 있습니다.
- 등록하는 순간부터 실제 댓글에 DM이 발송됩니다.

> **댓글 답글과 DM은 어떻게 나가나요?**
> 게시물에 키워드 댓글이 달리면, **그 댓글 하나에 대해 답글과 DM이 한 번씩만** 발송됩니다. 같은 댓글에 여러 번 보내지 않습니다.
> 이 기능은 Meta(인스타그램·페이스북)가 **공식 API로 제공하는 기능**입니다.

## 문의

XLINK 고객센터: https://xlink.kr
