# 파키라랩 데일리 (pachiralab-daily)

파키라랩 네이버 블로그 「모두의창업 데일리」 연재의 산출물 저장소입니다. Muse가 `index.json` 을 읽어 그날 올릴 편을 찾아 네이버 블로그에 포스팅합니다.

## Muse 진입점

```
https://raw.githubusercontent.com/ElleKim1004/pachiralab-daily/main/index.json
```

`posts` 배열에서 `publish_date` 가 오늘이고 `status` 가 `ready` 인 항목을 찾아, 그 항목의 `post_json` 을 읽어 올리면 됩니다. 해당 항목이 없으면 그날은 올리지 않습니다.

## 폴더 구조

```
index.json                     전체 목록 + 발행 예정일시
latest.json                    가장 최근 편 (post.json 사본)
moochang_104_post.json         기계용 — 제목·본문·소제목·태그·이미지
moochang_104_post.txt          본문 전문
moochang_104_01.jpg ~ _07.jpg  썸네일 7장 (640x640)
moochang_105_* ... moochang_110_*
```
파일 이름 앞의 `moochang_NNN_` 이 회차를 가리킵니다. 하위 폴더는 쓰지 않습니다.

## post.json 필드

| 필드 | 뜻 |
|---|---|
| `title` | 네이버 블로그 제목. 글자 그대로 씁니다 |
| `body` | 본문 전문 (제목 → 서두 → 소제목 7개 → 상담 문의 블록 → 태그 → 관련기사) |
| `subheadings` | 소제목 7개. 이미지 삽입 위치를 잡는 기준 |
| `tags` | 해시태그 10개 |
| `images` | 썸네일 7장 — `order`, `role`, `placement`, `url` |
| `publish_at` | 올릴 일시 (KST) |
| `episode` | 회차 번호. 중복 발행 방지에 씁니다 |
| `char_count_no_space` | 공백 제외 글자수 |
| `related_articles` | 본문 하단 관련기사 |

## 이미지 삽입 규칙

- `01` 은 글 맨 위 대표 이미지입니다. 소제목 1 자리를 겸하므로 소제목 1 위에는 넣지 않습니다.
- `02`~`07` 은 각각 소제목 2~7 **바로 위**에 들어갑니다.
- 모두 640x640 JPEG입니다.

## 썸네일 제작 방식

캐릭터는 파키라랩 포즈 카탈로그 18컷에서 골라 쓰고, 한글은 폰트로 직접 조판합니다. 이미지 생성 모델을 쓰지 않으므로 한글 오타가 나지 않고 크레딧도 들지 않습니다.

## 발행 전 확인

- 본문 하단 **상담 문의 블록**(카카오톡 상담 / 무료상담신청링크)은 글자 그대로 고정입니다.
- **단독 출처** 수치는 본문에 그 사실을 밝혀 두었습니다.
- **AI 학습 금지** 표기가 있는 매체는 사실 확인에만 쓰고 관련기사에서 제외했습니다.
