# 2026-12-04 하루결 1·2단계 개발기

## 과제 범위
식단·운동·체중 기록 앱. 이름은 하루결, 카피는 가볍게 기록하는 오늘. 1단계는 최소 프롬프트의 입력 폼, 2단계는 기능을 유지하며 시각적 위계와 빠른 기록을 개선했다. 3단계 이상은 진행하지 않는다.

## 설계
- 1단계: 끼니 선택, 직접 음식 입력, 운동 종류 및 시간, 체중 입력 후 저장과 기록 목록.
- 2단계: 오늘 요약, 끼니 카드, 빠른 기록 칩과 최근 항목, 운동·체중 카드, 인라인 입력, 삭제 후 실행 취소. 과거 날짜 조회/기록. 화면 이동 없이 로컬 저장.
- #05ad43, 흰색, 검정, 회색, 민트. 44px 터치 목표, 명시적 텍스트/아이콘, 다크 모드 및 모션 감소 설정. Pretendard GOV CDN을 우선 사용한다.
- 21st.dev [Activity Card](https://21st.dev/@kokonutd/components/activity-card) 코드 조회 및 [Fitness Bento Grid](https://21st.dev/@abushaidislam7/components/fitness-bento-grid), [Tracker Card](https://21st.dev/@kavikatiyar/components/tracker-card) 메타데이터 참고. 링·카드 배치를 독자 구현했으며 외부 컴포넌트 코드 직접 복제는 하지 않았다.

## 제출과 배포
site/harugyeol/stage-1.html, stage-2.html은 React CDN으로 실행되는 HTML. harugyeol-next에는 동일 React 화면의 Next.js 정적 내보내기 소스. 두 버전은 독립 저장 키를 사용해 비교 실험 시 기록을 섞지 않는다. 실서비스·음식 영양 데이터·클라우드 동기화·의학적 판단은 포함하지 않는다. 네트워크 없이 첫 로드하는 HTML은 CDN 의존으로 동작하지 않을 수 있다.

## 검증 상태
빠른 칩 경로는 클릭 2회(끼니/운동 열기, 항목 선택), 직전 체중 재기록은 열기와 저장 2회. 신규 음식·체중 입력 시간은 값에 따라 달라진다. 3초 및 1초는 목표이며 사용자 실측은 미수행. Next.js 설치·빌드, 브라우저 검증, Cloudflare 배포 상태는 후속 실제 결과로만 기록한다.
