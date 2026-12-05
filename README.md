# 뉴스 찬반 글쓰기 생성기

학년과 분야를 고르면 Gemini가 최근 뉴스를 검색해 학생 눈높이의 기사와 찬반 글쓰기 기록지를 만들고, A4로 바로 인쇄합니다.

- 각 사용자가 자기 Gemini API 키를 넣어 사용합니다 (Google AI Studio에서 발급).
- 키는 브라우저에만 저장되고 Google API로만 직접 전송됩니다. 서버가 없는 정적 페이지입니다.
- 배포: `index.html` 하나뿐이라 Vercel에서 Framework를 "Other"로 두고 그대로 배포하면 됩니다.
