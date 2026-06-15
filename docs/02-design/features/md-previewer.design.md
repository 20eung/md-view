# md-previewer Design Document

> **Summary**: 마크다운 코드를 실시간으로 입력하고 렌더링 결과를 미리볼 수 있는 단일 HTML 파일 기반 정적 사이트
>
> **Project**: mdviewer
> **Version**: 0.1.0
> **Author**: 20eung
> **Date**: 2026-06-15
> **Status**: Done
> **Planning Doc**: [md-previewer.plan.md](../01-plan/features/md-previewer.plan.md)

---

## Context Anchor

| Key | Value |
|-----|-------|
| **WHY** | 마크다운 코드 작성 중 즉시 렌더링 결과 확인이 필요함 — 별도 도구 없이 브라우저만으로 해결 |
| **WHO** | 마크다운을 직접 작성하거나 붙여넣기하여 빠르게 확인하려는 개발자/블로거 |
| **RISK** | 자체 구현 파서는 엣지 케이스 처리가 완전하지 않을 수 있음 |
| **SUCCESS** | 단일 HTML 파일로 배포 가능, 타이핑 300ms 내 미리보기 갱신, 복사 버튼 동작 |
| **SCOPE** | Phase 1: 기본 에디터+미리보기 레이아웃 / Phase 2: 복사 버튼 + UX 개선 |

---

## 1. Overview

### 1.1 Design Goals

- 외부 라이브러리 없이 순수 바닐라 JS + CSS만으로 모든 기능 구현
- 단일 index.html 파일로 배포 가능한 구조 유지
- 라인 번호와 textarea 스크롤이 항상 동기화되는 안정적 에디터 구현
- 인라인 경량 마크다운 파서로 GitHub-style 렌더링

### 1.2 Design Principles

- **단일 파일 원칙**: 모든 CSS와 JS는 index.html 인라인으로 작성
- **스크롤 동기화**: 라인 번호 div와 textarea의 scrollTop을 동기화하여 일관성 유지
- **Graceful Degradation**: navigator.clipboard 미지원 시 execCommand 폴백

---

## 2. Architecture

### 2.1 Component Diagram

```
index.html
  +-- <style>          CSS 인라인 (레이아웃, 에디터, 미리보기 스타일)
  +-- <body>
        +-- .app-header        상단 타이틀 바
        +-- .panels            좌우 분할 (flexbox)
              +-- .editor-panel      왼쪽 패널
              |     +-- .panel-header  패널 헤더 (제목 + 복사 버튼)
              |     +-- .editor-wrapper
              |           +-- .line-numbers   라인 번호 div
              |           +-- textarea#editor  코드 입력
              +-- .resizer           드래그 구분선
              +-- .preview-panel     오른쪽 패널
                    +-- .panel-header  패널 헤더 (제목 + 복사 버튼)
                    +-- iframe#preview  렌더링 영역
  +-- <script>         JS 인라인 (파서, debounce, 라인번호, 복사, 초기화)
```

### 2.2 Data Flow

```
사용자 타이핑
  -> textarea 'input' 이벤트
  -> debounce(300ms)
  -> parseMarkdown(textarea.value)   <- 마크다운 -> HTML 변환
  -> wrapHtml(parsedHTML)            <- GitHub-style CSS 래핑
  -> iframe.srcdoc = wrappedHtml
  -> updateLineNumbers()
      -> textarea 줄 수 계산
      -> .line-numbers 내용 업데이트
      -> scrollTop 동기화
```

### 2.3 Markdown Parser 설계

```javascript
// 처리 순서 (블록 파싱 -> 인라인 파싱)
parseMarkdown(md)
  -> 코드 블록 (```) 우선 처리 (인라인 파싱 제외)
  -> 수평선 (---) 처리
  -> 제목 (#~######) 처리
  -> 인용구 (>) 처리 (재귀 호출)
  -> 순서 없는 목록 (- / * / +)
  -> 순서 있는 목록 (1.)
  -> 단락 (<p>) 처리

parseInline(text)
  -> 인라인 코드 (`code`)
  -> 굵게+기울임 (***text***)
  -> 굵게 (**text**)
  -> 기울임 (*text*)
  -> 취소선 (~~text~~)
  -> 이미지 (![alt](url))
  -> 링크 ([text](url))
```

---

## 3. UI/UX Design

### 3.1 Screen Layout

```
+--------------------------------------------------------------+
|  Markdown Previewer                               타이틀 바  |
+------------------------------+--+---------------------------+
|  Markdown 에디터     [복사]  |  |  미리보기          [복사] |
+---+--------------------------+  +---------------------------+
| 1 | # 제목                   |<>|  <h1>제목</h1>            |
| 2 |                          |  |                           |
| 3 | **굵게** *기울임*         |  |  <strong>굵게</strong>    |
| 4 | - 항목 1                  |  |  <ul><li>항목 1</li></ul> |
|   | (스크롤)                  |  |                           |
+---+--------------------------+--+---------------------------+
                             드래그
```

### 3.2 Preview Wrapper Style

미리보기 iframe 내부에 GitHub-style CSS를 주입하여 렌더링:

- `body`: max-width 800px, padding 32px, 시스템 폰트
- `h1`, `h2`: 하단 border 구분선
- `pre > code`: 배경색 + 테두리 + 모노스페이스 폰트
- `blockquote`: 좌측 4px 실선 + 연한 텍스트 색상

---

## 4. Security Considerations

- textarea 입력값을 parseMarkdown()으로 변환 시 `escapeHtml()` 적용 — XSS 방지
- 코드 블록 내용은 escapeHtml() 처리 후 삽입
- iframe srcdoc 격리로 메인 페이지 DOM 영향 없음
- 외부 CDN, 서드파티 스크립트 없음

---

## 5. Coding Conventions

### 5.1 Naming

| 대상 | 규칙 | 예시 |
|------|------|------|
| 함수 | camelCase | `parseMarkdown()`, `updatePreview()` |
| CSS 클래스 | kebab-case | `.editor-panel`, `.line-numbers` |
| ID | camelCase | `#editor`, `#preview` |
| 상수 | UPPER_SNAKE_CASE | `DEBOUNCE_DELAY`, `COPY_FEEDBACK_MS` |

### 5.2 Script 구조

```
// --- Utilities ---
function debounce(fn, delay)
async function copyToClipboard(text)
function showCopiedFeedback(btn)

// --- Markdown Parser ---
function escapeHtml(str)
function parseInline(text)
function parseMarkdown(md)
function wrapHtml(bodyContent)

// --- Core Logic ---
function updateLineNumbers()
function updatePreview()

// --- Event Handlers ---
function onEditorInput()
function onEditorScroll()
async function onCopyEditorClick()
async function onCopyPreviewClick()

// --- Resizer ---
function initResizer()

// --- Init ---
function init()
document.addEventListener('DOMContentLoaded', init)
```

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 0.1 | 2026-06-15 | 초기 작성 | 20eung |
