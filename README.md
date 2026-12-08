# 고북고북 탐방 Go book Go book talk Search

2026년 12월 ~ 2027년 2월, 한국문학 북토크 66건을 한 페이지에서 검색하고 찾아보는 웹페이지입니다. 로고 이미지에 맞춰 크림(#FCF0D8)·딥 포레스트(#3B533D) 팔레트와 Gowun Dodum / IBM Plex Sans KR 글꼴로 디자인했습니다.

- **웹페이지**: https://gobook-gobook.github.io/booktalk-search/
- 작가·책 제목·도서관·서점 이름으로 검색
- 월(12월·1월·2월), 장르, 지역, 무료, 새로 추가됨, SNS·블로그, 찜한 모임 필터
- 각 카드의 <b>공식 사이트 ↗</b> 버튼으로 주최 측 신청 페이지를 바로 엽니다
- 찜(♥) 상태는 방문자 브라우저(localStorage)에만 저장되며 서버로 전송되지 않습니다

## 구성

- `index.html` — 페이지 전체(디자인·스타일·데이터·스크립트 포함, 외부 라이브러리 없음)
- `assets/logo.jpg` — 고북고북 로고(원본 이미지에서 여백만 다듬음), `assets/apple-touch-icon.png` — 파비콘
- 빌드 과정 없이 GitHub Pages(`main` 브랜치 루트)로 바로 서비스됩니다

## 일정 데이터 고치기

`index.html` 안의 `const BOOKTALKS = [ ... ]` 배열이 전체 일정입니다. 항목 하나는 아래 형태입니다.

```js
{
  id: "bt-20261210-kyobo",       // 고유 id (찜 상태 키로도 사용)
  title: "북토크 제목",
  author: "작가 · 진행자",
  book: "『책 제목』",
  genre: "소설",                  // 소설 · 에세이 · 시 · 비평·인문
  region: "서울",                 // 서울 · 경기·지방
  source: "교보문고",             // 출처(교보문고, 예스24, SNS·X, 네이버블로그 등)
  place: "장소",
  date: "2026-12-10",            // YYYY-MM-DD
  time: "19:00",
  fee: "무료",
  isFree: true,
  isNew: false,
  note: "사전 신청 필요",
  url: "https://..."             // 공식 안내·신청 링크
}
```

항목을 추가·수정한 뒤 `main` 브랜치에 커밋하면 1~2분 안에 웹페이지에 반영됩니다.
