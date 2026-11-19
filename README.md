# 개발 기록 | Developer Journal

개발하면서 구현한 기능, 해결한 문제, 새롭게 익힌 내용을 기록합니다. **매일은 짧게 기록하고, 재사용할 만한 문제 해결 과정은 별도로 정리**합니다.

## 목차
- [대표 사례](#대표-사례)
- [날짜별 개발 일지](#날짜별-개발-일지)
- [미해결 문제](#미해결-문제)
- [기록 방식](#기록-방식)

## 대표 사례

| 주제 | 무엇을 했나 | 근거 |
| --- | --- | --- |
| **AI Maze Evolution 웹 전환** | Matplotlib 기반 시뮬레이터를 React·FastAPI·WebSocket 구조로 확장 | [11월 18일 일지](daily/2026/11/2026-11-18.md) · [PR #19](https://github.com/AI-Maze-Evolution/AI-Maze-Evolution/pull/19) |
| **강화학습 시각화·UI 품질 개선** | SVG 벽 렌더링, `move_wall`, 한국어 UI 및 CI 수정 | [11월 18일 일지](daily/2026/11/2026-11-18.md) · [PR #28](https://github.com/AI-Maze-Evolution/AI-Maze-Evolution/pull/28) |
| **ICN YOLO 확장 설계** | YOLO용 DB 테이블, 카메라 식별자, WebSocket 연동 구조 검토 | [11월 11일 일지](daily/2026/11/2026-11-11.md) |

> 위 사례는 구현·병합이 확인된 내용과 설계·검토 단계의 내용을 구분하여 기록합니다.

## 날짜별 개발 일지

### 2026년 11월
- [11월 18일 — AI Maze Evolution 웹 전환·인터페이스 통합](daily/2026/11/2026-11-18.md)
- [11월 11일 — ICN My Station YOLO 확장 구조 검토](daily/2026/11/2026-11-11.md)

## 미해결 문제
- [Issue #1 — `agents.solver` 모듈 오류 및 실제 엔진 통합 검증](https://github.com/donacana/developer-journal/issues/1) — **Open**, 해결 검증 대기

## 기록 방식
- **Daily** (`daily/YYYY/MM/YYYY-MM-DD.md`): 오늘의 핵심 3줄, 작업·증거 링크, 남은 일
- **Weekly** (`weekly/YYYY/`): 주간 주요 성과와 다음 주 계획 (작성 시 추가)
- **Troubleshooting** (`troubleshooting/`): 재현 → 원인 → 시도 → 수정 → 검증을 확인한 뒤 사례화
- **TIL** (`til/`): 학습한 개념과 직접 확인한 예시
- **Issues**: 해결되지 않은 오류, 개선할 기능과 후속 검증을 추적

### 태그 사용 기준
- `bug`: 오류와 재현·수정 내역
- `rule`: **실제로 추가한** 린트 규칙, CI 검사, 자동 품질 관리 조치
- `decision`: 기술 선택의 배경과 대안

`rule`은 단순 제안만 한 작업에 붙이지 않고, 규칙 파일·CI 워크플로·PR 같은 구현 근거를 함께 남깁니다.
