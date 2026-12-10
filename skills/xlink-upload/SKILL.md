---
name: xlink-upload
description: 만든 인스타그램/SNS 게시물(이미지·영상 + 캡션)을 XLINK(xlink.kr) API로 업로드하거나 예약할 때 사용. 'xlink에 올려줘', '업로드해줘', '예약 게시', '업로드 상태 확인'에 반응.
---

# XLINK 자동 업로드

instagram-content / instagram-carousel-design 스킬로 만든 결과물(슬라이드 이미지 또는 영상 + 캡션)을 XLINK API로 등록한다.
XLINK는 저장된 게시물을 연결된 모든 SNS(Instagram, Facebook, Threads, YouTube, TikTok)에 즉시 또는 예약 시각에 올린다.

- API 주소: `https://xlink.kr/api/v1`
- 인증: 환경변수 두 개만 쓴다.
  - `XLINK_SITE`: 내 사이트 주소 (예: `myid.xlink.kr`)
  - `XLINK_AI_KEY`: XLINK에서 발급한 AI 키 32자
- AI 키는 비밀번호와 같다. 채팅으로 받거나, 파일·응답·명령 출력에 쓰지 않는다. 둘 중 하나라도 없으면 "터미널에서 `export XLINK_SITE=myid.xlink.kr`와 `export XLINK_AI_KEY=...`를 설정해 주세요 (AI 키는 XLINK에서 발급)"라고 안내하고 멈춘다.
- 모든 요청에 두 헤더를 붙인다: `-H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY"`

## 1. 계정 확인

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" https://xlink.kr/api/v1/me
```

`premium`, `reserve_limit`, `reserve_used`를 기억한다. 무료 회원은 예약이 최대 3개다. 사용자가 다계정 업로드를 원하고 premium이면 `GET /api/v1/accounts`로 계정 목록(`account_id`)을 받아 고르게 한다.

## 2. 게시물 정보 정리

| 필드 | 규칙 |
|---|---|
| `title` | 필수. 관리용 제목 (YouTube·TikTok 기본 제목으로도 쓰임) |
| `content` | 필수. 인스타그램 캡션, 2,200자 이하. 다른 채널 캡션이 비면 이 값이 쓰임 |
| `content_th` | Threads용. **content가 500바이트(한글 약 160자)를 넘으면 반드시 짧은 버전을 만든다** |
| `content_fb`, `content_yt`, `content_tt` | 선택. 채널별로 다르게 쓰고 싶을 때만 |
| `title_youtube`(100자), `title_tiktok` | 영상일 때 권장 |
| `reply` | 인스타 자동댓글. 해시태그를 캡션 대신 여기에 넣을 수 있음 |
| `reply_youtube` | 유튜브 검색 태그, 쉼표 구분 |
| `content_type` | `image` 또는 `video` |
| `scheduled_at` | 예약 시각 ISO 8601, 한국 시간(+09:00), 지금부터 5분 이후. 생략하면 즉시 전송 |
| `schedule` | 채널별 다른 시각이 필요할 때 `{"tiktok": "now", "youtube": "2026-..."}` |
| `tiktok` | 아래 참고 |
| `accounts` | 다계정 `account_id` 배열 (프리미엄만) |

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
- 영상: `photo1`에 mp4/mov 1개, 4초 이상, 100MB 이하. 유튜브 썸네일은 `photo2`(jpg/png, 선택). 영상 게시물에는 다른 파일을 붙이지 않는다.

## 4. 업로드 전 승인 (필수)

XLINK에는 임시저장이 없다. 등록하는 순간 즉시 전송 또는 예약이 걸리고, 연결된 모든 SNS에 공개 게시된다. 보내기 전에 아래를 한 번에 보여주고 **사용자의 명시적인 승인**("올려줘", "좋아" 등)을 받는다.

- 파일 목록(순서대로)과 캡션 전문, 채널별로 다른 캡션이 있으면 그 내용
- 즉시 전송인지, 예약이면 채널별 시각 (한국 시간)
- TikTok 공개 범위, 광고 표시 여부, 다계정 대상

사용자가 망설이면 즉시 전송 대신 예약을 제안한다. 승인 후 내용을 바꿨다면 다시 승인을 받는다.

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
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" \
     -H "Idempotency-Key: winter-menu-20261210-1" \
     -F "data=<post.json" \
     -F photo1=@slides/slide_01.jpg -F photo2=@slides/slide_02.jpg \
     https://xlink.kr/api/v1/posts
```

응답의 `warnings`가 있으면 사용자에게 그대로 알린다.

## 6. 결과 확인

```bash
curl -sS -H "X-Xlink-Site: $XLINK_SITE" -H "Authorization: Bearer $XLINK_AI_KEY" https://xlink.kr/api/v1/posts/<post_id>
```

`upload_state`가 `waiting`이면 XLINK가 처리 중이거나 예약 대기 중이다. 반복해서 조회하지 말고 상태와 예약 시각만 알린다. `uploaded`가 되면 업로드가 끝난 것이다.

## 오류 처리

| 응답 | 대응 |
|---|---|
| 401 | 사이트 주소 또는 AI 키가 틀렸거나 키가 발급되지 않음. 두 환경변수를 확인하라고 안내하고 멈춤 (재시도하지 않음) |
| 403 | 사이트에 연결된 회원 정보 없음. XLINK 고객센터 문의를 안내하고 멈춤 |
| 413 | 용량 초과. 이미지는 품질을 낮춰 다시 저장, 영상은 사용자에게 알림 |
| 415 | 형식 오류. 이미지를 JPG로 변환해 다시 시도 |
| 422 | `fields`의 메시지대로 고친다. 비율이면 이미지를 4:5로 맞춤, 캡션 길이면 줄여서 **바뀐 내용을 보여주고 다시 승인받음**, 예약 한도면 사용자에게 즉시 전송할지 물음 |
| 429 | `rate_limited`면 1분 기다린 뒤 한 번만 재시도. `too_many_failures`면 재시도하지 말고 키 확인을 안내 |
| 5xx·연결 오류 | 같은 Idempotency-Key로 한 번만 재시도. 또 실패하면 보고 |

## 끝나면

post_id, 즉시/예약 여부와 채널별 시각, 다계정 대상을 3~4줄로 보고한다.
