# 에콰도르 선교 소식지 (mission-letter)

GitHub Pages로 운영하는 선교 소식지 아카이브입니다.
🔗 https://ppappacho.github.io/mission-letter/

## 📁 폴더 구조 (회차별 정리 규칙)

mission-letter/ ├── index.html ← 메인 목차 페이지 (각 회차로 연결) ├── README.md ├── _template/ │ └── index-template.html ← 새 회차를 만들 때 복사해서 쓰는 템플릿 └── issues/ ← 회차 폴더 (호수별로 하나씩) ├── 21st-2026-09/ ← 제21호 (2026년 9월) │ ├── index.html ← 21호 본문 페이지 │ └── (21호에서 쓰는 이미지 전부) └── 22nd-2026-12/ ← 제22호 (2026년 12월) ├── index.html └── logo_11.png, logo_22.png (예비용)

Copy
### 규칙 3가지
1. **한 호 = 한 폴더**: `issues/호수-연도-월/` 폴더를 만들고 그 호의 `index.html`과 이미지를 **전부 같은 폴더**에 넣습니다.
2. **이미지는 상대경로 참조**: `index.html` 안에서는 `src="1_1.jpg"` 처럼 파일명만 씁니다.
3. **메인 목차에 카드 추가**: 새 호를 올릴 때마다 루트의 `index.html` 목차 맨 위에 링크 카드를 추가합니다.

## 🆕 다음 호(23호) 만들기 — GitHub 웹에서 바로 하기

1. `issues/` 폴더로 들어가 **Add file → Create new file** → 파일명에 `23rd-2027-03/index.html` 입력 (폴더 자동 생성)
2. `_template/index-template.html` 내용 전체를 복사해 붙여넣고 `[ ]` 부분(호수, 제목, 날짜, 본문)을 채웁니다. → **Commit changes**
3. 만들어진 `23rd-2027-03` 폴더로 들어가 **Add file → Upload files** 로 사진을 올립니다. (이미지 참조는 `src="사진파일명.jpg"`)
4. 루트 `index.html` 을 **✏️** 로 편집:
   - `<!-- ▼▼ 새 호는 이 아래에 추가 ▼▼ -->` 바로 아래에 기존 카드 블록을 복사해 붙여넣고 링크·호수·제목·날짜를 23호로 수정
   - 아래 22호 카드의 `<span class="badge">최신호</span>` 를 `<span class="badge-old">지난 소식</span>` 으로 변경
5. 커밋하면 1~2분 후 GitHub Pages에 자동 반영됩니다.

## ✅ 새 호 추가 시 체크리스트

- [ ] 폴더명이 규칙에 맞는가 (`issues/23rd-YYYY-MM/`)
- [ ] 그 호의 이미지가 전부 그 폴더 안에 있는가
- [ ] 이미지 경로가 파일명(상대경로)인가 (`src="/..."` 처럼 쓰면 깨집니다)
- [ ] 메인 `index.html` 목차 맨 위에 새 카드를 추가했는가
- [ ] 이전 호의 `최신호` 배지를 `지난 소식` 으로 바꿨는가
