# Next.js 정적 전환

2026-12-09, Asia/Seoul

기존 런처·코레일·하루결 HTML을 원본으로 보존하고 빌드 시 Next.js Pages Router 경로로 변환한다. 기존 DOM 및 스크립트를 유지하는 호환 단계이며 React 컴포넌트 단위 재작성은 아니다. Next.js 16.5.0, React 19.2.0, 정적 export를 사용한다. 기존 자산, .html 주소, 폴더 index 및 한글 리디렉션은 후처리로 보존한다. Cloudflare main Git 연동을 사용하고 Actions는 추가하지 않는다. 빌드 검증은 모든 생성 경로에 Next 데이터가 포함되는지 검사한다. 실제 배포와 브라우저 동작은 별도로 확인한다.
