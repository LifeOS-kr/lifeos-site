# LifeOS 공식 홈페이지

🌐 https://www.lifeos.ai.kr · 문의 tivikid@naver.com

생애 기반 맞춤형 시니어 케어 플랫폼 **LifeOS** 의 공식 홈페이지입니다.

| 경로 | 내용 |
|---|---|
| `/` ([index.html](index.html)) | 공식 홈페이지 — 멀티모달 입력기 · 인물 매트릭스→질문지 초안 · 질문뱅크 · 4채널 인터뷰(대면/비대면/돌봄로봇/카톡) · 회상 자서전 + 복지관용 프로파일 · 질문뱅크 업데이트 |
| `/demo/` | **LifeOS Profile 데모** — 대시보드 · 멀티모달 입력 · 인물 매트릭스→질문지 · 인터뷰 추출 · 검수 · LifeOS Profile · 생애돌봄데이터 연동 · 질문뱅크 · 회상 자서전 (예시 데이터) |
| `/assets/` | 로고(LifeOS, 당신 삶의 이야기) · 파비콘 |
| `/lifeos/` | LifeOS — 자서전 집필 지원 OS 소개 |
| `/lifeos/lifeos-demo/` | 인터뷰 코파일럿 데모 (자료수집→인물진단→질문지) |
| `/lifecareos/` | Life CareOS — Private AI 돌봄 운영체제 소개 |
| `/lifecareos/app.html` | Life CareOS 운영 콘솔 데모 |

> 그 밖의 프로젝트·데모(영서전 MZZ, Pet Lifebook, BriefOS 등)는 [`LifeOS-kr/projects`](https://github.com/LifeOS-kr/projects) → https://lifeos-kr.github.io/projects/ 에서 관리합니다.

## 배포 (GitHub Pages)

1. Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)`
2. Custom domain: `www.lifeos.ai.kr` (저장소의 `CNAME` 파일과 동일) → **Enforce HTTPS** 체크
3. 도메인 DNS
   - `www` CNAME → `lifeos-kr.github.io`
   - `@` (lifeos.ai.kr) A → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

순수 정적 HTML이라 빌드 과정이 없습니다. 파일을 고쳐 `main` 에 올리면 1~2분 뒤 반영됩니다.
