# 2026-12-04 두 에이전트 작업 통합 개발기

## 통합 승인 및 원본 보존
사용자가 두 에이전트의 작업을 모두 손실 없이 병합하고 열린 PR을 정리하며 기존 Cloudflare 운영 도메인에서 프로젝트별 경로를 제공하도록 지시했다.
- 공통 시작점: 2fb7ea8a3d09aee87447e8c30a88ea85189d8e95c28f4797cfc5cfd8f1f6ca91
- 동적 런처 원본: 6111f1eae5d2347a55c3f99af7fa8b2f670db55ed7fd9255ba8322a3514bbe69 (PR #1)
- 하루결 원본: 0ea4ba1ae8254a75338c80e614cb630925e015a13f297954b2893058608d9175 (PR #2)
- 변경 경로 교집합은 site/index.html 한 개. PR #1의 런처를 기반으로 PR #2의 폴더 및 단계 기본 링크를 Octocat SVG와 함께 복원한다. 두 부모가 있는 통합 커밋으로 원래 이력을 보존한다. 하루결의 변경된 27개 중 site/index.html 외 파일은 원래 blob으로 복사한다.

## 주소와 UX
정식 프로젝트 주소 /harugyeol/ (프로젝트 시안 선택)와 /harugyeol/stage-1.html, /harugyeol/stage-2.html. 실험용 /하루결은 URL 인코딩 여부와 관계없이 정식 영문 경로로 정규화하도록 Pages _redirects와 정적 별칭 폴더의 안전한 fallback을 구성한다. alias는 동적 목록에서 제외한다. 하루결 index는 별도의 시안으로 세지 않으며, 두 단계와 프로젝트 열기 링크를 별도로 제공한다. GitHub API 실패 시에도 체크인된 코레일 및 하루결 링크가 남는다. 기존 코레일 코드, HWPX, 캡처 10장, 기존 개발기, 프롬프트, Next.js 소스는 삭제하지 않는다.

## 배포 원칙
GitHub Actions 및 Vercel을 사용하지 않는다. 기존 Cloudflare Pages 프로젝트의 Git checkout에서 확인된 64자리 SHA 참조 오류에 대비해 정확한 main tree의 site 파일을 직접 업로드한다. 최종 배포와 브라우저 검증 결과는 후속 기록으로 추가한다.
