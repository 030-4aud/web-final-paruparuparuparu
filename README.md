# 시우의 영화 보드

- 보드 출발점: 교수 참고 보드(web-fa)
- 작성자 오시우 · paruparuparuparu
- 참고 코드 [교수 참고 보드](https://github.com/martin-yeo/web-fa). 보드 정렬에는 이전 실습 과제 3의 sortBy 함수를 사용했다.

- 한 줄 소개 · 국내 상영작을 살펴보고 영화관에 가기 전 어제의 흥행 순위와 대전 관광지를 확인하는 사이트.
- 사이트 주소 · https://paruparuparuparu.github.io/web-final/
- 저장소 주소 · https://github.com/paruparuparuparu/web-final
- Velog 발표 글 · 미작성

## 페이지와 사용 API

| 페이지 | 파일 | 제공기관과 요청 |
|---|---|---|
| 보드 | index.html, board.js, board.css | TMDB · movie/now_playing, search/movie |
| 상세 | detail.html, detail.js, detail.css | TMDB · movie/{id} |
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | 영화진흥위원회 KOBIS · searchDailyBoxOfficeList.json, TMDB · search/movie |
| 플러스원 | pages/paruparuparuparu/ | 한국관광공사 · KorService2/areaBasedList2 |

## 실행과 제출

기존 web-final 저장소 최상위에 index.html이 오도록 파일을 넣는다. 기존 plan/ 기획서와 이미 입력한 키는 보존한다. 저장소에 기존 README가 있다면 기획서 링크와 기존 기록을 유지하고 아래 내용을 합친다.

1. 루트 keys.js의 TMDB_KEY에 TMDB v3 API Key, KOBIS_KEY에 영화진흥위원회 발급 키를 입력한다. 수업에서 공개를 허용한 무료 교육용 키를 사용한다.
2. 커밋하고 GitHub Pages의 배포 브랜치를 동기화한다. 배포 주소로 보드를 열어 샘플 모드 안내가 사라졌는지 확인한다.
3. 1차 점검은 1번을 포함한 필수 3개 이상이다. 배포 사이트와 저장소의 실제 주소를 LMS에 한 줄씩 제출한다.
4. 플러스원은 pages/paruparuparuparu/keys.js에 한국관광공사 국문 관광정보 서비스 키를 넣는다. 이후 동료에게 보낼 PR에는 이 폴더만 포함한다.

## 기능 확인표

| 기능 | 상태 | 배포 후 확인 방법 |
|---|---|---|
| 1. 실시간 목록 | 구현 | 보드를 열고 Network에서 movie/now_playing 응답과 영화 카드를 확인한다. |
| 2. 서버 검색 | 구현 | ‘기생충’을 입력하고 Enter를 누른다. search/movie 요청의 query와 결과를 확인한다. 검색어를 비우고 Enter를 누르면 상영 중 목록으로 돌아간다. |
| 3. 정렬 | 구현 | 검색한 결과에서 평점순, 최신 개봉순, 제목 가나다순을 바꾼다. |
| 4. 상세 | 구현 | 카드를 눌러 주소의 id와 장르, 상영 시간을 확인한다. |
| 5. 찜 | 구현 | 하트를 누르고 새로 고침한다. 찜 모두 지우기를 누르고 다시 열어 0편인지 확인한다. |
| 6. 박스오피스 | 구현 | 어제 순위와 일일·누적 관객 수가 먼저 뜬다. TMDB 검색 결과 중 개봉 연도가 일치하는 영화의 포스터가 채워지고, 일치하는 결과가 없으면 첫 글자 표지가 남는다. |
| 플러스원 | 구현 | 내 플러스원에서 대전 관광지 이름과 주소를 확인한다. |

키가 비어 있으면 보드와 박스오피스는 가상 데이터를 사용한다. 샘플 모드는 1차 점검 실데이터로 인정되지 않는다. 발급 키를 적용한 배포 사이트와 동료 PR은 확인 전이다.

## 주고받은 페이지

보낸 PR과 받은 PR은 아직 없다. 페이지 장터 뒤 상대 아이디와 PR 주소를 기록한다.

## 첫 사용자 의견과 고친 것

첫 사용자 의견은 아직 받지 않았다.

## 생성형 AI 사용 내역

- 날짜 · 2026-12-01

- 요청: 강의 영상 네 편과 전사문을 바탕으로 과제 구현.
- 사용 결과: ChatGPT로 이전 과제와 교수 참고 코드를 비교하고 서버 검색, 상세 정보, 찜 전체 삭제, 포스터 매칭, 플러스원 및 고지·README를 작성했다. 샘플과 모의 응답으로 DOM 환경에서 기능을 점검했다. 실제 브라우저의 360px 화면과 배포 사이트는 확인 전이다.
