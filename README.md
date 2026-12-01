# yongma-lab-legal

YongMa Lab(용마랩) 앱 시리즈(1~6번 공통)의 **개인정보 처리방침** 웹페이지입니다.
Google Play 스토어 등록정보의 '개인정보처리방침' URL로 사용합니다.

- 공개 주소: <https://susudragon.github.io/yongma-lab-legal/>
- 영어로 열기: <https://susudragon.github.io/yongma-lab-legal/?lang=en>
- 일본어로 열기: <https://susudragon.github.io/yongma-lab-legal/?lang=ja>

## 무엇이 들어 있나

- `index.html` — 페이지 전체(한국어 · English · 日本語). 별도 빌드 없이 이 파일 하나가 사이트입니다.
- 언어 전환은 주소 파라미터(`?lang=ko|en|ja`), 이전 선택(localStorage), 브라우저 언어 순서로 자동 결정됩니다.
- 디자인은 모노즈클릭 앱 공통 디자인 시스템 v2.0(Toss-inspired Clean · 주황)의 토큰을 따릅니다:
  배경 `#F2F4F6`, 흰 카드 radius 24, 포인트 `#EA580C`, 다크 모드 자동, CJK는 Noto Sans / 라틴은 Pretendard.
- 시행일: **2026-12-01** (최초 제정)

## 고칠 때

1. `index.html`에서 해당 언어 `article[data-lang="…"]` 블록의 문단을 고칩니다.
2. 시행일을 바꾸면 세 언어의 `meta-line`과 12번 항목을 함께 고칩니다.
3. `main` 브랜치에 push하면 GitHub Pages가 1분 안에 반영합니다.

```bash
git clone https://github.com/susudragon/yongma-lab-legal.git
cd yongma-lab-legal
# 수정 후
git commit -am "docs: 개인정보 처리방침 문구 수정"
git push
```

## 적용 범위

`monozu-apps`의 앱 1~6번(공유 카메라·도쿄 필름 카메라·수면·현장 사진·미팅로그·MBTI 파티 카드)에 공통 적용됩니다.
앱별로 권한이 다르므로, 방침에는 시리즈가 요청할 수 있는 권한(마이크·알림/포그라운드 서비스·카메라·사진/저장소·위치(선택))을 모두 적고 각각의 쓰임과 거부 시 동작을 함께 적었습니다.
06절에는 앱마다 요청하는 권한이 다르다는 설명을 덧붙여, 워크샷(WorkShot)이 사진첩 읽기 권한(`READ_MEDIA_IMAGES`)을 요청하지 않고 앱 전용 공간만 쓴다는 점을 명시했습니다. 03절에는 PDF 잠금 비밀번호를 서버·기기 어디에도 저장하지 않는다는 점과 생체정보를 수집하지 않는다는 점(앱 잠금 PIN은 솔트 해시만 보관)을 적었습니다.

문의: lazyinvesting@naver.com
