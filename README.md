# 전남대 건축음향연구실 (AEAL) 홈페이지

GitHub Pages용 정적 홈페이지입니다. 별도 빌드 없이 파일을 그대로 올리면 됩니다.

## 폴더 구성
```
index.html        HOME
people.html       PEOPLE
research.html     RESEARCH FIELD
project.html      PROJECT
publication.html  PUBLICATION
news.html         NEWS
class.html        CLASS
photo.html        PHOTO (사진 목록은 js/photos.js 에서 관리)
css/style.css     공통 디자인 (색상은 맨 위 :root 에서 변경)
js/main.js        모바일 메뉴 등 공통 기능
js/photos.js      PHOTO 메뉴 사진 목록
images/hero.jpg   메인 사진 (원본 고화질 사진으로 교체 권장)
images/photos/    PHOTO 메뉴 사진 폴더
.nojekyll         GitHub Pages 설정용 빈 파일 (지우지 마세요)
```

## GitHub Pages 게시 방법
1. GitHub에서 새 저장소를 만듭니다. 주소를 `아이디.github.io` 로 하면 `https://아이디.github.io` 가 홈페이지 주소가 됩니다.
2. 이 폴더의 파일 전체를 저장소 최상위에 업로드합니다 (Add file → Upload files).
3. 저장소 Settings → Pages → Branch 를 `main` / `(root)` 로 선택하고 Save.
4. 1~2분 뒤 주소로 접속하면 홈페이지가 열립니다.

## 내용 수정
- 각 페이지의 `(괄호)` 로 된 예시 문구를 실제 내용으로 바꾸고, 다 바꾸면 `placeholder-note` 안내 박스 줄을 지우면 됩니다.
- 메뉴를 바꿀 때는 8개 HTML 파일의 `<nav>` 부분을 똑같이 수정해야 합니다.
- PHOTO 사진 추가: `images/photos/` 에 사진을 올리고 `js/photos.js` 의 목록에 한 줄을 추가합니다. 예시 사진(sample-*.svg)은 지워도 됩니다.
