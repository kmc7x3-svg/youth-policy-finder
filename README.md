청년정책 검색 플랫폼
부산광역시 청년 지원 정책을 한눈에 검색하고 관리하는 웹 플랫폼

📌 프로젝트 소개
IT 특성화고 학생으로서 청년정책 정보를 찾기 어려웠던 경험을 바탕으로, 공공데이터를 활용하여 청년들이 자신에게 필요한 정책을 쉽게 찾고 관리할 수 있는 플랫폼을 개발했습니다.

주요 기능
🔍 정책 검색: 키워드, 분야, 대상별 정책 검색
🏷️ 카테고리 필터링: 일자리, 교육, 주거, 복지·문화 분야별 탐색
🔖 북마크 관리: 관심 정책을 저장하고 한눈에 관리
📱 반응형 디자인: 모바일, 태블릿, PC 모든 기기 지원
♿ 웹 접근성: WCAG 2.1 Level AA 준수
🛠️ 기술 스택
Frontend
React 18 - UI 라이브러리
React Router 6 - 라우팅
Axios - API 통신
Lucide React - 아이콘
데이터
공공데이터포털 API - 부산광역시 청년지원정책 데이터
배포
Vercel - 프론트엔드 호스팅
📦 설치 및 실행
요구사항
Node.js 18 이상
npm 또는 yarn
설치
bash
# 저장소 클론
git clone https://github.com/your-username/youth-policy-finder.git
cd youth-policy-finder

# 의존성 설치
npm install
환경변수 설정
.env 파일을 생성하고 다음 내용을 추가하세요:

env
VITE_BUSAN_API_KEY=발급받은_공공데이터포털_API_키
API 키 발급 방법:

공공데이터포털 회원가입
"부산광역시 청년지원정책 현황" 검색
활용신청 후 API 키 발급 (승인까지 1~2일 소요)
개발 서버 실행
bash
npm run dev
브라우저에서 http://localhost:5173 접속

프로덕션 빌드
bash
npm run build
npm run preview
📁 프로젝트 구조
src/
├── components/          # 재사용 컴포넌트
│   ├── common/         # 공통 컴포넌트 (Button, Loading, Badge)
│   ├── layout/         # 레이아웃 (Header, Footer)
│   └── policy/         # 정책 관련 컴포넌트
├── pages/              # 페이지 컴포넌트
│   ├── Home.jsx        # 메인 페이지
│   ├── Search.jsx      # 검색 페이지
│   ├── Detail.jsx      # 상세 페이지
│   ├── MyPage.jsx      # 마이페이지
│   └── NotFound.jsx    # 404 페이지
├── hooks/              # Custom Hooks
├── services/           # API 서비스
├── utils/              # 유틸리티 함수
└── styles/             # 전역 스타일
♿ 웹 접근성
이 프로젝트는 웹 접근성을 중요하게 생각합니다:

✅ 키보드만으로 모든 기능 사용 가능
✅ 스크린 리더 호환 (semantic HTML, ARIA 속성)
✅ 색상 대비 4.5:1 이상
✅ 명확한 폼 레이블
✅ 이미지 대체 텍스트
✅ 건너뛰기 링크
🎨 주요 화면
메인 페이지
검색바
카테고리별 정책 탐색
인기 정책 목록
검색 페이지
정책 검색 및 필터링
분야, 취창업 유형, 소득 기준별 필터
페이지네이션
상세 페이지
정책 전체 정보
지원 대상 및 조건
북마크 기능
마이페이지
북마크한 정책 목록
카테고리별 필터링
검색 기능
🚀 개발 과정에서 해결한 문제
1. API 응답 데이터 구조 파악
문제: API 문서가 불충분하여 정확한 데이터 구조를 알기 어려움
해결: 실제 API 호출 테스트를 통해 응답 구조 분석 및 변환 함수 작성
2. 클라이언트 사이드 필터링 성능
문제: 전체 데이터를 한번에 가져온 후 필터링하여 성능 우려
해결: useMemo를 활용한 메모이제이션으로 불필요한 재계산 방지
3. 북마크 데이터 관리
문제: 로그인 기능 없이 북마크 저장 방법 필요
해결: LocalStorage를 활용한 클라이언트 사이드 저장
📈 향후 개발 계획
 온통청년 API 통합 (전국 단위 정책)
 Firebase 인증 및 DB 연동
 정책 공유 기능
 알림 기능 (마감 임박 정책)
 PWA 지원
📝 라이선스
MIT License

👨‍💻 개발자
IT 특성화고 웹개발동아리 프로젝트

🙏 감사의 말
공공데이터포털 - 오픈 API 제공
부산광역시 - 청년정책 데이터 제공
# project
# youth-policy-finder
