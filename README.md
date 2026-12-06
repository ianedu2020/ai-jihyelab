# 이안테크 AI지혜연구소 홈페이지

공식 홈페이지 <https://ai-jihyelab.vercel.app/> 의 소스입니다.
빌드 과정이 없는 **정적 HTML 사이트**로, 저장소의 파일이 그대로 웹에 올라갑니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 메인 페이지 (연구소 소개, 강의 이력, 교육과정, FAQ, 문의) |
| `instructor.html` | 김지혜 강사 소개와 이력 |
| `contact.html` | 교육 문의 양식 (Google Forms로 접수) |
| `materials.html` | 강의자료 모음 (수업 교안 링크) |
| `class.html` | 친절한 지혜쌤의 생활AI 컴교실 — 컴퓨터 기초 교안 (마우스·타자·인터넷·파일 저장·AI 활용·스마트폰) |
| `smartphone.html` | 스마트폰 기초 교안 (`class.html` 안에서 iframe으로도 열립니다) |
| `images/` | 교안에 쓰는 그림·스크린샷 |
| `hangul-basic-environment.pdf` | 한글 프로그램 기초 교안 PDF |
| `instructor.jpg` | 강사 프로필 사진 |
| `original-brand-icon.svg` | 파비콘 (로고) |
| `robots.txt` | 검색·AI 크롤러 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 검색엔진용 페이지 목록 |
| `llms.txt` | AI 검색엔진용 사이트 요약 (기관·강사·교육 분야·출강 이력·페이지 안내) |

컴퓨터·스마트폰 기초 교안은 `class.html`(컴퓨터)과 `smartphone.html`(스마트폰)에 있으며, 메뉴의 「친절한 지혜쌤」과 `materials.html`의 「컴퓨터·스마트폰 기초」 묶음에서 들어갈 수 있습니다.

## 수정 방법

1. GitHub에서 고칠 파일(주로 `index.html`)을 열고 연필 아이콘을 누릅니다.
2. 내용을 고친 뒤 **Commit changes** 를 누릅니다 (`main` 브랜치).
3. Vercel이 자동으로 다시 배포합니다. 1~2분 뒤 사이트에 반영됩니다.

## 참고

- CSS는 각 HTML 파일 안의 `<style>` 블록에 들어 있습니다. 별도 CSS 파일은 없습니다.
- 글꼴은 외부 CDN에서 불러옵니다 (`index.html` 등은 Pretendard·jsDelivr, `smartphone.html`은 Google Fonts Noto Sans KR).
- `class.html`·`smartphone.html`은 원래 별도 사이트(`computer-beginners-class.vercel.app`)에 있던 교안을 이 저장소로 옮겨 온 것입니다. 링크는 모두 상대 경로(`class.html`, `smartphone.html`, `materials.html`)로 바꿔 두었습니다.
- 문의 양식은 `contact.html` 안의 Google Forms 주소로 전송됩니다.
- 각 페이지 머리말에 description·canonical·Open Graph 태그가, `index.html`과 `instructor.html`에는 JSON-LD 구조화 데이터(EducationalOrganization·FAQPage·Person)가 들어 있습니다. FAQ 문구를 고치면 `index.html`의 FAQPage 스키마도 함께 고쳐 주세요.
- 모든 링크가 상대 경로(`index.html`, `instructor.html` 등)라서 그대로 배포해도 그대로 동작합니다.
