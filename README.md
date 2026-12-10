# XLINK Claude 스킬

[XLINK](https://xlink.kr)에 게시물을 자동으로 올려 주는 Claude 스킬입니다.
Claude와 대화하며 만든 인스타그램 게시물(이미지·영상과 캡션)을 XLINK에 바로 등록합니다. 등록한 게시물은 연결된 Instagram, Facebook, Threads, YouTube, TikTok에 즉시 또는 예약 시각에 올라갑니다.

| 스킬 | 하는 일 |
|---|---|
| [`xlink-upload`](skills/xlink-upload/SKILL.md) | XLINK 업로드 API로 게시물 등록·예약·상태 확인 |

## 1. AI 키 발급

XLINK에 로그인한 뒤 AI 키(32자)를 발급받으세요.
AI 키는 비밀번호와 같습니다. 다른 사람에게 알려주거나 채팅에 붙여넣지 마세요.

## 2. 설치

### claude.ai (웹·데스크톱·모바일)

1. 이 페이지의 [`xlink-upload.zip`](xlink-upload.zip)을 내려받습니다.
2. claude.ai에서 **Customize → Skills → + → Create skill → Upload a skill**을 선택하고 zip 파일을 올립니다.

### Claude Code (터미널)

```bash
npx skills add xlinkkr-bit/xlink-skills --skill xlink-upload --agent claude-code
```

## 3. 환경변수 설정 (Claude Code)

```bash
export XLINK_SITE=myid.xlink.kr      # 내 XLINK 사이트 주소
export XLINK_AI_KEY=발급받은32자키
```

매번 입력하지 않으려면 위 두 줄을 `~/.zshrc` 또는 `~/.bashrc`에 추가하세요.

## 4. 사용 예시

```
카페 겨울 신메뉴 캐러셀 만들어서 xlink에 내일 오전 11시 30분으로 예약해줘
```

Claude는 업로드하기 전에 파일, 캡션, 예약 시각을 보여주고 승인을 받습니다. XLINK에는 임시저장이 없어서, 등록하면 바로 공개 게시되기 때문입니다.

## 문의

XLINK 고객센터: https://xlink.kr
