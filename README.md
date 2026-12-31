# SMC 신규 소비자 안내사항

SMC 신규 소비자에게 보내는 안내 페이지입니다. `index.html` 하나와 `pages/`(화면에 보이는 이미지), `files/`(원본 다운로드 파일)로 이루어진 정적 페이지입니다.

## 구조

```
index.html          페이지 본문 (CSS·JS 포함, 외부 라이브러리 없음)
pages/              PDF·한글·한컴셀을 이미지로 바꾼 파일과 사진
files/              원본 다운로드 파일 (PDF·HWP·CELL·XLSX·JPG)
build/              이 페이지를 다시 만들 때 쓰는 스크립트 (배포에는 필요 없음)
```

## 구성

- 상단: 제목, 상담시간 배지, 안내 문구
- `사장님 안내사항` (다크 + 골드 카드, 필독 배지) → 누르면 안내 이미지가 펼쳐집니다.
- 본문 01~08: 뮬 메뉴얼 / 홍보물 관리 및 상담방법 / 공사 중 방문 안내 / 사업자등록증 발급 예시 / 스마트 플레이스 등록방법 / SMC 종이 계약서 / 보증금 안내 문구 / 학생 안내 사항
- 본문 09~10: 도어락 마스터키 설정 관련(시스템도어 유니코 330N · 방화문 싱크 SM-500, 사용설명서 PDF 다운로드 버튼 포함) / CCTV 설정방법(Hik-Connect 앱 연결) — 사진 없이 단계별 텍스트 카드
- 본문 11~14: A/S 지침(태영디자인 A/S 안내 바로가기 링크) / 기업용 인터넷 가입 전화번호 / 아정당 정수기 가입 전화번호 / 화재보험 가입 전화번호 (누르면 전화가 걸리는 번호 카드)
- `SMC 홈페이지 사용방법`: 홈페이지 바로가기 링크와 1~9번 매뉴얼, 4번 `전자계약서 수정 방법`(지점 계약서 관리 화면)
- 하단: 상담시간, 명함 이미지(누르면 크게 보기)

모든 항목은 `<details>`/`<summary>`로 만들어져 자바스크립트가 꺼진 환경에서도 열립니다. 각 항목 위·아래에 원본 파일 다운로드 버튼이 있습니다.

## 배포

GitHub 저장소를 만든 뒤 아래 두 줄이면 끝입니다.

```sh
git remote add origin https://github.com/<계정>/smc-new.git
git push -u origin main
```

GitHub Pages를 쓸 경우 저장소 Settings → Pages에서 Branch를 `main`, 폴더를 `/ (root)`로 지정하면 `https://<계정>.github.io/smc-new/` 에서 열립니다.

## 파일을 바꿀 때

`build/render.py`가 `attachments/`의 원본을 `pages/`·`files/`로 다시 만들고, `build/gen.py`가 `index.html`을 다시 씁니다. `build/verify.py`는 로컬 서버를 띄워 모든 이미지·다운로드 링크와 모바일/PC 화면을 확인합니다.

```sh
python3 build/render.py
python3 build/gen.py
python3 build/verify.py
```

## rooms/ — 16개 지점 공실 안내 (채팅형)

`rooms/index.html`은 SMC음악연습실 16개 지점의 공실을 채널톡처럼 대화형으로 안내하는 페이지입니다. 외부 API·서버·결제 없이 단일 HTML과 `rooms/floorplans/`(도면 19장(16개 지점 전원) + 썸네일)만으로 동작합니다.
- 주소: https://k7yzctk825-ship-it.github.io/smc-new/rooms/
- 원본 빌드: `/workspace/smc-16-rooms/build.py` · `template.html` (시트 `channel_works_16_final.json` → `index.html`)

## calc/ — SMC 수익률 계산기 (공개 웹페이지)

`calc/index.html`은 음악연습실 도면 기반 수익률 계산기(V3)를 휴대폰·PC에서 링크만 열면 바로 쓰도록 단일 HTML로 다시 만든 페이지입니다. 외부 라이브러리·서버 없이 동작합니다.
- 주소: https://k7yzctk825-ship-it.github.io/smc-new/calc/
- 도면 PDF·이미지 첨부 → 파일명으로 도면 제목 자동 변경, 제목 옆에 평당 단가(배수) 실시간 표시
- 방별 치수·대여료(창문/기둥/삼각 토글), 치수 일괄 붙여넣기, 월 고정지출, KPI·보고서 미리보기
- 지점별 저장함(브라우저 localStorage `proj_<id>` 키) — 링크를 연 사람의 브라우저에 각자 저장됩니다
- 보고서 PDF 저장/인쇄(A4 레이아웃, `window.print()`·파일명 자동), CSV 다운로드, 카톡 요약 복사
