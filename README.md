# Contract Clause Map

`아이디어 시안 · Idea prototype`

검토한 계약 조항을 조항별 지식 지도로 보여 줍니다.

Turns reviewed contract clauses into a visual knowledge map, grouped clause by clause.

- **만든 도구 · Built with:** Single HTML file, D3.js
- **다른 시안 · More prototypes:** [zerosong0613-design](https://github.com/zerosong0613-design)

## 왜 만들었나 · Why

손해배상·비밀유지 같은 같은 조항을 두고 내린 검토 판단이 계약서마다 흩어져 있어, 비슷한 조항이 다시 나오면 예전 검토를 찾기 어렵습니다. 검토한 조항을 조항 묶음별 지도로 모아 이전 사례와 판단 이유를 바로 비교하려고 만들었습니다.

Review calls on the same kind of clause, such as damages or confidentiality, are scattered across contracts, so past reviews are hard to find when a similar clause comes up. This collects reviewed clauses on a map grouped by clause so earlier cases and reasons can be compared at once.

## 화면 · Screens

- **지식 지도:** 등록한 조항 사례를 분류 색상과 조항 묶음별 점으로 보고, 점을 누르면 묶음 안 사례와 비슷한 조항을 옆 패널에서 비교합니다 · See registered clause cases as dots coloured by category and grouped by clause, and click a dot to compare its cases and similar clauses in the side panel.
- **계약서 목록:** 요청번호 한 건당 한 행으로 검토본·조항 사례 수를 보고, 검색·유형 필터·원본 다운로드·삭제를 하며, 계약서명을 누르면 검토본별 조항을 봅니다 · One row per request number with review versions and clause counts, search, type filter, download and delete, and click a contract name to see its clauses by version.
- **검토 자료 등록:** 워드(.docx)를 올리거나 본문을 붙여 넣고, 조항 후보를 골라 분류·제목·검토 이유·검토 결과를 적어 지도에 추가합니다 · Upload a Word file or paste the text, pick clause candidates, and add them to the map with category, title, review reason and outcome.
- **전체 백업 ZIP · 백업 복원 · 폴더 연결:** 워드 원본까지 담은 ZIP으로 백업·복원하고, 연결한 폴더에 자동으로 저장합니다 · Back up and restore everything, Word originals included, as a ZIP, and save automatically to a connected folder.

## 써 보는 순서 · How it works

1. 계약서 목록에서 ＋ 계약 검토 자료 등록을 눌러 워드 파일을 올리거나 본문을 붙여 넣습니다 · In 계약서 목록, press ＋ 계약 검토 자료 등록 and upload a Word file or paste the text.
2. 본문에서 조항 후보 여러 개 찾기로 조항을 고르고, 분류·검토 이유·검토 결과를 확인한 뒤 확인 후 지도에 추가를 누릅니다 · Use 본문에서 조항 후보 여러 개 찾기 to pick clauses, check the category, reason and outcome, then press 확인 후 지도에 추가.
3. 지식 지도에서 조항 점을 눌러 같은 묶음의 이전 사례와 비슷한 문구를 비교합니다 · On 지식 지도, click a clause dot to compare earlier cases in the same group and similar wording.

## 시안 범위 · Prototype scope

- **되는 것 · Works:** 자료와 워드 원본은 브라우저 IndexedDB에 저장되고, .docx에서 본문·코멘트·변경 이력을 읽어 제N조 기준으로 조항 후보를 나누며, 글자 단위 유사도로 비슷한 조항을 잇습니다. ZIP 백업·복원과 폴더 자동 저장(Chrome·Edge)이 됩니다 · Records and Word originals are saved in browser IndexedDB, .docx files are read for body text, comments and tracked changes and split into clause candidates by article number, and similar clauses are linked by character-level similarity. ZIP backup and restore and folder auto-save (Chrome and Edge) work.
- **예시·미완성 · Sample or not built:** 예시 데이터 없이 빈 지도로 시작합니다. 조항 묶음은 제목 동의어 규칙과 직접 선택으로만 정하고 AI 분석은 연결돼 있지 않으며, 공용 서버와 로그인이 없어 같은 브라우저에서만 씁니다 · It starts with an empty map and no sample data. Clause groups come only from title synonym rules and manual choice, with no AI analysis, and with no shared server or login it works in one browser only.

---

## 개발 메모 · Development notes

계약 검토 지식체계 시각화 도구입니다. 단일 HTML 파일(`index.html`)로 동작하며, D3.js를 사용해 계약 검토 관련 지식 구조를 시각화합니다.

### 사용 방법

`index.html` 파일을 브라우저로 열면 바로 실행됩니다. 별도의 빌드나 서버가 필요하지 않습니다.

GitHub Pages로 배포하면 웹에서 바로 열어볼 수 있습니다 (저장소 Settings → Pages → Branch: `main` / `root`).
