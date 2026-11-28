# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

할 일 관리 앱(하루 10~20개를 챙기는 개인용, 컴퓨터 브라우저)이다. `index.html`은 2단계(기능)까지 되어 있고 디자인은 아직 없다. 문서와 화면 문구는 한국어로 쓴다.

- [PRD.md](PRD.md): 기능(F1~F7), 데이터, 화면, 범위 밖, 완료 기준. 동작의 기준 문서다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 4단계. 한 단계의 확인 항목을 모두 통과한 뒤 다음 단계로 넘어간다.

## 실행과 확인

빌드, 린트, 자동 테스트 도구가 없다. `index.html`을 브라우저에서 직접 연다.

```bash
open index.html
```

확인은 브라우저에서 손으로 한다. 항목은 STEPS.md의 단계별 확인 목록과 PRD.md 8번 완료 기준이다.

## 구조와 제약

- 앱 전체가 `index.html` 하나다(HTML, `<style>`, `<script>`). 파일을 나누거나 외부 라이브러리, 빌드 도구, 서버를 추가하지 않는다. `file://`로 열어도 동작해야 한다.
- 저장소는 localStorage 키 `todos` 하나이며 `{ id, text, category, done }`의 JSON 배열이다. 추가·삭제·체크·수정 때마다 저장하고, 데이터가 없거나 깨졌으면 빈 목록으로 시작한다.
- `category` 저장 값은 `work` / `personal` / `study`, 화면 표시는 업무 / 개인 / 공부다. 카테고리는 고정이다.
- 필터 선택은 목록 표시와 추가용 카테고리 선택에만 영향을 준다. 진행률은 항상 전체 데이터로 계산한다. 필터는 저장하지 않는다.

## 놓치기 쉬운 동작

- 추가·삭제·필터 변경은 `render()`로 목록을 다시 그리지만, 체크와 글자 수정은 그 항목만 바꾼다. 수정 저장(blur) 때 다시 그리면 바깥에서 누른 체크박스나 [삭제]의 클릭이 사라진다.

- 한글 조합 중 Enter로 추가나 수정 저장이 두 번 일어나지 않게 한다.
- 더블클릭 수정에서 Enter와 바깥 클릭(blur)은 저장, Esc는 취소다. Enter·Esc 뒤에 따라오는 blur가 다시 저장하지 않게 한다. 빈 내용이면 원래 글자를 유지한다.
- 사용자가 입력한 글자는 HTML로 해석하지 않는다(`textContent` 사용).
- 360px 폭에서 가로 스크롤이 없어야 한다.
