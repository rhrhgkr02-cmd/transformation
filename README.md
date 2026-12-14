# 교실 서가

교사용 웹 전자책 서가입니다. 정적 파일만으로 동작하므로 Netlify, GitHub Pages 등에 그대로 올릴 수 있습니다.

## 구조
- `index.html` : 서가(책 목록) 화면
- `reader.html` : 페이지 넘김 읽기 화면 (책 데이터를 불러와 표시)
- `books/index.js` : 서가에 보이는 책 목록 (`BOOK_LIST`)
- `books/<id>.js` : 책 한 권의 데이터 (`window.BOOK`, 문단 블록 목록)

## 새 책 추가 방법
1. `books/<id>.js` 파일을 같은 형식으로 만듭니다 (`metamorphosis.js` 참고).
2. `books/index.js`의 `BOOK_LIST`에 책 정보를 한 줄 추가합니다.
3. `reader.html`의 `<script src="books/...">` 줄을 새 책 파일 경로로 바꾸거나, 여러 권을 지원하도록 확장합니다. (현재는 변신 한 권만 연결되어 있습니다.)

## 배포 (Netlify)
- Netlify 대시보드에서 "Add new site > Deploy manually"로 이 폴더를 드래그하면 됩니다.
- GitHub와 연결하려면 이 폴더를 저장소에 올린 뒤 Netlify에서 저장소를 선택하세요. 빌드 설정은 필요 없습니다.

## 아직 없는 기능
- 교사가 docx를 올리면 자동으로 변환하는 기능
- 학생 로그인 및 읽기 기록
