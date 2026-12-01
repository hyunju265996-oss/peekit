# PeeKit 가이드 · 다운로드

바탕화면 가장자리에 책갈피처럼 붙는 메모지 + AI 비서 캐릭터, PeeKit의 소개·체험·다운로드 사이트예요.

- 사이트: https://hyunju265996-oss.github.io/peekit/
- 전체 웹 미리보기: https://hyunju265996-oss.github.io/peekit/preview.html
- 설치 파일: https://github.com/hyunju265996-oss/peekit/releases
- 원본 코드: https://github.com/forethinkfi/HK06_mikangscone

## 구성

- `index.html`: 앱 소개, 브라우저에서 해 보는 6단계 체험(책갈피 열기 → 메모 → 날짜로 알람 → 스티커 → 접기 → 캐릭터), 캐릭터 6종 소개, 다운로드, 자주 묻는 질문
- `assets/parse.js`: 앱과 같은 한국어 날짜 인식기 (원본 `src/parse.js` 복사본)
- `assets/chars/*.webp`: 캐릭터 이미지 (원본 `src/perched`, `src/themes/coral`)
- `.github/workflows/copy-release.yml`: 팀 저장소 릴리스 설치 파일을 이 저장소 릴리스로 복사 (Actions에서 직접 실행)

## 분석 (GTM-T6H3QJKZ → GA4 G-XZ4T3N56WM)

페이지가 dataLayer로 보내는 이벤트예요. GTM에서 같은 이름의 맞춤 이벤트 트리거와 GA4 이벤트 태그를 만들어야 GA4에 기록돼요.

| 이벤트 | 값 | 언제 |
| --- | --- | --- |
| `peekit_download` | os, kind, version | 다운로드 버튼 클릭 |
| `preview_open` | 없음 | 전체 웹 미리보기 링크 클릭 |
| `web_tutorial_start` | 없음 | 체험 첫 동작 |
| `web_tutorial_step` | step, step_index | 체험 단계 완료 (open, write, alarm, sticker, fold, character) |
| `web_tutorial_complete` | 없음 | 6단계 모두 완료 |
| `character_select` | character | 체험에서 캐릭터 선택 |
