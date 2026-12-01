# PeeKit 다운로드

바탕화면 가장자리에 책갈피처럼 붙는 메모지 + AI 비서 캐릭터, PeeKit 다운로드 페이지예요.

- 다운로드: https://hyunju265996-oss.github.io/peekit/
- 웹 미리보기: https://hyunju265996-oss.github.io/peekit/preview.html
- 설치 파일: https://github.com/hyunju265996-oss/peekit/releases
- 원본 코드: https://github.com/forethinkfi/HK06_mikangscone

GTM(GTM-T6H3QJKZ) 웹 컨테이너만 설치돼 있어요. GA4(G-XZ4T3N56WM) 연결과 다운로드 이벤트 전송은 GTM 관리 화면에서 설정해요. 다운로드 버튼을 누르면 dataLayer에 `peekit_download` 이벤트(os, kind, version)가, 웹 미리보기 링크를 누르면 `preview_open` 이벤트가 들어가요.
