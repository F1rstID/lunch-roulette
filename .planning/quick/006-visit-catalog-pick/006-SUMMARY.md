---
quick_id: "006"
slug: visit-catalog-pick
completed: 2026-12-01
branch: feat/visit-catalog-pick
status: complete (PR 대기 — DB·함수 무변경, 머지만)
---

# Quick Task 006: "어디서 먹었나요?" 의 "다른 매장" 을 카탈로그에서 고른다 — Summary

## 결과

- "다른 매장" 을 펼치면 입력칸이 카탈로그 검색이 되고 아래에 일치 매장 버튼(최대 8개, 핀 먼저·이름순)이 뜬다. 누르면 그 매장 id 와 함께 `visited` 로 저장돼 주간 제외와 랭킹이 그 매장을 안다.
- 카탈로그에 없는 곳은 전처럼 이름만 저장(id null). 엔터로 저장해도 이름이 카탈로그와 같으면 `resolveOtherVisit` 이 id 를 붙인다 — 목록 버튼을 안 눌러도 같은 답.
- 힌트 한 줄이 두 경로를 말한다("매장을 누르면 그 매장으로 … 목록에 없으면 이름을 적고 저장" / "카탈로그에 없는 이름이에요 — 저장을 누르면 이 이름으로").

## 원인

방문 확인 선택지가 오늘 순위(룰렛 후보)뿐이었다. 핀 없이 몇 개만 담는 팀은 룰렛에 안 담은 카탈로그 매장에 가는 날이 흔하고, 그때 이름만 저장되면 `visited_id` 가 비어 `dayExclusionId`·`buildRanking` 이 그 매장으로 세지 못했다.

## 한 일

| 항목 | 내용 |
|---|---|
| `lib/lunchDay.ts` | `resolveOtherVisit(text, catalog)` — `parseOtherVisitName` 위에서 NFC·소문자·trim 으로 동명 매장 탐색. spec #60~#63 |
| `components/DestinationCard.tsx` | `catalog` prop, `filterRestaurantsByName` + 상한 8, 선택 버튼·힌트, `saveOther`(버튼·엔터 공용), 입력 시 에러 해제. 스타일 `pickList`·`pickButton`·`otherHint` |
| `app/page.tsx` | `catalog={catalog}` 한 줄(이미 있던 `sortRestaurants` 메모) |
| 문서 | CLAUDE.md DestinationCard·lunchDay 문장, STATE.md 행 |

## 검증

- `tsc` · `lint` · `test`(597 — 006 이전 593) · `build` exit 0.
- 임시 페이지(삭제)로 390px 캡처: "다른 매장" 펼침 → 목록 버튼 8개 + 힌트, "공" 입력 → 공리만. 콘솔 에러 0.
- 라이브 쓰기 0 · DB·Edge 무변경. 리뷰 생략(컴포넌트 하나 + 순수 함수 하나).
