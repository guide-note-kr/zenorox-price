# 제노록스 가격 SEO 원페이지 — 배포 방법

- 예상 URL: `https://guide-note-kr.github.io/zenorox-price/`
- 저장소: `guide-note-kr/zenorox-price` (Public)
- 구성: `index.html` · `robots.txt` · `sitemap.xml` (외부 이미지·스크립트 0개, 단일 HTML)

## 0. 홍보 링크 (반영 완료)
CTA 2곳(하단 메인 CTA 버튼 + 모바일 하단 고정 바) 모두 리플알바 제노록스 전용 홍보 링크 `https://replyalba.com/pt/GdPqh2VirX`로 반영되어 있습니다.
(`target="_blank" rel="nofollow sponsored noopener"` 유지)

## 1. 저장소 만들기 (사용자)
GitHub에서 `guide-note-kr` 계정으로 **빈 Public 저장소** `zenorox-price` 1개를 만듭니다. (README·.gitignore 추가 체크 해제)
Pickle GitHub 앱이 새 저장소에 접근할 수 있도록 `https://github.com/apps/pickle/installations/new` 에서 `All repositories` 로 범위를 넓혀 주세요.

## 2. 푸시 (이 폴더에서)
```
cd downloads/zenorox-price-guide
git push -u origin main
```
(`main` 브랜치로 초기 커밋과 origin 원격은 이미 설정되어 있습니다. `qa/` 폴더는 `.gitignore`로 제외됩니다.)

## 3. GitHub Pages 활성화
저장소 → Settings → Pages → Build and deployment
- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)` → Save

## 4. 확인
- `https://guide-note-kr.github.io/zenorox-price/` HTTP 200
- `https://guide-note-kr.github.io/zenorox-price/robots.txt`, `.../sitemap.xml` HTTP 200
- Google Search Console에 `sitemap.xml` 제출
  (사이트 `<head>`에 기존 소유권 확인 메타태그 `gSHnHqK6jWGvQcONw7uMDqpjlYT5AGxXFYy00ISs0lw` 포함 → 같은 계정의 URL 접두어 속성으로 바로 등록 가능)

## 규정 체크 (리플알바 idx=1477)
- CTA 2곳 모두 `target="_blank" rel="nofollow sponsored noopener"` · `https://replyalba.com/pt/GdPqh2VirX`
- 금지어 0건: `무료체험`·`공짜`·`최저가`·`무료신청`, `복용`·`약`·`치료`·`예방`, 질병명, `부모님 선물`·`효도`, `의사랑 상의`, `사기`·`부작용`, 타사명·타사제품 비교
- 2026-12-30 사용자 지시(`"제노록스 무료상담의 무료는 상관없어 수정해"`)로 `무료`·`무료상담` 허용, `유선`·`유선상담` 표현은 0건으로 전부 제거
- 가격 숫자 직접 명시 0건 (`80만원 상당` 등 금액 표기 없음)
- 옛 본문의 `침향환 증정`·`10% 할인` 미사용 (현재 라이브 랜딩에 없음)
- 필수기재 포함: `㈜에픽스에이치앤엘`, `제조사 (주)상상바이오`, `(주)삼성제약과의 R&D 협력`, `[2026년 대한민국 혁신성장 벤처기업]`
- 제휴 고지 하단 메인 CTA 버튼 아래 1곳만
- 모바일 고정 바 문구: 굵은 제목 `1:1 비공개 이벤트가격 상담신청` / 작은 글씨 `1:1 비공개 무료상담`
