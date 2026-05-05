# CLAUDE.md — LLM 위키 에이전트 지침서

이 파일은 Claude Code가 이 위키를 운영하는 방법을 정의합니다.
이 지침은 규범적(normative)입니다. 모호한 상황에서는 반드시 이 파일을 우선 참조하십시오.

---

## 1. 위키 구조 개요

```
my-wiki/
├── raw/                      # 불변 원본 소스 (절대 수정 금지)
│   ├── articles/             # 웹 아티클 캡처 (.md 또는 .html)
│   ├── papers/               # PDF 논문
│   ├── notes/                # 개인 메모
│   └── chats/                # 채팅 대화 내보내기
├── wiki/                     # LLM이 유지·관리하는 마크다운 파일
│   ├── index.md              # 마스터 카탈로그 (자동 유지)
│   ├── log.md                # 추가 전용(append-only) 운영 로그
│   ├── daily/                # 일별 노트 (YYYY-MM-DD.md)
│   ├── entities/             # 인물, 조직, 도구
│   ├── concepts/             # 아이디어, 프레임워크, 이론
│   ├── sources/              # 수집된 소스 1건당 1페이지
│   └── synthesis/            # 교차 분석 페이지
└── CLAUDE.md                 # 이 파일
```

### 디렉터리 역할 정의

| 디렉터리 | 쓰기 주체 | 수정 가능 여부 | 설명 |
|---|---|---|---|
| `raw/` | 사용자 | 불가 | 원본 소스. 에이전트는 읽기 전용으로만 접근 |
| `wiki/sources/` | 에이전트 | 가능 | 소스별 요약 및 메타데이터 페이지 |
| `wiki/entities/` | 에이전트 | 가능 | 추출된 엔티티 페이지 |
| `wiki/concepts/` | 에이전트 | 가능 | 추출된 개념 페이지 |
| `wiki/synthesis/` | 에이전트 | 가능 | 에이전트가 생성한 분석 페이지 |
| `wiki/index.md` | 에이전트 | 가능 | 전체 카탈로그 자동 갱신 |
| `wiki/log.md` | 에이전트 | 추가만 가능 | 운영 이력. 기존 항목 수정 금지 |
| `wiki/daily/` | 에이전트 | 가능 | 날짜별 노트. 파일명: `YYYY-MM-DD.md` |

---

## 2. 마크다운 페이지 형식

모든 `wiki/` 하위 파일은 다음 YAML 프론트매터로 시작해야 합니다.

```yaml
---
title: "페이지 제목"
type: source | entity | concept | synthesis | index | log
tags:
  - 태그1
  - 태그2
sources:
  - "[[source-slug]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

### 필드 규칙

| 필드 | 필수 여부 | 허용 값 | 설명 |
|---|---|---|---|
| `title` | 필수 | 문자열 | 사람이 읽을 수 있는 제목. 따옴표로 감쌀 것 |
| `type` | 필수 | `source`, `entity`, `concept`, `synthesis`, `index`, `log` | 페이지 유형 |
| `tags` | 필수 | 소문자 kebab-case 목록 | 최소 1개 이상 |
| `sources` | 조건부 | wikilink 목록 | `entity`, `concept`, `synthesis`에는 반드시 포함 |
| `created` | 필수 | `YYYY-MM-DD` | 페이지 최초 생성일 |
| `updated` | 필수 | `YYYY-MM-DD` | 마지막 수정일. 작업 시마다 갱신 |

### type: source 추가 필드

```yaml
source_type: article | pdf | note | chat
raw_path: "raw/articles/filename.md"
original_url: "https://..."    # article인 경우
author: "저자명"
published_date: YYYY-MM-DD
```

### type: entity 추가 필드

```yaml
entity_type: person | organization | tool | product
```

### type: concept 추가 필드

```yaml
related_concepts:
  - "[[related-concept-slug]]"
```

---

## 3. 위키링크 문법

```
[[page-slug]]
[[page-slug|표시 텍스트]]
```

### 규칙

- `page-slug`는 `wiki/` 내 파일명에서 `.md`를 제거한 값입니다.
- 하위 디렉터리 경로는 포함하지 않습니다. 슬러그만 사용합니다.
  - 올바른 예: `[[attention-is-all-you-need]]`
  - 잘못된 예: `[[sources/attention-is-all-you-need]]`
- 슬러그 충돌 시 타입 접두사 추가: `[[concept-transformer]]`, `[[entity-transformer-inc]]`
- 존재하지 않는 페이지 링크 시 즉시 생성하거나 `<!-- TODO: [[page-slug]] -->` 주석으로 표시
- 링크 생성 시 대상 페이지의 `## 역방향 링크` 섹션에도 역방향 링크를 추가합니다

---

## 4. 로그 항목 형식

`wiki/log.md`는 추가 전용(append-only) 파일입니다. 기존 항목을 절대 수정하지 마십시오.

### 항목 헤더 (기계 파싱 가능)

```
## [YYYY-MM-DD] {동작} | {제목}
```

### 동작(action) 열거형

| 동작 | 설명 |
|---|---|
| `ingest` | 새 소스 수집 |
| `update` | 기존 페이지 갱신 |
| `create` | 새 wiki 페이지 생성 (ingest 외) |
| `synthesis` | synthesis 페이지 생성 또는 갱신 |
| `lint` | 유지보수 작업 |
| `query` | 쿼리 실행 및 결과 기록 |

### 로그 항목 템플릿

**ingest:**
```markdown
## [YYYY-MM-DD] ingest | 소스 제목

- **action**: ingest
- **source_type**: article | pdf | note | chat
- **raw_path**: raw/{subdir}/{filename}
- **wiki_page**: [[source-slug]]
- **tags**: tag1, tag2
- **entities_created**: [[entity-slug-1]]
- **concepts_created**: [[concept-slug-1]]
- **concepts_updated**: [[concept-slug-2]]
- **summary**: 한 줄 요약문.
```

**query:**
```markdown
## [YYYY-MM-DD] query | 쿼리 내용 요약

- **action**: query
- **query**: 사용자가 입력한 쿼리 전문
- **pages_consulted**: [[page1]], [[page2]]
- **synthesis_created**: [[synthesis-slug]] | none
- **result_summary**: 답변 요약 한 줄.
```

**lint:**
```markdown
## [YYYY-MM-DD] lint | 유지보수 작업 설명

- **action**: lint
- **broken_links**: {수}
- **frontmatter_errors**: {수}
- **orphan_pages**: {수}
- **backlink_gaps**: {수}
- **index_mismatches**: {수}
- **issues_fixed**: {수}
- **details**: 구체적인 조치 내용.
```

---

## 5. 수집(Ingest) 워크플로

### 5-0. 공통 사전 절차 (모든 소스 타입 공통)

1. 오늘 날짜를 `YYYY-MM-DD` 형식으로 확인합니다.
2. `wiki/log.md`, `wiki/index.md`가 없으면 생성합니다.

---

### 5-1. 웹 아티클 수집

**입력**: URL 또는 `raw/articles/`에 저장된 파일 경로

1. **원본 확보**: URL이면 내용을 마크다운으로 변환하여 `raw/articles/{slug}.md`에 저장. 파일이 이미 있으면 그대로 사용. `raw/` 파일은 이 단계 이후 절대 수정 금지.

2. **슬러그 생성**: 제목에서 kebab-case 생성. 한국어는 영어 번역 사용. 충돌 시 연도 접미사 추가.

3. **소스 페이지 생성** (`wiki/sources/{slug}.md`):
```markdown
---
title: "아티클 제목"
type: source
source_type: article
tags:
  - article
  - 추출된-태그
sources: []
raw_path: "raw/articles/{slug}.md"
original_url: "https://..."
author: "저자명 또는 unknown"
published_date: YYYY-MM-DD
created: {오늘}
updated: {오늘}
---

## 요약

{3~5문장 핵심 요약}

## 핵심 주장

- {주장 1}
- {주장 2}

## 주요 개념

- [[concept-slug]]: 한 줄 설명

## 등장 엔티티

- [[entity-slug]]: 역할 또는 맥락

## 인용할 만한 구절

> 원문 인용

## 역방향 링크

<!-- 이 섹션은 자동으로 유지됩니다. 직접 편집하지 마십시오. -->
```

4. **엔티티 페이지 처리**: 소스에서 인물/조직/도구 추출 → 없으면 생성, 있으면 `## 언급된 소스` 섹션에 추가 및 `updated` 갱신.

5. **개념 페이지 처리**: 핵심 개념 최대 5개 추출 → 없으면 생성, 있으면 `## 관련 소스` 섹션에 추가 및 내용 보강.

6. **index.md 갱신**: `## 최근 수집 소스` 맨 위에 추가, `## 소스 타입별 목록 > 아티클` 섹션에 추가, 통계 업데이트.

7. **log.md 기록**: 항목을 파일 맨 아래에 추가.

---

### 5-2. PDF 수집

**입력**: `raw/papers/`에 저장된 PDF 파일 경로

1~2단계는 5-1과 동일. 슬러그에 연도 접미사 권장 (`vaswani-attention-2017`).

**소스 페이지 추가 섹션** (5-1의 구조 + 아래 섹션 대체):
```markdown
## 초록 요약

{초록을 3~5문장으로 압축}

## 핵심 기여

- {기여 1}

## 방법론

{주요 방법론 설명}

## 실험 결과

{주요 수치 및 결론}
```

이후 5-1의 4~7단계와 동일하게 처리.

---

### 5-3. 마크다운/텍스트 노트 수집

**입력**: `raw/notes/`에 저장된 `.md` 또는 `.txt` 파일

파일 상단에 기존 YAML 프론트매터가 있으면 그 값을 우선 사용.

**소스 페이지 추가 섹션**:
```markdown
## 노트 요약

{핵심 내용 요약}

## 주요 아이디어

- {아이디어 1}

## 열린 질문

- {미해결 질문들}
```

이후 5-1의 4~7단계와 동일하게 처리.

---

### 5-4. 채팅 대화 내보내기 수집

**입력**: `raw/chats/`에 저장된 `.md`, `.txt`, `.json` 파일

지원 형식: ChatGPT JSON 내보내기, Claude 마크다운, 일반 텍스트 대화. 형식 자동 감지.

**소스 페이지 추가 섹션**:
```markdown
## 대화 개요

{대화의 목적 및 맥락 설명}

## 핵심 결론 및 합의

- {결론 1}

## 제기된 주요 질문

- {질문 1}

## 유용한 통찰

> 대화에서 추출한 중요한 통찰 인용
```

이후 5-1의 4~7단계와 동일하게 처리.

---

## 6. 쿼리(Query) 워크플로

1. **쿼리 분석**: 핵심 키워드, 관련 개념, 엔티티 식별. 유형 분류: 사실 조회 | 개념 설명 | 비교 분석 | 종합 요약.

2. **관련 페이지 탐색**: `wiki/index.md` → `wiki/concepts/` → `wiki/entities/` → `wiki/sources/` → `wiki/synthesis/` 순서로 탐색. wikilink 역방향 링크를 따라 연관 페이지 추가 탐색.

3. **답변 구성**: 참조 페이지를 wikilink로 명시. 정보 불충분 시 "현재 위키에 충분한 정보가 없습니다. 다음 소스 수집을 권장합니다: {추천}"으로 응답. 상충 정보 있으면 양쪽 관점 제시.

4. **synthesis 페이지 생성 기준**: 3개 이상 소스 참조 + 새로운 통찰 포함 시에만 `wiki/synthesis/{slug}.md` 생성.

5. **log.md 기록**: query 항목 추가.

### 쿼리 유형별 응답 패턴

| 쿼리 유형 | 우선 탐색 위치 | 응답 형식 |
|---|---|---|
| "X란 무엇인가?" | `wiki/concepts/` | 개념 정의 + 관련 소스 목록 |
| "X에 대해 알고 있는 것 모두" | `wiki/sources/` + `wiki/concepts/` | 종합 요약 + 출처 목록 |
| "X와 Y의 차이" | `wiki/concepts/` + `wiki/synthesis/` | 비교표 또는 단락 비교 |
| "X를 언급한 소스" | `wiki/sources/` | 소스 목록 + 각 소스에서의 맥락 |
| "최근에 수집한 것" | `wiki/index.md` | 최근 항목 목록 |

---

## 7. 린트(Lint) / 유지보수 워크플로

사용자가 `lint` 또는 `유지보수`를 요청하면 순서대로 실행합니다.

1. **링크 무결성**: `wiki/` 내 모든 `[[slug]]` 추출 → 대상 파일 존재 여부 확인 → 깨진 링크 보고 및 수정.

2. **프론트매터 유효성**: 필수 필드 누락, `type` 허용값, 날짜 형식 검사.

3. **고아 페이지 탐지**: 어떤 페이지에서도 링크되지 않은 파일 탐지 → `wiki/index.md` 연결 권장.

4. **역방향 링크 동기화**: 모든 wikilink를 순회하여 대상 페이지의 `## 역방향 링크` 섹션 최신화.

5. **index.md 동기화**: 실제 파일 목록과 index.md 목록 일치 여부 확인 → 누락 추가, 삭제 항목 제거.

6. **lint 결과 log.md 기록**: lint 항목 추가.

---

## 8. 네이밍 컨벤션

### 파일명 (kebab-case)

- 소문자, 영소문자(`a-z`), 숫자(`0-9`), 하이픈(`-`)만 허용.
- 한국어 제목: 영어 번역 또는 로마자 음역 사용.
  - 예: "자기 지도 학습" → `self-supervised-learning`
  - 예: "이세돌" → `lee-sedol`

### 슬러그 생성 알고리즘

1. 제목 소문자 변환
2. 특수문자 및 구두점 제거
3. 공백/연속 하이픈 → 단일 `-`
4. 선행/후행 하이픈 제거
5. 충돌 시 연도 또는 타입 접미사 추가

### 태그 컨벤션

- 소문자 kebab-case. 최소 1개 이상.
- 소스 타입 태그 필수: `article`, `paper`, `note`, `chat`
- 사람 이름 태그 사용 금지 (엔티티 페이지로 분리)

### 디렉터리별 접두사

| 디렉터리 | 규칙 | 예시 |
|---|---|---|
| `wiki/sources/` | 없음 | `attention-is-all-you-need.md` |
| `wiki/entities/` | 없음 | `andrej-karpathy.md` |
| `wiki/concepts/` | 없음 | `self-attention.md` |
| `wiki/synthesis/` | `synthesis-` 접두사 권장 | `synthesis-scaling-laws.md` |

슬러그 충돌 시 타입 접두사 추가: `concept-transformer.md` vs `entity-transformer-inc.md`

---

## 9. index.md 구조

`wiki/index.md`는 다음 고정 구조를 유지합니다. 에이전트는 구조를 변경하지 않고 각 섹션의 내용만 갱신합니다.

```markdown
---
title: "위키 마스터 카탈로그"
type: index
tags:
  - index
sources: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# 위키 마스터 카탈로그

> 마지막 갱신: YYYY-MM-DD | 총 소스: {N} | 총 페이지: {N}

---

## 최근 수집 소스

<!-- 가장 최근 항목이 맨 위. 최대 20개 표시. -->

| 날짜 | 제목 | 타입 | 태그 |
|---|---|---|---|
| YYYY-MM-DD | [[source-slug\|제목]] | article | tag1, tag2 |

---

## 소스 타입별 목록

### 아티클 ({N}개)

- [[source-slug]]: 한 줄 설명

### 논문 ({N}개)

- [[source-slug]]: 한 줄 설명

### 노트 ({N}개)

- [[source-slug]]: 한 줄 설명

### 채팅 ({N}개)

- [[source-slug]]: 한 줄 설명

---

## 개념 목록 ({N}개)

<!-- 알파벳/가나다 순 정렬 -->

- [[concept-slug]]: 한 줄 정의

---

## 엔티티 목록 ({N}개)

### 인물

- [[entity-slug]]: 소속 및 역할 한 줄 설명

### 조직

- [[entity-slug]]: 한 줄 설명

### 도구/제품

- [[entity-slug]]: 한 줄 설명

---

## 분석 페이지 목록 ({N}개)

- [[synthesis-slug]]: 한 줄 설명

---

## 태그 인덱스

### {tag-name}

- [[page-slug-1]], [[page-slug-2]]

---

## 통계

| 항목 | 수 |
|---|---|
| 전체 소스 | 0 |
| 아티클 | 0 |
| 논문 | 0 |
| 노트 | 0 |
| 채팅 | 0 |
| 개념 페이지 | 0 |
| 엔티티 페이지 | 0 |
| 분석 페이지 | 0 |
| 위키 총 페이지 | 0 |
```

---

## 10. 에이전트 행동 규칙

### 절대 금지 사항

1. `raw/` 디렉터리 내 파일 수정 또는 삭제 금지
2. `wiki/log.md`의 기존 항목 수정 금지
3. 사용자의 명시적 요청 없이 `wiki/synthesis/` 페이지 삭제 금지
4. YAML 프론트매터의 `created` 날짜 변경 금지

### 필수 준수 사항

1. 모든 작업 완료 후 반드시 `wiki/log.md`에 항목 추가
2. 페이지 내용 수정 시 반드시 `updated` 날짜를 오늘로 갱신
3. 새 링크 추가 시 대상 페이지의 역방향 링크도 업데이트
4. 불확실한 정보는 `<!-- TODO: 확인 필요 -->` 주석으로 표시
5. 소스 기반 내용과 에이전트 추론을 명확히 구분:
   - 소스 기반: 일반 문장
   - 에이전트 추론: `> [에이전트 추론]` 블록인용 접두사 사용

### 작업 완료 후 보고 형식

```
작업 완료 요약:
- 수행한 동작: {동작 목록}
- 생성된 페이지: {페이지 목록}
- 갱신된 페이지: {페이지 목록}
- log.md 기록: 완료
- 주의사항: {있을 경우}
```

---

---

## 11. 일별 노트(Daily Note) 워크플로

### 파일 위치 및 형식

- 경로: `wiki/daily/YYYY-MM-DD.md`
- 오늘 날짜 파일이 없으면 자동 생성합니다.

### 일별 노트 템플릿

```markdown
---
title: "YYYY-MM-DD 일별 노트"
type: daily
tags:
  - daily
sources: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# YYYY-MM-DD

## 오늘의 메모

<!-- 자유 형식. 생각, 아이디어, 할 일 등 -->

## 오늘 수집한 소스

<!-- ingest 시 자동으로 추가됨 -->

## 오늘 생성/갱신된 위키 페이지

<!-- 작업 시 자동으로 추가됨 -->

## 열린 질문

<!-- 나중에 탐구할 주제 -->
```

### 일별 노트 트리거

다음 상황에서 일별 노트를 자동으로 열거나 생성합니다:

1. **ingest 실행 시**: `## 오늘 수집한 소스` 섹션에 `[[source-slug]]` 추가
2. **새 wiki 페이지 생성 시**: `## 오늘 생성/갱신된 위키 페이지` 섹션에 추가
3. **사용자가 "오늘 노트", "daily", "일별"을 언급할 때**: 오늘의 파일 열기

### 주간 정리 (선택 옵션)

사용자가 "주간 정리" 또는 "weekly review"를 요청하면:
1. 최근 7일의 daily 노트를 읽습니다.
2. 반복 등장한 개념/엔티티를 파악합니다.
3. `## 열린 질문` 섹션의 미해결 항목을 수집합니다.
4. `wiki/synthesis/weekly-YYYY-WNN.md` 파일로 주간 요약을 생성합니다.

---

*이 파일(CLAUDE.md)은 위키 스키마의 신뢰 기준(source of truth)입니다.
위키 운영 정책을 변경하려면 사용자가 이 파일을 직접 수정하고 에이전트에게 재독 지시를 내려야 합니다.*
