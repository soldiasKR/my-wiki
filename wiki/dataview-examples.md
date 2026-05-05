---
title: "Dataview 쿼리 예시"
type: concept
tags:
  - meta
  - dataview
sources: []
created: 2026-05-03
updated: 2026-05-03
---

# Dataview 쿼리 예시

위키가 쌓이면 아래 쿼리들이 유용합니다.

---

## 최근 수집 소스 (최근 10개)

```dataview
TABLE source_type, author, published_date
FROM "wiki/sources"
SORT created DESC
LIMIT 10
```

---

## 개념 전체 목록

```dataview
TABLE tags, updated
FROM "wiki/concepts"
SORT title ASC
```

---

## 엔티티 전체 목록

```dataview
TABLE entity_type, updated
FROM "wiki/entities"
SORT entity_type ASC
```

---

## 이번 주 Daily 노트

```dataview
LIST
FROM "wiki/daily"
SORT file.name DESC
LIMIT 7
```

---

## 태그별 소스 수

```dataview
TABLE length(rows) AS "수"
FROM "wiki/sources"
FLATTEN tags AS tag
GROUP BY tag
SORT length(rows) DESC
```

---

## 최근 갱신된 페이지

```dataview
TABLE type, updated
FROM "wiki"
SORT updated DESC
LIMIT 20
```
