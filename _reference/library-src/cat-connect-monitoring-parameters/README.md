# CAT Connect 등급별 제공 사항 · 모니터링 항목표 — 편집용 원본

배포 파일: `/files/library/cat-connect-monitoring-parameters.pdf` (자료실 > 기술 자료). 이 폴더는 배포에서 제외됩니다(`.vercelignore`).

- `sheet.html` — 인쇄용 원본 (A4 2쪽). 표의 행을 직접 고칩니다.
- `logo-crop.png` — 머리글 로고 (`img/main/logo.jpg`의 여백을 잘라 낸 것).

## 내용 기준
- HAEIN의 「CAT Connect 엔진 및 발전기 원격 관리 시스템」 안내 자료 기준, 2026년 12월 정리. 모니터링 항목 48개와 등급 표시는 그 자료 4쪽과 대조했습니다.
- 넣지 않는 것: 프로모션(무료 적용) 문구, 비용, QR, HAEIN 계정 화면. HAEIN 원본 팜플렛은 사이트에 올리지 않습니다.
- 등급 내용이 바뀌면 이 PDF와 `/services/maintenance/`의 CAT Connect 섹션(표·항목 목록)을 함께 고칩니다.

## 다시 만들기
1. `sheet.html`을 고칩니다.
2. Chrome에서 `sheet.html`을 열고 인쇄 → "PDF로 저장". 용지 A4, 여백 "없음", "배경 그래픽" 켬. 2쪽인지 확인합니다.
3. 저장한 파일로 `files/library/cat-connect-monitoring-parameters.pdf`를 덮어씁니다.
4. `resources/library/files.json`에서 이 자료의 `size`·`date`를 고칩니다.
