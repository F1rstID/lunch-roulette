---
quick_id: "006"
slug: visit-catalog-pick
created: 2026-12-01
branch: feat/visit-catalog-pick
lane: direct (플랜·실행 직접, 리뷰 생략 — 컴포넌트 하나 + 순수 함수 하나)
design_source: 사용자 보고 2026-12-01("룰렛에 안 추가한 매장 가면 선택을 할 수가 없다")
---

# Quick Task 006: "어디서 먹었나요?" 의 "다른 매장" 을 카탈로그에서 고른다

## 문제

`DestinationCard` 의 방문 확인 버튼은 오늘 순위(룰렛 후보)뿐이고 "다른 매장" 은 자유 입력이다. 룰렛에 안 담은 카탈로그 매장에 갔을 때 이름을 쳐서 저장하면 `visited_id` 가 null — 주간 제외(`dayExclusionId` 는 `visited_id`)와 랭킹 집계 키(`restaurant_id ?? menu`)에서 그 매장으로 잡히지 않는다. 핀이 0개라 후보 몇 개만 담는 팀에서는 흔한 경우다.

## 설계

- `DestinationCard` 에 `catalog: RestaurantRow[]`(페이지의 `sortRestaurants` 결과) prop. "다른 매장" 을 펼치면 입력칸이 **검색**이 되고(`filterRestaurantsByName`, 최대 8개) 아래에 일치 매장 버튼이 뜬다 — 누르면 `{ visited, id, name }` 으로 저장. 카탈로그에 없는 이름은 지금처럼 "저장" 으로 id null 저장.
- 입력한 이름이 카탈로그 매장과 같으면(NFC·대소문자 무시) "저장" 도 그 매장 id 로 — `lib/lunchDay.ts` `resolveOtherVisit(text, catalog)`(순수, `parseOtherVisitName` 위에). 엔터로 저장해도 id 를 잃지 않는다.
- 순위 버튼은 그대로(오늘 후보가 가장 흔한 답). 목록은 순위 매장도 포함한다 — 검색해서 안 보이면 더 헷갈린다.
- 낙관적 업데이트 없음·supabase 미호출·`~Action` 규약 그대로.

## 작업

1. `lib/lunchDay.ts` `resolveOtherVisit` + spec(#60~#63).
2. `components/DestinationCard.tsx` — `catalog` prop, 검색 목록·선택 버튼·힌트, `submitOther` 가 `resolveOtherVisit`. `app/page.tsx` `catalog={catalog}`.
3. 게이트 tsc·lint·test·build. 임시 페이지로 390px 캡처(펼친 상태) — 커밋 안 함.
4. CLAUDE.md(DestinationCard·lunchDay 문장), STATE.md 행, SUMMARY → 푸시 → PR. 머지는 사용자.

## 인수 조건

- `resolveOtherVisit("공리", [{id:"r4",name:"공리"}])` → `{ ok: true, id: "r4", name: "공리" }`; 모르는 이름 → id null; 빈 입력 → ok false.
- 펼친 폼에 카탈로그 매장 버튼이 보이고 입력으로 좁혀진다. 게이트 4종 exit 0.
