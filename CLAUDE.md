# mockapi

정적 파일로 Mock API 응답을 제공하는 레포이다. 프론트엔드에는 가짜 API 를 주고 백엔드에는 API 형태의 참고 자료를 주는 것이 목적이다. GitHub Pages 로 공개한다.

## 상태
- 마지막 커밋: 2023-10-28
- 쉬는 중

## 구조
- `index.html` — 안내 페이지 (제목 "My Mock Service")
- `api/auth/login.json` — 로그인 응답 예시 (성공 여부와 토큰 필드)
- `README.md` — 소개 글. 기여 안내와 작성자 절은 아직 비어 있다.

## 규칙
- API 응답은 `api/<분류>/<이름>.json` 파일로 둔다.
