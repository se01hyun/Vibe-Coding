# Task 3: Search, Filter & Discovery (검색, 필터 및 탐색)

## Goal (목표)
Implement advanced search and filtering capabilities to help users find relevant study groups efficiently.
사용자가 관련 스터디 그룹을 효율적으로 찾을 수 있도록 고급 검색 및 필터링 기능을 구현합니다.

## Context from PRD (PRD 주요 내용)

### 1. Search Functionality (검색 기능)
- **Scope**: Title and Description. (검색 범위: 제목 및 설명)
- **Features**: 
  - Real-time search autocomplete. (실시간 검색어 자동완성)
  - Keyword extraction. (키워드 추출)
- **Performance**: Results within 1 second. (성능: 1초 이내 결과 반환)

### 2. Filtering Options (필터링 옵션)
- **Category**: Development (Frontend, Backend, AI, etc.), Design, Language, Certification, etc. (카테고리: 개발, 디자인, 언어, 자격증 등)
- **Status**: Recruiting, Full, In Progress, Completed. (상태: 모집중, 모집완료, 진행중, 완료함)
- **Difficulty**: Beginner, Elementary, Intermediate, Advanced. (난이도: 입문, 초급, 중급, 고급)
- **Format**: Online, Offline, Hybrid. (진행 방식: 온라인, 오프라인, 온/오프라인)
- **Location**: Seoul, Gyeonggi, etc. (Active only if Offline/Hybrid). (지역: 오프라인/하이브리드 시 활성화)

### 3. Sorting & Display (정렬 및 표시)
- **Sort Options (정렬 옵션)**: 
  - Latest (Default) (최신순 - 기본)
  - Closing Soon (Deadline approaching) (마감임박순)
  - Popular (Most participants) (인기순 - 참여자 많은 순)
- **Pagination**: 20 items per page. (페이지네이션: 페이지당 20개)
- **Scenario**: 
  - Main page displays "Popular studies" by default (Scenario 1). (메인 페이지 기본값: "인기 스터디")

## Action Items (실행 항목)
- [ ] Implement Search API with query parameters (Debounced). (쿼리 파라미터 기반 검색 API 구현 - 디바운스 적용)
- [ ] Build Filter Sidebar/Modal UI. (필터 사이드바/모달 UI 제작)
- [ ] Implement Autocomplete UI component. (자동완성 UI 컴포넌트 구현)
- [ ] Optimize Database queries for filtering/sorting (Indexing). (DB 쿼리 최적화 - 인덱싱)
- [ ] Implement "No Results" state and error handling. (검색 결과 없음 상태 및 에러 처리)
- [ ] Build "Popular Studies" section logic. (인기 스터디 섹션 로직 구현)
