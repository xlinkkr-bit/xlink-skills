---
name: "xlink-upload"
description: "만든 인스타그램/SNS 게시물(이미지·영상 + 캡션)을 XLINK(xlink.kr) API로 업로드하거나 예약하고, 댓글 키워드 DM 자동발송을 설정하고, 프로필 링크의 프로필·SNS 링크 버튼·블록·하단 고정메뉴·SEO를 추가·수정하고, 사이트 게시판·문서·공지사항·자주묻는질문·이벤트 게시판에 글을 쓸 때 사용. 'xlink에 올려줘', '업로드해줘', '예약 업로드해줘', 'DM 키워드 설정해줘', '업로드 상태 확인', 'SNS 링크 추가해줘', '블록 추가해줘', '팝업 등록해줘', '게시판에 글 올려줘', '공지사항 올려줘', '이벤트 등록해줘', 'FAQ 추가해줘'에 반응."
---

# XLINK 자동 업로드

instagram-content / instagram-carousel-design 스킬로 만든 결과물(슬라이드 이미지 또는 영상 + 캡션)을 XLINK API로 등록한다.
XLINK는 게시물을 연결된 모든 SNS(Instagram, Facebook, Threads, YouTube, TikTok)에 올린다. 올리는 방식은 두 가지다.

| 사용자 말 | 방식 | 결과 |
|---|---|---|
| "업로드해줘", "XLINK에 올려줘" | **등록** (`scheduled_at` 없음) | XLINK에 저장만 된다. SNS에는 아직 올라가지 않는다. 사용자가 XLINK에서 내용을 확인한 뒤 **업로드 버튼을 눌러야** 게시된다. |
| "예약 업로드해줘" | **예약** (`scheduled_at` 있음) | 지정한 날짜·시·분이 되면 사람이 누르지 않아도 **자동으로 공개 게시**된다. |

"업로드해줘"를 예약으로 바꾸거나, "예약 업로드해줘"를 시각 없이 등록으로 바꾸지 않는다.

- API 주소: `https://xlink.kr/api/v1`
- 인증: 환경변수 세 개를 쓴다.
  - `XLINK_SITE`: 내 사이트 주소 (예: `myid.xlink.kr`)
  - `XLINK_AI_KEY`: XLINK에서 발급한 AI 키 32자
  - `XLINK_MEMBERS`: 작업하는 사람의 XLINK 관리자 이메일 1개 (예: `me@example.com`)
- AI 키는 비밀번호와 같다. 채팅으로 받거나, 파일·응답·명령 출력에 쓰지 않는다.
- 셋 중 하나라도 환경변수에 없으면 키 파일(`XLINK_SITE=...`, `XLINK_AI_KEY=...`, `XLINK_MEMBERS=...` 세 줄)을 읽는다. 찾는 범위는 좁게 지킨다.
  - **연결된 PC 폴더의 최상위에서만** 찾는다. 하위 폴더를 뒤지거나(재귀 탐색), 다른 이름의 키 파일(`.env` 등)을 읽지 않는다. 다른 프로젝트의 키를 잘못 읽을 수 있기 때문이다.
  - 읽는 파일은 두 가지 이름뿐이다: `xlink.env`(기본 사이트)와 `xlink.<이름>.env`(사이트를 여러 개 관리할 때, 예: `xlink.cafe.env`, `xlink.flower.env`). `<이름>`은 그 사이트를 부르는 별명이다.
  - 키 파일이 하나면 그것을 쓴다.
  - 둘 이상이면 사용자가 "카페로 올려줘", "flower 사이트에 예약해줘"처럼 말한 별명과 같은 `<이름>`의 파일을 쓴다. 별명이 없거나 맞는 파일이 없으면 추측하지 말고, 파일마다 `XLINK_SITE` 값만 보여주고 고르게 한다.
    > 어느 사이트로 올릴까요?
    > - 기본(`xlink.env`): weblink.xlink.kr
    > - cafe(`xlink.cafe.env`): cafe.xlink.kr
    > - flower(`xlink.flower.env`): flower.xlink.kr
  - 같은 대화에서 사이트를 한 번 정했으면 사용자가 다른 사이트를 말할 때까지 그 사이트를 쓴다. 사이트가 바뀌면 '연동 계정 안내'를 다시 한다.
  - 연결된 폴더가 여러 개라 같은 이름의 키 파일이 둘 이상이면 어느 폴더 것을 쓸지 묻는다.
  - 이 대화에서 처음 읽었을 때는 찾은 파일 이름과 `XLINK_SITE` 값만 보여주고 맞는지 확인받는다. 키 값은 절대 보여주지 않는다.
  - 파일이 없으면 아래 '0. 처음 사용하는 사람 안내'의 준비 단계를 안내하고 멈춘다.
- 모든 요청에 세 헤더를 붙인다: `-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS"`
  - 이 문서의 curl 예시에 `X-Xlink-Member`가 빠져 있어도 항상 붙인다. 셸에서는 `H=(-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS")`로 묶어 `curl -sS "${H[@]}" …`처럼 쓰면 편하다.
- 작업 권한: 서버가 `XLINK_MEMBERS` 이메일로 이 사이트의 관리자인지 확인한다.
  - `XLINK_MEMBERS`가 없으면 키 파일에 `XLINK_MEMBERS=내 관리자 이메일` 한 줄을 추가하라고 안내하고 멈춘다. 이메일을 추측하거나, 대화·계정 정보에서 알게 된 이메일을 대신 넣지 않는다.
  - 맞으면 응답(`xlink-upload`는 `/connection`, `xlink-homepage`는 `/homepage`)의 `member.message`에 "마스터로 연결되었습니다.", "관리자로 연결되었습니다.", "매니저로 연결되었습니다." 중 하나가 온다. 팝업 API만은 디자이너(`helper_uid`)도 쓸 수 있어 "디자이너로 연결되었습니다."가 올 수 있다. '연동 계정 안내'에 한 줄로 함께 보여준다. 응답에 `member`가 없거나 `null`이면 이 줄은 뺀다.
  - 403 `member_denied`면 **"권한을 확인해주세요."**라고 알리고 멈춘다. 다른 이메일로 바꿔 다시 시도하지 않는다.
  - 이메일 값은 화면에 보여줄 때 앞 2글자만 남기고 가린다(예: `me***@example.com`).

## 0. 처음 사용하는 사람 안내

아래 경우에는 업로드 전에 사용법을 먼저 짧게 안내한다.
- 사용자가 XLINK 사용법, 연결 방법을 묻거나 처음 써 본다고 할 때
- `xlink.env`나 환경변수가 없어서 연결이 안 될 때
- 이 대화에서 아직 XLINK에 올린 적이 없을 때 콘텐츠(카드뉴스·캡션·영상)를 다 만들었다면 마지막에 한 번

**준비 (처음 한 번)**
1. XLINK에서 AI 키를 발급받는다.
2. 내 PC 폴더에 `xlink.env` 파일을 만들고 세 줄을 적는다:
   ```
   XLINK_SITE=내아이디.xlink.kr
   XLINK_AI_KEY=발급받은키
   XLINK_MEMBERS=내관리자이메일
   ```
   `XLINK_MEMBERS`에는 이 사이트의 마스터(`make_uid`)·관리자(`admin_uid`)·매니저(`manager_uid`) 중 본인의 XLINK 관리자 이메일을 적는다. 예전에 만든 키 파일이 있으면 이 줄만 추가하면 된다. 파일은 폴더의 **맨 위(최상위)**에 둔다. 하위 폴더에 두면 찾지 않는다. 사이트를 여러 개 관리하면 같은 폴더에 `xlink.cafe.env`처럼 `xlink.<이름>.env` 파일을 사이트마다 하나씩 만들고, "카페로 올려줘"처럼 이름을 말하면 된다고 안내한다. 사용자가 이 폴더를 깃(git)으로 관리한다고 할 때만, `.gitignore` 파일 안에 `xlink.env` 한 줄을 적으라고 안내한다(`.gitignore`는 폴더가 아니라 글자 파일이다). 깃을 쓰지 않는 일반 사용자에게는 이 내용을 말하지 않는다.
3. 지금 쓰는 AI가 그 폴더를 읽을 수 있게 한다. Claude 데스크톱 앱이면 대화의 + 메뉴 → "폴더 추가"로 연결하고, 터미널·편집기에서 돌아가는 AI(Claude Code, Codex, Gemini CLI, Copilot, Cursor 등)면 그 폴더를 작업 폴더로 열거나 키 파일을 작업 폴더 최상위에 둔다.
4. xlink.kr 접속이 막히면(연결 거부, 403) AI의 인터넷 허용 설정에 `xlink.kr`을 추가하라고 안내한다. Claude 앱이면: 웹 브라우저로 claude.ai 접속 → 설정 → 기능 → "파일 생성 중 인터넷 사용" → "허용된 웹사이트". 다른 AI는 그 AI의 네트워크·인터넷 허용 설정에서 추가한다.

AI 키는 비밀번호와 같으니 채팅창에 붙여 넣지 말라고 꼭 함께 말한다.

**이렇게 말하면 돼요** (말할 수 있는 문장을 그대로 예시로 보여준다)
- "XLINK에 업로드해줘": XLINK에 등록만 해 둠. XLINK에서 확인하고 업로드 버튼을 눌러야 게시됨
- "내일 낮 12시에 예약 업로드해줘": 정한 시각에 게시 (무료 회원은 업로드를 기다리는 예약 최대 2개)
- "XLINK 연결 확인해줘": 연동된 XLINK 주소와 인스타그램·페이스북 계정, 예약 한도 확인
- "카페로 올려줘": 사이트를 여러 개 관리할 때 `xlink.cafe.env` 키로 올림
- "방금 올린 거 상태 확인해줘": 업로드 상태 확인
- "틱톡만 10분 후에 다시 올라가게 예약해줘": 예약 업로드 중 실패한 채널만 다시 예약 (완료된 채널은 다시 올라가지 않음)
- "예약한 거 틱톡만 빼줘", "예약 전부 풀어줘": 아직 안 올라간 채널의 예약을 빼서 자동으로 올라가지 않게 함 (XLINK에서 업로드 버튼으로 직접 올림)
- "예약한 거 첫 댓글 바꿔줘", "예약한 거 이미지 바꿔줘": 아직 올라가지 않은 예약 게시물의 이미지·영상·본문·첫 댓글 수정
- "인스타는 올라갔는데 페이스북이랑 스레드 글만 바꿔줘": 일부 채널만 올라간 게시물에서 아직 안 올라간 채널의 글만 수정 (이미지·영상은 그대로)
- "이 게시물에 'DM' 댓글 달면 자동 DM 보내게 해줘": 댓글 키워드 DM 자동발송 설정 (인스타그램)
- "페이스북에도 같은 DM 설정해줘": 페이스북 게시물 댓글 DM 설정
- "https://www.instagram.com/p/… 이 게시물 엑스링크에 DM설정해줘": 이미 SNS에 올라간 게시물을 불러와 DM 설정
- "프로필 수정해줘", "프로필 하나 추가해줘": 프로필 링크 첫 화면(프로필) 추가·수정·숨김
- "SEO 설정해줘", "검색에 나오는 제목 바꿔줘": SEO 제목·설명·키워드, 공유 대표 이미지 수정
- "홈페이지 만들어줘": 홈페이지 제작은 이 스킬이 아니라 `xlink-homepage` 스킬로 한다. 설치되어 있지 않으면 https://github.com/xlinkkr-bit/xlink-skills 의 `skills/xlink-homepage`를 설치하라고 안내

안내는 5~8줄 안으로 짧게 하고, 사용자가 이미 아는 단계는 다시 말하지 않는다.

## 1. 계정 확인

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/me
```

`premium`, `reserve_limit`, `reserve_used`를 기억한다. 무료 회원은 업로드를 기다리는 예약이 최대 `reserve_limit`개다. 다계정 업로드(다른 계정에 함께 올리기)는 지원하지 않는다. 사용자가 원하면 지원하지 않는다고 알리고, 계정 목록을 조회하거나 보여주지 않는다.

### 연동 계정 안내 (업로드·예약·DM 설정 전)

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/connection
```

이 대화에서 처음 XLINK에 올리거나 DM을 설정하기 전(그리고 사이트가 바뀌었을 때) 아래처럼 보여주고 이 계정이 맞는지 확인받는다. 엉뚱한 계정에 올리는 실수를 막기 위해서다.

> 현재 연동된 사용자 정보는 다음과 같아요.
> - XLINK 주소: `weblink.xlink.kr` (엑스링크)
> - 작업 권한: 마스터로 연결되었습니다.
> - 이용 권한: 프리미엄 (2027-05-22까지, 155일 남음)
> - 인스타그램: @xlink.kr (인증 2027-01-22까지)
> - 페이스북: 엑스링크
>
> 이 계정으로 올릴까요?

- `instagram.username` 앞에 `@`를 붙인다. 페이스북은 `facebook.page_name`을 보여준다.
- 작업 권한은 `member.message`, 이용 권한은 `premium`·`premium_until`·`premium_days_left`로 쓴다. 프리미엄이 아니면 "일반" 또는 "프로필 링크 인증"(`profile_link_verified`)으로 쓴다.
- 프리미엄 판단: 홈페이지 이용 기간(`date_domain`)이 남아 있으면 인스타 프리미엄 기간과 상관없이 프리미엄이다(`premium_basis: date_domain`). 없으면 인스타 프리미엄 기간으로 확인한다. 서버가 판단하므로 응답 값을 그대로 쓴다.
- `facebook.ok`나 `instagram.ok`가 `false`면 그 채널은 연결이 만료된 것이다. "관리자 화면에서 다시 연결해 주세요, 이대로 올리면 그 채널에는 올라가지 않아요"라고 함께 알린다.
- 연결 안 된 SNS는 "연결 안 됨", `ok`가 `false`면 "인증 만료 – XLINK에서 다시 연결 필요"로 표시한다.
- `/connection`이 404면(서버가 아직 이 기능을 지원하지 않음) `/me`의 `site_url`만 보여준다.
- 사용자가 확인한 뒤에는 같은 대화에서 다시 묻지 않는다.

**하루 등록 한도**: AI로 등록할 수 있는 게시물은 일반 회원 하루 2개, 프로필 링크 인증 회원 하루 3개, 프리미엄은 제한 없음(한국 시간 0시에 다시 채워짐). `/me`의 `daily_post_remaining`이 0이면 이미지·캡션을 만들기 **전에** 알리고 멈춘다(내일 0시 이후 등록, 또는 등급 안내). 1개 남았으면 "오늘 마지막 1개"라고 알려준다. 같은 게시물을 같은 Idempotency-Key로 다시 보내는 것은 세지 않는다.

## 2. 게시물 정보 정리

| 필드 | 규칙 |
|---|---|
| `title` | 필수. 관리용 제목 (YouTube·TikTok 기본 제목으로도 쓰임) |
| `content` | 필수. 인스타그램 캡션, 2,200자 이하. 다른 채널 캡션이 비면 이 값이 쓰임 |
| `content_th` | Threads용. **content가 500바이트(한글 약 160자)를 넘으면 반드시 짧은 버전을 만든다** |
| `content_fb`, `content_yt`, `content_tt` | 선택. 채널별로 다르게 쓰고 싶을 때만 |
| `title_youtube` | 영상이면 꼭 넣는다. 아래 '유튜브 제목 태그' 참고 |
| `title_tiktok` | 영상일 때 권장 |
| `reply` | 인스타 자동댓글 1개. **본문에 넣고 남은 해시태그(6번째부터)만** 넣는다. 아래 '인스타그램 해시태그 나누기' 참고 |
| `reply_youtube` | 유튜브 검색 태그, 쉼표 구분 |
| `content_type` | `image`, `video`, `mixed`(이미지+영상 혼합) — 아래 표 참고 |
| `scheduled_at` | "예약 업로드"일 때만. ISO 8601, 한국 시간(+09:00), 지금부터 5분 이후, 초는 `00`. 생략하면 등록만 되고 사용자가 XLINK에서 업로드 버튼을 눌러야 게시됨 |
| `schedule` | 채널별 다른 시각이 필요할 때 `{"tiktok": "now", "youtube": "2026-..."}`. `"now"`는 그 채널을 예약에서 빼는 값이다(자동으로 올라가지 않고 XLINK에서 업로드 버튼으로 올림). `null`은 `scheduled_at`으로 예약되므로 빼는 데 쓰지 않는다 |
| `tiktok` | 아래 참고 |

**유튜브 제목 태그**

영상 게시물은 `title_youtube`를 꼭 넣는다(비우면 관리용 `title`이 태그 없이 유튜브 제목이 된다). 이 규칙은 API로 보내는 `title_youtube`에만 쓴다. 본문과 다른 채널 제목에는 넣지 않는다.

1. 형식: `제목 문장 #태그1 #태그2 #태그3 #태그4`. 제목 문장 뒤에 띄어쓰기로 이어 붙인다.
2. 태그는 영상 내용을 가장 잘 나타내는 4개다. 유튜브 검색 태그(`reply_youtube`)에서 핵심을 고르고, 같은 태그를 두 번 넣지 않는다.
3. 태그 안에는 띄어쓰기를 넣지 않는다(`#카페추천`).
4. 태그까지 합쳐 **100자 이하**다. 넘으면 태그 4개는 그대로 두고 제목 문장을 줄인다.
5. 사용자가 제목을 직접 줬으면 그 문장은 그대로 두고 태그만 뒤에 붙인다. 100자를 넘으면 줄인 제목을 보여주고 확인받는다.
6. 예약 승인을 받거나 등록 결과를 알릴 때 유튜브 제목을 그대로 보여준다.

**인스타그램 해시태그 나누기**

해시태그는 본문(`content`)에 기본 5개를 넣고, 6번째부터는 자동댓글(`reply`)에 넣는다.

1. 사용자가 개수를 말하면 그만큼 만든다(예: "태그 10개 넣어줘" → 10개). 말이 없으면 5개만 만든다.
2. 가장 대표적인 태그 5개(브랜드·핵심 주제)를 골라 `content` 맨 끝에 빈 줄 하나를 두고 넣는다.
3. 나머지(6번째부터)는 띄어쓰기로 이어 한 줄로 `reply`에 넣는다. 그러면 자동댓글이 1개 달린다.
4. 태그가 5개 이하이면 모두 `content`에 넣고 `reply`는 비운다(필드를 넣지 않는다).
5. 본문과 댓글에 같은 태그를 중복해서 넣지 않는다. 인스타그램은 게시물당 태그 30개까지만 허용하므로 전체 30개를 넘기지 않는다.
6. 태그를 넣은 뒤에도 `content`는 2,200자 이하여야 한다.
7. `reply`는 인스타그램 전용이다. 페이스북·스레드·틱톡 캡션(`content_fb`, `content_th`, `content_tt`)에는 채널에 맞게 태그를 따로 넣는다.

예약 승인을 받거나 등록 결과를 알릴 때, 본문에 들어간 태그와 댓글에 들어간 태그를 나눠서 보여준다.

**게시물 종류별로 올라가는 채널** (업로드 전 확인에서 사용자에게 꼭 알려준다)

| 종류 | 인스타 | 페이스북 | 스레드 | 유튜브 | 틱톡 |
|---|---|---|---|---|---|
| 동영상(`video`) | ✓ | ✓ | ✓ | ✓ | ✓ |
| 이미지·카드뉴스(`image`) | ✓ | ✓ | ✓ | ✕ | ✓ |
| 이미지+동영상 혼합 | ✓ | ✓ | ✓ | ✕ | 이미지만 |

- 이미지·혼합 게시물은 유튜브에 올라가지 않는다. 유튜브 예약을 넣지 말고, "유튜브는 영상 게시물만 올라가서 이번 게시물은 4개 SNS에 올라가요"라고 알린다. 서버도 유튜브 예약을 빼고 `warnings`로 알려준다.
- **혼합 게시물**: `content_type: "mixed"`로 보내고 `photo1`~`photo10`에 이미지(jpg)와 영상(mp4/mov)을 보여줄 순서대로 섞어 넣는다(최대 10개, 영상은 각각 4초 이상·100MB 이하). 업로드 전 확인에서 "틱톡에는 이미지 ○장만 올라가고 영상은 빠져요, 유튜브에는 올라가지 않아요"라고 꼭 알린다.
- 이미지 없이 영상 1개만 올릴 때는 `mixed`가 아니라 `video`로 올린다(5개 SNS 모두 올라감). 영상만 여러 개면 틱톡·유튜브에 올라가지 않으니, 영상 1개씩 `video`로 나눠 올릴지 묻는다.
- 조회 응답의 `content_type`은 `image` / `video` / `mixed`로 나온다.

**TikTok 설정**: 영상이고 TikTok이 연결돼 있으면 공개 범위(`PUBLIC_TO_EVERYONE` 모두 / `MUTUAL_FOLLOW_FRIENDS` 친구 / `SELF_ONLY` 나만)를 사용자에게 직접 고르게 한다. 광고·홍보 게시물이면 `commercial_content: true`와 함께 `brand_organic`(자사 브랜드) 또는 `branded_content`(대가를 받은 홍보)를 지정한다. 브랜디드 콘텐츠는 '나만' 공개가 불가하다.

## 3. 파일 준비

- **피드 이미지는 JPG만 된다.** PNG(캐러셀 스킬 결과물 등)는 JPG로 변환한다:

```python
from PIL import Image
from pathlib import Path
for png in sorted(Path("slides").glob("*.png")):
    Image.open(png).convert("RGB").save(png.with_suffix(".jpg"), "JPEG", quality=92)
```

- 이미지 비율은 4:5(1080×1350)부터 1.91:1까지, 최대 10장, 장당 10MB 이하. 순서대로 `photo1`~`photo10`.
- 영상: `photo1`에 mp4/mov 1개, 4초 이상, 100MB 이하. 썸네일은 `photo2`(선택). 영상 게시물에는 이 둘 말고 다른 파일을 붙이지 않는다.
- 혼합 게시물은 썸네일을 넣지 않는다(`photo2`가 두 번째 사진·영상이 된다).

**릴스·쇼츠 썸네일 (영상 게시물)**

`photo2`에 넣은 이미지가 인스타그램 릴스 커버와 유튜브 쇼츠 썸네일로 쓰인다.

1. 영상 게시물을 등록·예약하기 전에, 사용자가 썸네일을 이미 주지 않았으면 한 번 묻는다. 등록("업로드해줘")일 때도 묻는다.
   > 릴스와 쇼츠는 썸네일 이미지를 등록할 수 있어요. 썸네일을 함께 등록할까요?
2. "응"이면 쓸 이미지를 받는다. 이미지가 없으면 영상에서 한 장면을 골라 쓰거나(몇 초 장면인지 묻고 ffmpeg로 뽑음), 캐러셀 디자인 스킬로 새로 만들 수 있다고 안내한다. 새로 만든 이미지는 보여주고 확인받은 뒤 쓴다.
3. "아니요"이거나 답이 없으면 `photo2` 없이 진행한다. 같은 게시물에서 다시 묻지 않는다.
4. 규칙: jpg 또는 png, **세로 9:16(1080×1920)** 권장, 2MB 이하로 줄여 보낸다. 다른 비율이면 9:16으로 잘릴 수 있다고 알린다.
5. 등록 전 확인 목록과 결과 안내에 썸네일 파일 이름을 함께 보여준다.
- 혼합: `photo1`~`photo10`에 jpg와 mp4/mov를 순서대로. 이미지 규칙(JPG, 4:5~1.91:1)과 영상 규칙(4초 이상, 100MB 이하)이 각각 적용된다.

## 4. 등록과 예약 구분

### "업로드해줘" → 등록

`scheduled_at`과 `schedule`을 넣지 않고 보낸다. SNS에 바로 공개되지 않으므로, 사용자의 "업로드해줘"를 그대로 승인으로 보고 바로 등록한다. 단, 이 대화에서 처음 올릴 때는 '1. 계정 확인'의 연동 계정 안내를 먼저 하고 확인받는다. 등록이 끝나면 이렇게 안내한다.
> XLINK에 등록했어요(게시물 번호 ○○). XLINK에서 내용을 확인하고 **업로드 버튼**을 누르면 연결된 SNS에 게시돼요.
> 업로드할 때 연동된 모든 채널에 등록됩니다. 제외할 채널이 있으면 다음 예약 때 미리 말해주세요.

### "예약 업로드해줘" → 예약

예약은 정한 시각에 자동으로 공개 게시되므로 **날짜·시·분이 모두 정해져야** 한다.

1. 사용자가 시각을 말하지 않았거나 일부만 말했으면(예: "내일 예약해줘", "오후에") 추측하지 말고 이렇게 묻는다.
   > 예약 업로드는 정한 시각에 자동으로 게시돼요. 업로드할 **날짜와 시간(시·분)**을 알려 주세요. 예: 12월 12일 오후 12시 30분
2. "내일 낮 12시"처럼 상대적인 말은 오늘 날짜(한국 시간) 기준으로 바꾼다. 분을 말하지 않았으면 `00`분, 초는 항상 `00`초로 넣는다. 오전/오후가 애매하면("7시") 물어본다.
3. 시각이 지금부터 5분 이내이거나 지나간 시각이면 다시 묻는다. `/me`의 `reserve_used`가 `reserve_limit`에 다 찼으면, 예약 대신 등록만 할지 묻는다.
4. 보내기 전에 아래를 한 번에 보여주고 **사용자의 명시적인 승인**("좋아", "예약해줘" 등)을 받는다.
   - 연동 계정: XLINK 주소, 인스타그램 사용자명, 페이스북 페이지명
   - 예약 시각: `2026년 12월 12일(토) 오후 12:30` 형태로, 채널별로 다르면 채널별로
   - 파일 목록(순서대로)과 캡션 전문, 채널별로 다른 캡션이 있으면 그 내용
   - TikTok 공개 범위, 광고 표시 여부
   - 영상이면 썸네일(`photo2`) 파일 이름, 없으면 "썸네일 없음"

승인 후 내용이나 시각을 바꿨다면 다시 승인을 받는다. 사용자가 망설이면 예약 대신 등록(XLINK에서 직접 확인 후 업로드)을 제안한다.

**채널 안내**: 사용자가 뺄 채널을 말하지 않았으면 연동된 모든 채널에 예약한다(빼는 채널은 `schedule`에 `"now"`). 승인을 받을 때와 예약이 끝났을 때 이렇게 함께 알린다.
> 업로드할 때 연동된 모든 채널에 등록됩니다. 제외할 채널이 있으면 다음 예약 때 미리 말해주세요.

이미 예약한 뒤 특정 채널을 빼 달라고 하면 6번 '예약 빼기'를 쓴다.

## 5. 등록

JSON은 Python으로 파일에 쓴다 (따옴표·줄바꿈·이모지가 깨지지 않게):

```python
import json
from pathlib import Path
post = {"title": "...", "content": "...", "content_type": "image", "scheduled_at": "2026-12-12T11:30:00+09:00"}
Path("post.json").write_text(json.dumps(post, ensure_ascii=False), encoding="utf-8")
```

`Idempotency-Key`는 게시물마다 하나 만들고(예: `winter-menu-20261210-1`), 같은 게시물을 다시 보낼 때는 같은 값을 쓴다. 그러면 네트워크 오류로 재시도해도 두 번 올라가지 않는다.

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -H "Idempotency-Key: winter-menu-20261210-1" \
     -F "data=<post.json" \
     -F photo1=@slides/slide_01.jpg -F photo2=@slides/slide_02.jpg \
     https://xlink.kr/api/v1/posts
```

응답의 `warnings`가 있으면 사용자에게 그대로 알린다.

## 6. 결과 확인

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/posts/<post_id>
```

`upload_state`가 `waiting`이면, 등록만 한 게시물은 사용자가 XLINK에서 업로드 버튼을 누르기를 기다리는 중이고, 예약한 게시물은 예약 시각을 기다리는 중이다. 반복해서 조회하지 말고 상태와 예약 시각만 알린다. **예약한 채널이 모두 올라가야** `uploaded`가 된다. 한 채널이라도 대기·업로드 중·오류면 `waiting`이다.

`channels`에 예약했거나 이미 올라간 채널만 채널별로 나온다. 채널마다 `state`(`uploaded` 업로드 완료 / `scheduled` 예약 대기 / `uploading` 업로드 중 / `error` 오류 / `deleted` 삭제됨), `label`, `scheduled_at`, `link`가 있다. `progress`는 `{"uploaded": 2, "total": 3, "error": 1}`처럼 완료 수를 알려준다. 오류 채널이 있으면 아래 '실패한 채널만 다시 예약'으로 그 채널만 다시 예약할 수 있다고 안내한다.

**실패한 채널만 다시 예약** ("틱톡만 10분 후 다시 올려줘", "실패한 것만 내일 9시에 다시 예약해줘"):

여러 채널에 예약했는데 일부만 실패했을 때, 실패한 채널만 예약을 다시 걸고(`Y`) 시각을 새로 정한다. **이미 업로드가 완료된 채널은 다시 예약되지 않는다.**

1. 어느 게시물인지 정한다. "방금 그거"처럼 말하면 예약 내역(`GET /posts?status=waiting`)에서 오류가 있는 최근 게시물을 찾아 제목으로 확인받는다.
2. `GET /posts/<post_id>`로 채널별 상태를 보여준다. 예: 인스타 ✅ 완료 / 페이스북 ✅ 완료 / 유튜브 ✅ 완료 / 틱톡 ⚠️ 오류
3. 다시 올릴 시각을 정한다. "10분 후"처럼 상대적인 말은 지금(한국 시간) 기준으로 계산하고 초는 `00`. 지금부터 5분 이후여야 한다. 시각을 말하지 않았으면 묻는다.
4. 보내기 전에 이렇게 확인받는다.
   > 틱톡만 **12월 23일(수) 오전 8:10**에 다시 예약할게요. 인스타·페이스북·유튜브는 이미 업로드가 완료되어 다시 예약되지 않습니다. 진행할까요?
5. 승인 후 보낸다.

```bash
# 채널 지정: {"channels": ["tiktok"], "scheduled_at": "2026-12-23T08:10:00+09:00"}
# 채널별 다른 시각: {"schedule": {"tiktok": "2026-12-23T08:10:00+09:00", "youtube": "2026-12-23T09:00:00+09:00"}}
# 실패·멈춘 채널 전부: {"channels": "failed", "scheduled_at": "..."}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<reschedule.json" https://xlink.kr/api/v1/posts/<post_id>/reschedule
```

- 응답 `rescheduled`(다시 예약한 채널과 시각)와 `skipped`(완료·삭제·업로드 중이라 건너뛴 채널과 이유)를 그대로 알린다. 완료된 채널을 지정했으면 "이미 업로드가 완료되어 다시 예약하지 않았어요"라고 말한다.
- 422 `nothing_to_reschedule`면 다시 예약할 채널이 없다는 뜻이다(모두 완료 등). `skipped`를 보여주고 멈춘다.
- `skipped`의 `uploading`은 지금 올라가는 중이라는 뜻이다. 30분 뒤에도 그대로면 다시 시도하라고 안내한다.
- 같은 게시물을 다시 예약하는 것이라 새 게시물 등록 한도에는 들어가지 않는다. 무료 회원은 예약 대기 한도(`reserve_limit`)가 다 찼으면 422가 온다.
- 연동이 끊겨 실패한 것일 수 있으니, 같은 채널이 또 실패하면 XLINK에서 그 SNS 연동을 확인하라고 안내한다.

**예약 빼기** ("예약한 거 틱톡만 빼줘", "틱톡은 내가 직접 올릴게", "예약 전부 풀어줘"):

아직 올라가지 않은 채널의 예약을 `Y`에서 `N`으로 바꾸고 예약 날짜를 지운다. 게시물은 그대로 남고, 그 채널은 자동으로 올라가지 않는다. 관리자가 XLINK에서 내용을 확인하고 **업로드 버튼**을 눌러 직접 올린다.

1. 게시물 번호를 모르면 '예약 내역 보기'로 찾아 고르게 한다.
2. 뺄 채널과 지금 예약 시각을 보여주고 확인받는다. 사용자가 채널을 콕 집어 말했으면 그 말을 승인으로 보고 바로 보낸다. "전부"처럼 범위가 넓으면 먼저 대상 채널을 보여주고 확인받는다.

```json
{"cancel": ["tiktok"]}
{"cancel": "all"}
```

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" \
     -F "data=<cancel.json" https://xlink.kr/api/v1/posts/<post_id>/reschedule
```

- 응답 `cancelled`(예약을 뺀 채널과 원래 시각)와 `skipped`를 알린다. `skipped` 이유: `uploaded` 이미 올라감, `uploading` 올라가는 중, `too_late` 예약 시각이 1분 안으로 다가옴(또는 지남), `not_reserved` 원래 예약이 없음, `deleted` 삭제됨.
- 422 `nothing_to_cancel`면 뺄 채널이 없다. `skipped`를 보여주고 멈춘다.
- 끝나면 이렇게 알린다.
  > 틱톡 예약을 뺐어요. 틱톡은 자동으로 올라가지 않으니 XLINK에서 내용을 확인하고 **업로드 버튼**을 눌러 주세요. 다른 채널은 예약 시각에 그대로 올라가요.
  > 다음부터는 업로드할 때 연동된 모든 채널에 등록되니, 제외할 채널이 있으면 예약할 때 미리 말해주세요.
- 뺀 채널을 다시 예약하려면 위 '실패한 채널만 다시 예약'에서 `channels: ["tiktok"]`과 `scheduled_at`을 보낸다.

**예약 내역 보기** ("예약 내역 보여줘", "예약 확인해줘"):

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" "https://xlink.kr/api/v1/posts?status=waiting&limit=20"
```

- `status`: `waiting`(예약 대기·업로드 중·오류) / `uploaded`(대상 채널 모두 완료) / `all`(기본값). `page`, `limit`(최대 50)로 나눠 본다.
- 예약이 걸려 있는 게시물과 한 채널이라도 업로드된 게시물이 최신순으로 나온다(관리자 화면 등록 포함). 업로드가 끝난 채널은 서버가 예약 시각을 지우므로 `scheduled_at`이 비어 있다. 응답의 `reserve_used`는 지금 대기 중인 예약 수다.
- 게시물마다 제목, 진행(2/3), 채널별 상태를 표로 보여준다. 예:

| 게시물 | 인스타 | 페이스북 | 틱톡 |
|---|---|---|---|
| 겨울 신메뉴 (2/3) | ✅ 완료 | ✅ 완료 | ⚠️ 오류 |
| 내일 이벤트 (0/2) | ⏰ 12-15 09:00 | | ⏰ 12-15 09:00 |

**무료 회원 예약 한도**: 업로드를 기다리는 예약은 최대 `reserve_limit`개다(날짜와 상관없이 대기 중인 개수). 예약한 채널이 모두 올라가야 한 자리가 비고, 오류가 난 채널이 있으면 그 예약은 계속 대기로 센다(예약 시각 3일이 지나면 세지 않음).

**예약 게시물 수정** ("예약한 거 본문 바꿔줘", "첫 댓글 태그 바꿔줘", "이미지 3번째 거 바꿔줘", "영상 다시 올려줘", "썸네일 바꿔줘"):

아직 어느 SNS에도 올라가지 않은 게시물(예약 대기, 등록만 한 것, 오류)은 이미지·영상, 본문, 첫 댓글을 고칠 수 있다. **예약 시각은 그대로**다.

1. 어느 게시물인지 정한다. "방금 예약한 거"처럼 말하면 예약 내역(`GET /posts?status=waiting`)에서 찾아 제목과 예약 시각으로 확인받는다.
2. `GET /posts/<post_id>`로 지금 상태를 본다.
   - 모든 채널이 `uploaded`(완료)나 `uploading`(올라가는 중)이면 **수정할 수 없다.** "이미 올라간 게시물은 각 SNS에서 직접 고쳐야 해요"라고 알리고 멈춘다.
   - 일부 채널만 올라갔으면 아래 '일부 채널만 올라갔을 때'대로 **아직 안 올라간 채널의 글만** 고친다.
3. 바꿀 것만 정리한다. 보낸 칸만 바뀌고 나머지는 그대로다.

| 바꿀 것 | 보내는 값 |
|---|---|
| 인스타그램 본문 | `content` (2,200자, 비울 수 없음) |
| 채널별 본문 | `content_fb` `content_th` `content_yt` `content_tt` |
| 첫 댓글(인스타 자동댓글) | `reply`. 2번 '인스타그램 해시태그 나누기' 규칙대로 본문 5개, 나머지는 댓글 |
| 페이스북 첫 댓글 / 유튜브 태그 | `reply_facebook` / `reply_youtube` |
| 제목 | `title`, `title_youtube`(3번 유튜브 제목 규칙), `title_tiktok` |
| 이미지·영상 | `photo1`~`photo10` 파일 |

4. 파일 규칙:
   - 파일을 보내면 **이미지·영상 전체가 보낸 파일로 바뀐다.** 한 장만 바꿀 때도 나머지 이미지를 순서대로 모두 다시 보낸다. 지금 파일은 `GET /posts/<post_id>`의 `files` 주소에서 받는다.
   - 영상 게시물: `photo1`(영상)을 보내면 영상과 썸네일이 함께 바뀐다(썸네일도 다시 보낼 때만 `photo2`). **`photo2`만 보내면 썸네일만** 바뀐다.
   - 3번 '파일 준비' 규칙(JPG, 비율, 용량)을 그대로 따른다.
   - 이미지 게시물을 영상으로(또는 그 반대로) 바꿀 수는 없다. 그럴 때는 새로 등록하고 예전 예약은 XLINK에서 지우라고 안내한다.
5. 보내기 전에 바뀌는 것만 **전·후**로 보여주고 승인받는다. 예:
   > 「겨울 신메뉴」(12월 15일 오전 9:00 예약)를 이렇게 고칠게요.
   > - 첫 댓글: `#카페 #신메뉴` → `#카페 #신메뉴 #겨울한정`
   > - 이미지: 3장 → 4장 (3번째 교체, 4번째 추가)
   > 예약 시각은 그대로예요. 진행할까요?
6. 승인 후 보낸다.

```bash
# 글만: {"content": "새 본문", "reply": "#태그6 #태그7"}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<modify.json" https://xlink.kr/api/v1/posts/<post_id>
# 이미지 교체(글은 그대로면 data 생략 가능)
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F photo1=@slide_01.jpg -F photo2=@slide_02.jpg -F photo3=@slide_03_new.jpg https://xlink.kr/api/v1/posts/<post_id>
```

- 응답의 `changed`(바뀐 항목)와 `warnings`를 알린다. 예약 시각을 바꾸려면 위 '실패한 채널만 다시 예약'의 `/reschedule`을 쓴다(이 요청에 `scheduled_at`을 넣으면 422).
- 409 `too_late`: 예약 시각이 1분 안으로 다가왔다. 먼저 `/reschedule`로 시각을 늦출지 묻는다.
- 409 `already_uploaded`: 모든 채널이 이미 올라갔거나 그 사이 업로드가 시작됐다. 상태를 다시 보여준다.

**일부 채널만 올라갔을 때** ("인스타는 올라갔는데 페이스북이랑 스레드 글만 바꿔줘"):

아직 안 올라간 채널의 칸만 바뀐다. 이미지·영상과 `title`은 모든 채널이 같이 쓰므로 바꿀 수 없다(보내면 422).

| 채널 | 보낼 수 있는 칸 |
|---|---|
| 인스타그램 | `content`, `reply` |
| 페이스북 | `content_fb`, `reply_facebook` |
| 스레드 | `content_th` |
| 유튜브 | `content_yt`, `title_youtube`, `reply_youtube` |
| 틱톡 | `content_tt`, `title_tiktok` |

- 페이스북·스레드 칸이 비어 있으면 인스타 캡션(`content`)이 대신 쓰인다. 인스타가 올라갔으면 `content`는 바꿀 수 없으니, 페이스북·스레드 글은 `content_fb`, `content_th`에 **새 글 전체**를 넣는다. 스레드는 500바이트(한글 약 160자) 이하로 쓴다.
- 올라간 채널의 칸을 보내면 바뀌지 않고 응답 `skipped`에 이유(`uploaded` / `uploading`)가 온다. 그대로 알리고, 올라간 글은 그 SNS에서 직접 고치라고 안내한다.
- 바꾸는 채널의 예약 시각이 1분 안이면 409 `too_late`다.
- 보내기 전에 채널별로 바뀌는 글을 전·후로 보여주고 승인받는다. 예:
  > 인스타그램은 이미 올라가서 고칠 수 없어요(인스타그램에서 직접 고쳐 주세요). 아래 두 채널만 바꿀게요. 이미지·영상과 예약 시각은 그대로예요.
  > - 페이스북: (지금 글) → (새 글)
  > - 스레드: (지금 글) → (새 글)
  > 진행할까요?

```bash
# {"content_fb": "페이스북 새 글", "content_th": "스레드 새 글"}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" \
     -F "data=<modify.json" https://xlink.kr/api/v1/posts/<post_id>
```
- 422 `nothing_to_change`: 바꿀 내용이 없다.

## 7. DM 자동발송 키워드 예약

XLINK에 등록한 게시물(`post_id`)에 "특정 댓글이 달리면 자동으로 DM을 보내는" 설정을 추가한다. **인스타그램과 페이스북** 둘 다 된다. 사용자가 요청했을 때만 한다. 게시물을 올린 직후라면 끝나면 보고에 "이 게시물에 댓글 키워드 DM도 설정할 수 있어요"라고 한 줄 알려준다. 업로드 전·후 게시물 모두 설정할 수 있다.

**동작 방식** (처음 설정할 때, 그리고 등록 전 확인할 때 사용자에게 이렇게 알려준다)
> 게시물에 키워드 댓글이 달리면, **그 댓글 하나에 대해 답글과 DM이 한 번씩만** 발송돼요. 같은 댓글에 여러 번 보내지는 않아요.
> 이 기능은 Meta(인스타그램·페이스북)가 **공식 API로 제공하는 기능**이에요.

**채널 고르기**
- 사용자가 "페이스북 DM", "페북에도"라고 하면 `channel: "facebook"`, 말이 없으면 인스타그램(`channel` 생략)이다.
- "인스타랑 페북 둘 다"라고 하면 같은 내용으로 두 번 등록한다(인스타 한 번, 페이스북 한 번). 확인도 한 번에 받는다.
- 페이스북은 팔로워 여부를 확인할 수 없어서 **발신 대상은 항상 '모두 전송'**이다. 페이스북만 설정할 때는 발신 대상을 묻지 않고, 사용자가 팔로워만 보내 달라고 하면 "페이스북은 팔로워 여부를 확인할 수 없어서 모두에게 보내져요"라고 알려준다.
- 그 밖의 항목(키워드, 매칭 방식, DM 타입, 내용, 버튼, 답글, 링크 개수)은 인스타그램과 같다.

### 1) 등록 가능 여부 먼저 확인

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" "https://xlink.kr/api/v1/posts/<post_id>/dm-keywords"
# 페이스북: "https://xlink.kr/api/v1/posts/<post_id>/dm-keywords?channel=facebook"
```

- `permissions.channel_ok`가 `false`면 `channel_message`를 그대로 알리고 멈춘다. (인스타그램·페이스북 인증이 만료됐거나 연결이 안 돼 있으면 키워드를 등록할 수 없다. XLINK에서 다시 연결하라고 안내)
- 404 `content_not_found`면 이 게시물이 그 채널(예: 페이스북)에 등록되는 게시물이 아닐 수 있다. 사용자에게 알리고 XLINK에서 확인하라고 한다.
- `permissions.max_links`를 기억한다. 프리미엄 또는 프로필 링크 인증 회원은 3, 아니면 1이다.
- 404면 이 사이트에 그 게시물이 없는 것이다. post_id를 다시 확인한다.

### 2) 사용자에게 고르게 할 것 (모르는 것만 한 번에 묻는다)

| 항목 | 선택지 | 기본값 |
|---|---|---|
| 키워드 | 댓글에 어떤 말이 달리면 DM을 보낼지 (예: 정보, 가격) | 없음(꼭 물음) |
| 매칭 방식 `match_type` | `0` 댓글이 키워드와 **정확히 같을 때** / `1` 댓글 **문장 안에 키워드가 들어 있을 때** / `2` **모든 댓글** | 사용자가 말하지 않으면 물음 |
| DM 타입 `dm_type` | `text` 텍스트 / `image` 이미지(1~9장) / `carousel` 캐러셀(메인 이미지 + 타이틀 + 내용 + 버튼) | `text` |
| DM 발신 대상 `send_type` | `all` 모두 전송 / `follow` 팔로워에게만 / `follow_send` 팔로우별 전송(비팔로워는 'XLINK 비팔로워 관리'에 설정된 DM). **페이스북은 `all`만** | `all` |
| DM 내용 `content` | 텍스트·캐러셀은 필수, 1000자 이하 (900자 이하 권장) | 사용자가 없으면 게시물 내용으로 초안 |
| 버튼(링크) `buttons` | `[{name, link}]`. link가 `http`로 시작하면 링크, 아니면 그 말을 DM 키워드로 보냄. **`max_links`개까지만** | 없음 |
| 댓글 자동 답글 `reply` | 댓글에 달 답글 문장(여러 개면 랜덤) | 아래 참고 |

- 이미 번호를 알고 있는 사용자가 아니면 코드값(0/1/2, all 등) 대신 말로 물어본다.
- 사용자가 링크를 `max_links`보다 많이 주면 "현재 회원은 링크 1개만 넣을 수 있어요. 프로필 링크 인증 또는 프리미엄이면 3개까지 돼요"라고 알리고 어느 것을 남길지 묻는다.
- **댓글 자동 답글**: 사용자가 문장을 주면 그대로 쓴다. 주지 않았으면 게시물과 키워드에 맞는 짧은 답글 2~3개를 **추천해서 보여주고** 쓸지 확인한다(예: "DM 보내드렸어요! 📩", "DM함을 확인해 주세요 😊"). 사용자가 답글을 원하지 않으면 `reply.use = false`.
- 이미지·캐러셀 DM의 이미지는 사용자가 준 것 또는 이번에 만든 카드뉴스 중에서 고른다(JPG 권장, 8MB 이하).

### 3) 보내기 전 확인

DM은 고객에게 자동으로 나가므로, 보내기 전에 아래를 한 번에 보여주고 승인("좋아", "등록해줘")을 받는다.
- 키워드와 매칭 방식(말로), DM 타입, 발신 대상
- DM 내용 전문, 버튼 이름과 링크, 이미지 파일
- 댓글 자동 답글 문장 (또는 사용 안 함)
- 채널(인스타그램/페이스북)과 연동 계정(인스타그램 @사용자명, 페이스북 페이지명)
- 동작 방식 한 줄: 댓글 하나당 답글·DM 한 번씩, Meta 공식 API 기능

### 4) 등록

JSON은 Python으로 파일에 쓴다.

```python
import json
from pathlib import Path
dm = {
    # "channel": "facebook",   # 페이스북 DM일 때만
    "match_type": 1,
    "keywords": ["정보", "가격"],
    "dm_type": "text",
    "send_type": "all",
    "content": "안녕하세요! 요청하신 정보 보내드려요 🙌",
    "buttons": [{"name": "상세페이지", "link": "https://xlink.kr"}],
    "reply": {"use": True, "texts": ["DM 보내드렸어요! 📩"]},
}
Path("dm.json").write_text(json.dumps(dm, ensure_ascii=False), encoding="utf-8")
```

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<dm.json" \
     https://xlink.kr/api/v1/posts/<post_id>/dm-keywords
# 캐러셀: -F photo_main=@main.jpg   /   이미지 DM: -F photo1=@a.jpg -F photo2=@b.jpg ...
```

같은 요청을 두 번 보내면 키워드가 두 번 등록되므로, 실패했을 때만 원인을 고친 뒤 다시 보낸다. 5xx나 연결 오류면 다시 보내기 전에 GET으로 이미 등록됐는지 확인한다.

### 5) 결과 알리기

`keyword_id`, 채널, 키워드와 매칭 방식(`match_type_label`), DM 타입, 발신 대상, 버튼 수, 답글 수를 3~4줄로 알리고, `admin_url`(XLINK DM 설정 화면)을 주어 직접 확인·수정할 수 있게 한다. `warnings`가 있으면 그대로 알린다. 422 `validation_failed`면 `fields`의 이유를 사용자에게 말로 설명하고 고칠 값을 묻는다.

## 8. 이미 올라간 SNS 게시물 불러와 DM 설정

사용자가 인스타그램·페이스북 **게시물 주소**를 주고 DM 설정을 요청하면(예: "https://www.instagram.com/p/Dgx8CjLktLm/ 이 게시물 엑스링크에 DM설정해줘"), 그 게시물을 XLINK에 불러온 뒤 '7. DM 자동발송 키워드 예약'과 같은 방법으로 설정한다. 스레드는 DM 기능이 없어 지원하지 않는다고 알려준다.

### 1) 불러오기

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -H "Content-Type: application/json" \
     -d '{"url": "https://www.instagram.com/p/Dgx8CjLktLm/?img_index=1"}' \
     https://xlink.kr/api/v1/feeds/import
```

- 주소로 채널(인스타그램/페이스북)을 자동으로 정한다. 주소에 작은따옴표가 있으면 Python으로 JSON 파일을 만들어 `-d @feed.json`으로 보낸다.
- XLINK에 이미 저장된 게시물이면 그대로 돌려준다(`saved: false`). 없으면 연동된 계정의 최근 게시물에서 찾아 저장한다(`saved: true`). 몇 번 보내도 같은 게시물이 두 번 저장되지 않는다.
- 응답의 `content_uid`, `caption`, `posted_at`으로 어떤 게시물인지 사용자에게 한 줄로 보여준다. (예: "12월 1일 게시물 '○○○…'을 XLINK에 불러왔어요")
- 회원 등급별로 찾는 범위가 다르다. 응답의 `tier_label`, `search_limit`을 참고한다.

  | 등급 | 불러와 DM 설정할 수 있는 범위 |
  |---|---|
  | 일반 | 최근 게시물 **20개** |
  | 프로필 링크 인증 | 최근 게시물 **40개** |
  | 프리미엄 | 최근 게시물 **200개** |

- 404 `feed_not_found`면 응답의 `message`를 그대로 알려준다. 범위 밖의 오래된 게시물이거나 연동된 계정의 게시물이 아닐 수 있다.
- 422 `instagram_expired`/`facebook_expired`/`..._not_connected`면 XLINK에서 연동을 갱신·연결하라고 안내하고 멈춘다. 502 `sns_api_error`면 메시지를 알리고, 토큰 만료라면 연동 갱신을 안내한다.
- 페이스북 짧은 공유 주소(`facebook.com/share/…`)로 실패하면, 게시물을 열어 주소창의 전체 주소를 달라고 한다.

### 2) DM 설정

불러온 게시물은 `post_id`가 아니라 `content_uid`로 설정한다. 나머지(확인할 항목, 동작 방식 안내, 보내기 전 승인, 결과 알리기)는 '7. DM 자동발송 키워드 예약'과 똑같다.

```bash
# 등록 가능 여부
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" "https://xlink.kr/api/v1/contents/<content_uid>/dm-keywords"
# 페이스북: ".../contents/<content_uid>/dm-keywords?channel=facebook"

# 등록 (dm.json 형식은 7번과 같음. 페이스북이면 "channel": "facebook" 포함)
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<dm.json" \
     https://xlink.kr/api/v1/contents/<content_uid>/dm-keywords
```

## 9. 프로필 링크: 프로필 추가·수정·숨김

프로필은 방문자가 내 XLINK 사이트(프로필 링크)에 들어왔을 때 **처음 보이는 화면**이다. 여러 형태(스타일)로 만들 수 있고, 노출 중인 프로필이 여러 개면 방문할 때마다 그중 하나가 무작위로 보인다는 점을 처음 다룰 때 알려준다.

### 1) 목록 먼저 보여주기

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/profiles
```

- 수정하려는데 사용자가 번호(uid)를 말하지 않았으면, 목록을 `uid · 노출/숨김 · 스타일 · 알림글 앞부분` 형태로 보여주고 어느 프로필을 고칠지 고르게 한다. 이미지가 있으면 `images`의 주소도 함께 보여준다.
- `profile_enabled`가 `false`면 사이트에서 프로필 사용이 꺼져 있다고 알려준다(관리자 화면에서 켤 수 있음).
- `available_styles`에 있는 스타일만 쓸 수 있다(사이트 레이아웃에 따라 다름).

### 2) 스타일

| 스타일 | 형태 | 필요한 이미지 |
|---|---|---|
| 1 | 배경 이미지 + 프로필 이미지 + 소개 | 배경, 프로필 |
| 2 | 프로필 이미지 + 소개 (배경 없음) | 프로필 |
| 3 | 배경 이미지 + 소개 (프로필 이미지 없음) | 배경 |
| 4 | 소개만 (이미지 없음) | 없음 |
| 5 | 왼쪽 프로필 이미지 + 오른쪽 소개 (배경 없음) | 프로필 |

사용자가 스타일을 정하지 않았으면 가진 이미지에 맞는 스타일을 추천한다. 이미지는 사용자가 준 파일(jpg·png·gif, 5MB 이하)을 쓰고, 없으면 만들어 줄지 묻는다.

### 3) 보내기 전 확인

프로필은 방문자에게 바로 보이므로, 보내기 전에 아래를 보여주고 승인("좋아", "바꿔줘")을 받는다.
- 추가: 스타일, 알림글 전문, 넣을 이미지, 노출 여부
- 수정: 바뀌는 항목만 **지금 → 바꿀 값**으로 (예: 알림글, 스타일 1 → 2, 노출 → 숨김, 배경 이미지 삭제)

### 4) 보내기

```bash
# 추가
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<profile.json" -F background_image=@bg.jpg -F profile_image=@me.jpg \
     https://xlink.kr/api/v1/profiles
# 수정·숨김 (바꿀 값만)
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<profile.json" \
     https://xlink.kr/api/v1/profiles/<uid>
```

`profile.json` 예 (Python으로 쓴다):
- 추가: `{"message": "안녕하세요! …", "style": 1, "display": "show"}`
- 수정: `{"message": "새 알림글", "style": 2}` / 숨김: `{"display": "hide"}` / 다시 노출: `{"display": "show"}` / 이미지 지우기: `{"remove_images": ["background"]}` (`background`, `pc_background`, `profile`)
- 파일 필드: `background_image`(배경), `profile_image`(프로필), `pc_background_image`(PC 배경, 일부 레이아웃만)

`warnings`가 있으면 그대로 알린다(예: 스타일에 필요한 이미지가 없음). 결과로 바뀐 프로필 내용과 이미지 주소를 보여준다.

### 5) 너무 자주 바꿀 수 없음

등록·수정 후 일정 시간(기본 60초) 안에는 다시 바꿀 수 없다(429 `cooldown`, `retry_after` 초). 여러 프로필을 연달아 바꿔야 하면 처음에 "한 번 바꾼 뒤 1분쯤 기다렸다가 다음 것을 바꿔요"라고 알려주고, 429가 나오면 남은 시간을 알린다. 같은 요청을 짧은 간격으로 반복해서 보내지 않는다.

## 10. SEO 설정 (검색·공유 정보)

검색 등록이나 링크 공유 때 보이는 정보다.

```bash
# 지금 설정 보기
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/seo
# 바꾸기 (바꿀 값만)
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<seo.json" -F share_image=@share.jpg \
     https://xlink.kr/api/v1/seo
```

| 항목 | 필드 | 안내 |
|---|---|---|
| SEO 제목 | `seo_title` | 30자 안팎 권장 (40자 넘으면 잘릴 수 있음) |
| SEO 설명 | `seo_description` | 80~120자 권장 (150자 넘으면 잘릴 수 있음) |
| SEO 키워드 | `seo_keywords` | 배열 또는 쉼표 문자열 |
| 대표 이미지 | 파일 `share_image` | URL 공유 때 보이는 이미지, 1200×630 권장 |

- 먼저 지금 설정을 보여주고, 사용자가 원하면 사이트 성격에 맞는 제목·설명·키워드를 추천한다.
- 보내기 전에 **지금 → 바꿀 값**을 보여주고 승인을 받는다.
- 바꾼 뒤 카카오톡·페이스북 공유 미리보기는 캐시 때문에 바로 안 바뀔 수 있으니, 공유 디버거에서 새로고침하라고 한 줄 알려준다.
- 프로필과 마찬가지로 바꾼 뒤 일정 시간 안에는 다시 바꿀 수 없다(429 `cooldown`).

## 11. 프로필 링크: SNS 링크 버튼 추가·수정·삭제

프로필 링크 화면에 보이는 SNS 링크 버튼(인스타그램, 유튜브, 카카오, 전화, 메일 등)이다. PC에서는 화면 오른쪽 가운데에 고정되고, 모바일에서는 오른쪽 아래 공유 아이콘을 누르면 보인다. 버튼 이미지는 올리지 않고 **XLINK 아이콘 목록에서 고른다.**

### 1) 목록 먼저 보여주기

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/snslinks
```

- 목록을 `순서 · uid · 노출/숨김 · 버튼 이름 · 링크 주소 · 아이콘` 형태로 보여준다. 수정·삭제할 때 사용자가 uid를 말하지 않았으면 목록에서 고르게 한다.
- `snslink_enabled`가 `false`면 SNS 링크 기능이 꺼져 있어 방문자에게 보이지 않는다고 알린다(관리자 화면 [디자인 > SNS링크]의 스위치로 켬).

### 2) 아이콘 고르기

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/snslinks/icons
```

- 그룹: SNS 아이콘(컬러), SNS 아이콘(흑백), 사이트 아이콘, 쇼핑몰 아이콘, 기타 아이콘. 각 아이콘에 `icon`(파일 이름), `name`, `url`이 있다.
- 사용자가 아이콘을 정하지 않았으면 링크 주소에 맞는 아이콘을 추천한다(예: instagram.com → `ic_instargram2.png`, youtube.com → `ic_youtube3.png`, `tel:` → `ic_tel_black.png`, `mailto:` → `ic_mail_fill.svg`, 내 XLINK → `ic_xlink_ci.png`). 같은 사이트 아이콘이 여러 개면 컬러/흑백 중 무엇이 좋은지 물어도 된다.
- 목록에 없는 아이콘은 쓸 수 없다(422). 몇몇 흑백 아이콘은 서버 DB 칸 길이 때문에 거절될 수 있으니, 그러면 같은 사이트의 다른 아이콘을 추천한다.

### 3) 링크 주소 규칙

- 웹 주소는 `https://`를 포함한 주소 전체. 사용자가 `instagram.com/abc`처럼 말하면 `https://`를 붙인다.
- 전화는 `tel:01012345678`, 문자는 `sms:01012345678`, 메일은 `mailto:help@example.com`.
- 인스타그램·유튜브 등 계정 주소는 사용자가 준 아이디로 만든다(`https://www.instagram.com/아이디`). 아이디를 모르면 지어내지 말고 묻는다. 연동 계정 안내(`/connection`)의 인스타그램 사용자명을 쓸지 물어볼 수 있다.

### 4) 보내기 전 확인

SNS 링크는 방문자에게 바로 보이므로 보내기 전에 보여주고 승인을 받는다.
- 추가: 버튼마다 `이름 · 링크 주소 · 아이콘 · 노출 여부`
- 수정: 바뀌는 항목만 **지금 → 바꿀 값**
- 삭제: 지울 버튼(이름·주소)과 **"삭제하면 되돌릴 수 없어요"**를 알리고 명시적인 승인을 받는다. 다시 쓸 수도 있으면 삭제 대신 숨김을 제안한다.

### 5) 보내기

`snslink.json`은 Python으로 쓴다.

```bash
# 추가 (하나)  {"title": "인스타그램", "link_url": "https://www.instagram.com/xlink_kr", "icon": "ic_instargram2.png"}
# 추가 (여러 개, 한 번에 10개까지)  {"links": [{...}, {...}]}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<snslink.json" https://xlink.kr/api/v1/snslinks
# 수정·숨김 (바꿀 값만)  {"title": "새 이름"} / {"link_url": "https://…"} / {"icon": "ic_youtube3.png"} / {"display": "hide"} / {"display": "show"}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<snslink.json" https://xlink.kr/api/v1/snslinks/<uid>
# 삭제 (승인 받은 뒤에만). 서버가 DELETE 방식을 막으므로 POST …/delete 를 쓴다
curl -sS -X POST -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     https://xlink.kr/api/v1/snslinks/<uid>/delete
# 순서 바꾸기: 원하는 순서대로 uid. 빠진 버튼은 원래 순서대로 뒤에 붙는다  {"uids": [957, 954, 955]}
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" \
     -F "data=<order.json" https://xlink.kr/api/v1/snslinks/order
```

- 여러 개를 추가할 때는 `links` 배열로 **한 번에** 보낸다(따로 보내면 대기 시간에 걸린다). 하나라도 틀리면 아무것도 저장되지 않는다.
- `warnings`가 있으면 그대로 알린다. 결과로 바뀐 목록(순서·이름·주소·아이콘)을 보여준다.
- 프로필과 같이 바꾼 뒤 일정 시간(기본 60초) 안에는 다시 바꿀 수 없다(429 `cooldown`).

## 12. 프로필 링크: 블록 그룹과 블록 안 항목

프로필 링크 화면은 탭(홈 등) 안에 **블록(그룹)**이 위에서 아래로 쌓인 구조다. 블록마다 종류가 있고, 종류에 따라 안에 링크·배너·상품·영상·일정을 넣는다.

### 1) 지금 구성 먼저 보기

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" "https://xlink.kr/api/v1/blocks"
# 블록 하나와 안의 항목
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS" https://xlink.kr/api/v1/blocks/<uid>
```

- 탭별로 `순서 · uid · 종류 · 제목 · 노출/숨김 · 항목 수`를 보여준다. 고칠 블록·항목을 사용자가 uid로 말하지 않았으면 목록에서 고르게 한다.
- `managed_by_api: false`인 블록(문서·스토리 등)은 관리자 화면에서 관리하라고 안내한다.

### 2) 추가할 수 있는 블록 (이것만 안내한다)

| 블록 | `type` | 안에 넣는 것 |
|---|---|---|
| 텍스트링크 | `banner_txt` | 이름 + 링크 버튼 (새창·내부·링크/계좌 복사·비즈니스문의), 아이콘 또는 이미지 |
| 슬라이드 배너 | `banner_slide` | 배너 이미지 (PC·모바일 둘 다 필수), 링크, 노출 기간 |
| 리스트 배너 | `banner_list` | 슬라이드와 같음 |
| 상품링크(쿠팡/네이버등) | `banner_glink` | 상품명, 상품 링크, 판매가, 상품 이미지(파일 또는 주소) |
| 유튜브링크 | `banner_movie` | 제목, 유튜브 주소 |
| 인스타그램 연동 | `banner_insta` | 없음 (연동된 인스타 게시물이 자동으로 보임) |
| 캘린더 | `banner_calendar` | 일정 이름, 시작(필수)·끝 시각, 링크 |
| 구분선 | `banner_divider` | 없음 |
| 하단 고정메뉴 | 블록 아님, `/navbar` | 최대 5개 메뉴의 이름·링크·아이콘 (수정·순서만) |

- 목록의 `available_types`에 있는 종류만 추가할 수 있다(사이트 레이아웃에 따라 다름).
- 블록을 추가할 때 탭(`menu`)을 말하지 않았으면 `home`에 넣는다. `tabs`에 있는 탭만 쓸 수 있다.

### 3) 보내기 전 확인

블록과 항목은 방문자에게 바로 보이므로 보내기 전에 보여주고 승인을 받는다.
- 블록 추가: 탭, 종류, 제목(제목 표시 여부), 부제목
- 항목 추가: 항목마다 이름·링크·이미지·노출 여부(·기간·가격)
- 수정: 바뀌는 항목만 **지금 → 바꿀 값**
- 삭제: 지울 블록·항목과 **"삭제하면 되돌릴 수 없어요"**를 알리고 명시적인 승인을 받는다. 다시 쓸 수도 있으면 숨김을 제안한다. 항목이 있는 블록은 항목 개수까지 알리고 승인받은 뒤에만 `with_items=1`을 붙여 지운다.
- 슬라이드·리스트 배너 이미지가 없으면 만들어 줄지 묻는다(PC는 가로형, 모바일은 세로·정사각형 권장).

### 4) 보내기

JSON은 Python으로 파일에 쓴다.

```bash
H=(-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS")
# 블록 추가 {"type": "banner_txt", "title": "자주 찾는 링크", "subtitle": "", "title_display": true, "menu": "home"}
curl -sS "${H[@]}" -F "data=<block.json" https://xlink.kr/api/v1/blocks
# 블록 수정·숨김·탭 이동 (바꿀 값만) {"title": "…"} / {"display": "hide"} / {"menu": "tab1"}
curl -sS "${H[@]}" -F "data=<block.json" https://xlink.kr/api/v1/blocks/<uid>
# 블록 순서 (같은 탭끼리) {"menu": "home", "uids": [1950, 1945]}
curl -sS "${H[@]}" -F "data=<order.json" https://xlink.kr/api/v1/blocks/order
# 블록 삭제 (승인 후). 서버가 DELETE 방식을 막으므로 POST …/delete. 항목까지 지울 때만 -F with_items=1
curl -sS -X POST "${H[@]}" https://xlink.kr/api/v1/blocks/<uid>/delete

# 항목 추가 (하나)
curl -sS "${H[@]}" -F "data=<item.json" -F image=@icon.jpg https://xlink.kr/api/v1/blocks/<uid>/items
# 항목 여러 개 (10개까지, 파일은 순번: image_1, pc_image_2, mobile_image_2 …) {"items": [{…}, {…}]}
curl -sS "${H[@]}" -F "data=<items.json" -F pc_image_1=@pc.jpg -F mobile_image_1=@mo.jpg https://xlink.kr/api/v1/blocks/<uid>/items
# 항목 수정 / 삭제 / 순서
curl -sS "${H[@]}" -F "data=<item.json" https://xlink.kr/api/v1/blocks/<uid>/items/<item>
curl -sS -X POST "${H[@]}" https://xlink.kr/api/v1/blocks/<uid>/items/<item>/delete
curl -sS "${H[@]}" -F "data=<order.json" https://xlink.kr/api/v1/blocks/<uid>/items/order

# 하단 고정메뉴
curl -sS "${H[@]}" https://xlink.kr/api/v1/navbar
curl -sS "${H[@]}" -F "data=<nav.json" https://xlink.kr/api/v1/navbar/<uid>
```

항목 값 (`GET /blocks/<uid>/items`의 `item_fields`에도 나온다):

| 블록 | 값 |
|---|---|
| 텍스트링크 | `title`, `link_type`(`_blank` 기본·`_self`·`_copy`·`_b_qna`), `link_url`(`https://…`, `/경로`, `tel:`, `mailto:`, 복사면 계좌도 됨), `message`, `icon`(GET /snslinks/icons 파일 이름) 또는 파일 `image`, `display` |
| 슬라이드·리스트 | `title`, `link_url`, `link_type`(`_self`/`_blank`), `display`(`show`/`wait`/`hide`), `start_at`·`end_at`("2026-12-20 10:00"), 파일 `pc_image`·`mobile_image` |
| 상품링크 | `title`, `link_url`, `price`, 파일 `image` 또는 `image_url`, `display` |
| 유튜브 | `title`, `movie_link`, `display` |
| 캘린더 | `title`, `start_at`(필수), `end_at`, `link_url`, `display` |
| 하단 고정메뉴 | `title`, `link_url`, `link_type`, `icon` 또는 파일 `image`, `display` |

- 수정할 때 이미지를 지우려면 `{"remove_image": true}`(텍스트링크·상품), 아이콘으로 바꾸면 이전 이미지는 지워진다.
- 사용자가 아이콘을 정하지 않았으면 링크에 맞는 아이콘을 추천한다(SNS 링크 버튼과 같은 목록).
- 결과로 바뀐 블록·항목(이름·링크·이미지 주소)을 보여주고, `warnings`가 있으면 알린다(예: 블록이 숨김 상태).
- 블록 변경과 항목 변경, 하단 고정메뉴는 각각 바꾼 뒤 60초 동안 다시 바꿀 수 없다(429 `cooldown`). 항목 여러 개는 `items` 배열로 한 번에 보낸다.
- 409 `block_not_empty`: 항목이 있는 블록이다. 항목 개수를 알리고, 사용자가 함께 지우기를 승인했을 때만 `-F with_items=1`을 붙여 다시 보낸다.

### 5) 블록 디자인 바꾸기

"버튼 색 바꿔줘", "이미지형으로 바꿔줘", "한 줄에 2개씩 보여줘", "가운데 정렬해줘" 같은 요청이다.

```bash
# 지금 디자인(design)과 이 블록에서 바꿀 수 있는 항목(design_options) 보기
curl -sS "${H[@]}" https://xlink.kr/api/v1/blocks/<uid>
# 바꾸기 (바꿀 값만) {"design": {"style": "btn", "button_color": "#7C3AED", "font_color": "#ffffff", "align": "center"}}
curl -sS "${H[@]}" -F "data=<design.json" https://xlink.kr/api/v1/blocks/<uid>
```

| 항목 | 값 |
|---|---|
| `style` | `text`(텍스트) `img`(이미지) `btn`(버튼), 인스타그램은 `gallery`도 |
| `image_ratio` | `original` `1:1` `4:3` `3:4` `16:9` `9:16` |
| `text_style` | `image`(이미지 사용) `full_image`(꽉찬 이미지) `text_only`(텍스트만) |
| `image_shape` | `none` `cover`(이미지 채우기) `round`(원형 테두리) |
| `background_color` `font_color` `button_color` | `#7C3AED`, `rgb(…)`, `hsl(…)`, 빈 값이면 기본색 |
| `align` | `left` `center` `right` |
| `title_position` | `separate`(분리형) `overlap_bottom`(하단 겹침형) `overlap_center`(중앙 겹침형) |
| `mobile_columns` / `pc_columns` | 한 줄에 보이는 개수 |
| `mobile_margin` / `pc_margin` | 위쪽 간격 px (0~200, 10 단위) |
| `slide_style` / `slide_effect` | 슬라이드만: 1~7 / `slide` `fade` `flip` |
| `divider_style` | 구분선만: 1~8 |
| `post_count` | 인스타그램만: 보여줄 게시물 수 |

- 블록 종류마다 바꿀 수 있는 항목이 다르다. 먼저 `design_options`를 보고 그 안에서만 고른다. 없는 항목을 원하면 그 블록에서는 안 된다고 알린다.
- 색 이름("보라색", "브랜드 색")으로 말하면 색 값으로 바꿔 보여주고 확인받는다. 글자색과 배경색이 비슷해 글자가 안 보일 것 같으면 알려준다.
- 보내기 전에 **지금 → 바꿀 값**을 보여주고 승인을 받는다. 블록 변경과 같은 대기 시간(60초)이 적용되니 여러 값은 한 번에 보낸다.

## 13. 팝업 등록·수정

사이트에 들어오면 뜨는 팝업이다. 이벤트·공지 안내에 쓴다. 홈페이지 작업 중에 팝업을 부탁받아도 이 절차를 쓴다. 팝업은 마스터·관리자·매니저와 함께 **디자이너**도 등록·수정할 수 있다.

```bash
H=(-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS")
curl -sS "${H[@]}" https://xlink.kr/api/v1/popups                 # 목록 (showing_now: 지금 보이는지)
curl -sS "${H[@]}" https://xlink.kr/api/v1/popups/<uid>           # 하나 (내용 포함)
# 등록 {"title": "연말 이벤트", "display": "show", "start_at": "2026-12-20 10:00", "end_at": "2026-12-31 23:59",
#       "link_url": "https://…", "show_content": true, "content": "안내 문구 (줄바꿈 가능)"}
curl -sS "${H[@]}" -F "data=<popup.json" -F image=@popup.jpg https://xlink.kr/api/v1/popups
# 수정 (바꿀 값만) {"display": "hide"} / {"end_at": "…"} / {"remove_image": true}, 이미지 교체는 -F image=@…
curl -sS "${H[@]}" -F "data=<popup.json" https://xlink.kr/api/v1/popups/<uid>
# 삭제 (승인 후)
curl -sS -X POST "${H[@]}" https://xlink.kr/api/v1/popups/<uid>/delete
```

| 값 | 설명 |
|---|---|
| `title` | 필수, 200자 |
| `display` | `show`(노출) `wait`(대기) `hide`(미노출) |
| `start_at` / `end_at` | 노출 기간 "2026-12-20 10:00", 빈 값이면 기간 없음 |
| `link_url` | 팝업을 누르면 갈 주소 (`https://…` 또는 `/경로`) |
| `show_content` | 내용을 보일지 (true/false) |
| `content` | 내용. 일반 글이면 줄바꿈이 문단이 된다 |
| 파일 `image` | 팝업 이미지 (jpg·png·gif, 3MB). 없으면 만들어 줄지 묻는다 |

- 목록은 `uid · 노출/대기/숨김 · 지금 보이는지 · 제목 · 기간 · 이미지 유무`로 보여준다.
- **이모지는 쓰지 않는다.** 팝업 테이블은 이모지를 저장할 수 없어 빠진다(`warnings`). 제목·내용을 만들 때 이모지 대신 글자로 쓴다.
- 보내기 전에 제목·기간·링크·내용·이미지를 보여주고 승인을 받는다. 수정은 **지금 → 바꿀 값**, 삭제는 "되돌릴 수 없어요"를 알리고 승인받는다. 기간이 끝난 팝업은 삭제 대신 숨김을 제안해도 된다.
- 팝업 이미지를 만들 때는 세로형(예: 1080×1350)이나 정사각형을 권장하고, 글자는 크게 넣는다.
- `warnings`(지난 종료일, 내용 숨김 상태, 비어 있는 팝업 등)는 그대로 알린다.

## 14. 게시판 글쓰기 (사이트 게시판·문서·공지사항·자주묻는질문·이벤트)

사이트 게시판, 문서 게시판, 공지사항, 자주묻는질문, 이벤트 게시판에 글을 올린다. 관리자 화면 글쓰기와 같은 곳에 저장되고 이미지도 같은 방식으로 연결되어, 관리자 화면에서 그대로 고칠 수 있다. SNS 업로드(1~6번)와는 다른 기능이다. "게시판에 올려줘", "공지 써줘"처럼 말하면 이 절차를 쓰고, 인스타그램 등에 올리라는 말이 없으면 SNS로 보내지 않는다.

**프리미엄이 아니어도 쓸 수 있다.** AI로 새 글을 등록하는 개수만 센다(5개 게시판 합계, 한국 시간 0시에 다시 채워짐). 글 수정은 세지 않는다.

| 회원 | 하루 |
|---|---|
| 일반 | 5개 |
| 프로필 링크 인증(또는 인스타 프리미엄 기간 중) | 10개 |
| 사이트 프리미엄(홈페이지 이용 기간 `date_domain`) | 제한 없음 |

```bash
H=(-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" -H "X-Xlink-Member: $XLINK_MEMBERS")
B=https://xlink.kr/api/v1/boards
curl -sS "${H[@]}" $B                                   # 게시판·메뉴·분류·블록 그룹·오늘 남은 개수
curl -sS "${H[@]}" "$B/site/posts?menu_id=free"         # 글 목록 (site 는 menu_id 로 나눔)
curl -sS "${H[@]}" $B/notice/posts/<uid>                # 글 하나 (본문·이미지)
# 새 글 {"subject": "제목", "content": "<p>본문</p>{image_1}<p>설명</p>", ...}
curl -sS "${H[@]}" -F "data=<post.json" -F image_1=@a.jpg -F image_2=@b.jpg $B/<board>/posts
# 수정 (바꿀 값만) {"subject": "새 제목"} / {"display": "hide"} / 이미지를 보내면 본문에 더해짐
curl -sS "${H[@]}" -F "data=<post.json" $B/<board>/posts/<uid>
```

| `board` | 게시판 | 쓸 수 있는 값 (공통: `subject` 필수, `content`, `display` show/hide, `category`) |
|---|---|---|
| `site` | 사이트 게시판 (홈페이지·마켓·블로그 모드만) | `menu_id` 필수(게시판 메뉴), `notice`(true면 위에 고정) |
| `document` | 문서 게시판 | `group`(프로필 문서 블록 그룹 uid), `link_url`, 파일 `photo_main` |
| `notice` | 공지사항 | `notice` |
| `faq` | 자주묻는질문 | 제목은 질문, 본문은 답 |
| `event` | 이벤트 | `start`·`end`(예: "2026-12-20 10:00"), `group`(이벤트 블록 그룹 uid), `link_url`, 파일 `photo_main` |

- 처음에 `GET $B`로 게시판과 `menus`·`categories`·`groups`, `daily_board_remaining`을 본다. 0이면 글을 만들기 전에 알리고 멈춘다.
- **프로필링크 모드(`site_mode` 0)는 사이트 메뉴와 사이트 게시판(`site`)을 쓰지 않는다.** `GET $B`의 site 항목이 `available: false`로 오고, 쓰려고 하면 409 `profile_mode`다. 이때는 게시판 메뉴를 만들자고 하지 않고, 문서·공지사항·자주묻는질문·이벤트 게시판은 쓸 수 있다고 안내한다.
- **사이트 게시판에 쓸 메뉴가 없으면** 게시판 메뉴부터 만든다(`xlink-homepage` 스킬의 메뉴 API, `type: "board"`). 모든 회원이 모든 종류의 메뉴를 만들 수 있고, 메뉴 개수만 등급별로 정해져 있다(1차·2차 합계: 일반 5개, 프로필 링크 인증 10개, 사이트 프리미엄 제한 없음). 쇼핑몰연결은 마켓 모드만 된다. 프로필링크 모드는 사이트 메뉴가 없어 사이트 게시판을 쓸 수 없다. 문서 게시판에 올린 글을 메뉴에서 바로 보여주려면 그 글의 `uid`로 문서연결(`type: "linkdoc"`, `link_url`: uid) 메뉴를 만든다. 메뉴 개수가 다 찼으면(403 `menu_limit`) 새 메뉴 대신 있는 게시판 메뉴에 올릴지 묻는다. 메뉴 이름과 ID를 보여주고 승인받은 뒤 만든다.
- 분류(`category`)와 블록 그룹(`group`)은 `GET $B`에 있는 uid만 쓴다. 없으면 빼고, 분류를 새로 만들지는 않는다(관리자 화면에서 만든다).
- 이미지: `image_1`~`image_10`(jpg·png·gif, 장당 3MB, PNG도 된다). 본문에 `{image_1}`처럼 적은 자리에 들어가고, 적지 않은 이미지는 본문 끝에 붙는다.
- 본문은 HTML로 쓴다(`<p>`, `<h2>`, `<ul>`, `<b>`, `<a>`, `<img>`, 유튜브 `<iframe>` 등). 스크립트·폼은 서버가 지운다.
- **이벤트 기간**: 시작 전에는 목록에 "준비중"으로 보이고 누르면 "준비 중입니다"가 나온다. 종료 시각이 지나면 목록에서 사라진다. 기간을 비우면 계속 보인다. 응답의 `state`(ready/running/ended/hidden)를 알린다.
- **사실을 지어내지 않는다.** 날짜·가격·연락처·당첨 조건 등은 사용자가 준 것만 쓴다.
- 등록하면 방문자에게 바로 보인다. 보내기 전에 게시판·제목·본문(요약)·이미지 순서·분류·기간·노출 여부를 보여주고 승인받는다. 사용자가 "바로 올려줘"라고 했으면 그것을 승인으로 본다. 숨긴 채로 올리려면 `display: "hide"`로 보낸다.
- 끝나면 게시판·글 번호(`uid`)·제목·노출 상태·남은 개수(`quota.daily_board_remaining`)를 알리고, `url`이 있으면 함께 알린다.

## 오류 처리

| 응답 | 대응 |
|---|---|
| 401 | 사이트 주소 또는 AI 키가 틀렸거나 키가 발급되지 않음. `XLINK_SITE`와 `XLINK_AI_KEY`를 확인하라고 안내하고 멈춤 (재시도하지 않음) |
| 403 `member_denied` | "권한을 확인해주세요."라고 알리고 멈춤. `XLINK_MEMBERS` 이메일이 이 사이트의 마스터·관리자·매니저인지 확인하라고 안내 (재시도하지 않음) |
| 403 `member_required` | 키 파일에 `XLINK_MEMBERS` 한 줄을 추가하라고 안내하고 멈춤 |
| 403 (그 밖) | 사이트에 연결된 회원 정보 없음. XLINK 고객센터 문의를 안내하고 멈춤 |
| 413 | 용량 초과. 이미지는 품질을 낮춰 다시 저장, 영상은 사용자에게 알림 |
| 415 | 형식 오류. 이미지를 JPG로 변환해 다시 시도 |
| 422 | `fields`의 메시지대로 고친다. 비율이면 이미지를 4:5로 맞춤, 캡션 길이면 줄여서 **바뀐 내용을 보여주고 다시 승인받음**, 예약 한도면 예약 대신 등록만 할지(XLINK에서 직접 업로드) 물음 |
| 429 `daily_limit` | 오늘 AI 등록 한도를 다 씀. 재시도하지 말고 `message`와 `resets_at`(다시 채워지는 시각)을 알린다. SNS 게시물이면 예약 업로드도 1개로 센다는 점, 프로필 링크 인증(하루 3개)·프리미엄(제한 없음) 안내. 게시판 글(14번)이면 일반 5개·인증 10개·사이트 프리미엄 제한 없음 |
| 403 `menu_limit` | 회원 등급의 메뉴 개수(일반 5개, 인증 10개, 1차·2차 합계)를 다 씀. 있는 게시판 메뉴에 올릴지 묻거나, 관리자 화면에서 안 쓰는 메뉴를 지우라고 안내 |
| 409 `profile_mode` | 프로필링크 모드는 사이트 메뉴·사이트 게시판을 쓰지 않는다. 다른 게시판(문서·공지·FAQ·이벤트)은 된다고 안내 |
| 404 `post_not_found` / `board_not_found` | 글 번호나 게시판 이름을 `GET /boards`, 글 목록으로 다시 확인 |
| 429 | `rate_limited`면 1분 기다린 뒤 한 번만 재시도. `too_many_failures`면 재시도하지 말고 키 확인을 안내. `cooldown`(프로필·SNS 링크·블록·SEO)이면 `retry_after` 초를 알리고 기다리게 함 |
| 5xx·연결 오류 | 같은 Idempotency-Key로 한 번만 재시도. 또 실패하면 보고 |

## 끝나면

업로드가 끝나면 마지막 한 줄로 다음에 쓸 수 있는 말을 알려준다. 예: "다음에는 '내일 12시에 예약 업로드해줘'처럼 말씀하시면 예약으로 올려 드려요."

post_id, 즉시/예약 여부와 채널별 시각을 3~4줄로 보고한다. 업로드·예약을 했으면 "업로드할 때 연동된 모든 채널에 등록됩니다. 제외할 채널이 있으면 다음 예약 때 미리 말해주세요."를 함께 알린다.