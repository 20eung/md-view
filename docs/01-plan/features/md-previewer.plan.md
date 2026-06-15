# md-previewer Planning Document

> **Summary**: 마크다운 코드를 실시간으로 입력하고 렌더링 결과를 미리볼 수 있는 순수 프론트엔드 정적 웹 사이트
>
> **Project**: mdviewer
> **Version**: 0.1.0
> **Author**: 20eung
> **Date**: 2026-06-15
> **Status**: Done

---

## Executive Summary

| Perspective | Content |
|-------------|---------|
| **Problem** | 마크다운 코드를 작성하면서 즉시 렌더링 결과를 확인하기 어렵고, 별도 브라우저 탭이나 도구를 열어야 하는 번거로움이 있다 |
| **Solution** | 좌우 분할 레이아웃으로 왼쪽에 코드 에디터, 오른쪽에 실시간 미리보기를 제공하는 단일 HTML 파일 기반 정적 사이트 구현 |
| **Function/UX Effect** | 타이핑 즉시(debounce 300ms) 미리보기 갱신, 라인 번호 표시, 양쪽 창 복사 버튼으로 워크플로우 마찰 최소화 |
| **Core Value** | 설치/서버 없이 브라우저만으로 즉시 사용 가능한 마크다운 프리뷰어 — 외부 의존성 제로 |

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

### 1.1 Purpose

마크다운 코드를 입력하는 즉시 오른쪽 패널에서 렌더링 결과를 실시간으로 확인할 수 있는 브라우저 기반 도구를 제공한다. 백엔드 없이 단일 HTML 파일로 동작한다.

### 1.2 Background

htmlviewer(HTML 실시간 미리보기)와 동일한 구조·UX를 사용하되, 마크다운 전용으로 특화한다. 인라인 경량 파서로 외부 의존성 없이 단일 파일 원칙을 유지한다.

---

## 2. Scope

### 2.1 In Scope

- [x] 왼쪽 패널: textarea 기반 마크다운 코드 에디터 (라인 번호 표시)
- [x] 오른쪽 패널: iframe srcdoc 기반 실시간 마크다운 렌더링
- [x] 실시간 업데이트: 타이핑 시 debounce 300ms 적용
- [x] 왼쪽 패널 복사 버튼: 마크다운 원문 전체 클립보드 복사
- [x] 오른쪽 패널 복사 버튼: 렌더링된 HTML 소스 복사
- [x] 외부 의존성 없는 순수 바닐라 JS + CSS 구현
- [x] 단일 HTML 파일로 배포 가능
- [x] GitHub-style 타이포그래피 스타일 적용

### 2.2 Out of Scope

- 문법 하이라이팅 (CodeMirror/Monaco 등 라이브러리 미사용)
- GFM 테이블 렌더링
- 체크박스 목록 (`- [x]`)
- 저장/불러오기 기능
- 공유 URL 기능
- 반응형 모바일 레이아웃 (데스크탑 중심)

---

## 3. Requirements

### 3.1 Functional Requirements

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-01 | 왼쪽 패널에 라인 번호가 표시되는 마크다운 코드 에디터 제공 | High | Done |
| FR-02 | 에디터 입력 시 debounce 300ms 후 오른쪽 iframe 자동 갱신 | High | Done |
| FR-03 | 인라인 마크다운 파서로 HTML 변환 후 iframe srcdoc에 주입 | High | Done |
| FR-04 | 왼쪽 패널 상단에 "복사" 버튼 — 마크다운 원문 복사 | High | Done |
| FR-05 | 오른쪽 패널 상단에 "복사" 버튼 — 렌더링된 HTML 소스 복사 | High | Done |
| FR-06 | 복사 성공 시 버튼 텍스트가 "복사됨!" 으로 잠시 변경되는 피드백 | Medium | Done |
| FR-07 | 에디터와 미리보기 창의 높이가 화면 전체를 채우는 레이아웃 | Medium | Done |
| FR-08 | 초기 로드 시 샘플 마크다운 코드가 에디터에 미리 입력되어 있음 | Low | Done |

### 3.2 Non-Functional Requirements

| Category | Criteria | Measurement Method |
|----------|----------|-------------------|
| Performance | 타이핑 후 300ms 이내 미리보기 갱신 | 브라우저 개발자 도구로 확인 |
| Portability | 단일 HTML 파일로 배포 가능 | 파일 하나로 브라우저 열기 테스트 |
| Compatibility | Chrome, Firefox, Safari 최신 버전 지원 | 각 브라우저 수동 테스트 |
| Accessibility | 복사 버튼에 aria-label 제공 | 마크업 검사 |

---

## 4. Success Criteria

### 4.1 Definition of Done

- [x] FR-01~FR-08 모든 기능 구현 완료
- [x] 단일 HTML 파일로 브라우저에서 바로 열어 동작 확인
- [x] 복사 버튼 클릭 시 클립보드에 내용 저장 확인
- [x] 라인 번호가 스크롤과 동기화되어 올바르게 표시됨

### 4.2 Quality Criteria

- [x] 외부 CDN 또는 라이브러리 의존성 없음
- [x] 단일 파일 구조 유지 (index.html 하나)
- [x] GitHub-style 미리보기 스타일 적용

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 0.1 | 2026-06-15 | 초기 작성 | 20eung |
