# Task 1: Project Setup & Authentication (프로젝트 설정 및 인증)

## Goal (목표)
Initialize the project structure and implement robust user authentication and profile management systems.
프로젝트 초기 구조를 설정하고 강력한 사용자 인증 및 프로필 관리 시스템을 구현합니다.

## Context from PRD (PRD 주요 내용)

### 1. User Information Structure (사용자 정보 구조)
- **Required**: Email, Password, Nickname (이메일, 비밀번호, 닉네임)
- **Optional**: Profile Image, Self-introduction (max 200 chars), Interests (max 5 tags) (프로필 이미지, 자기소개, 관심사)

### 2. Authentication & Authorization (인증 및 권한)
- **Design**: 
  - Login/Signup modals or pages. (로그인/회원가입 모달 또는 페이지)
  - Password encryption storage. (비밀번호 암호화 저장)
  - Session timeout: 2 weeks. (세션 만료: 2주)
- **Permissions (권한)**:
  - Non-members: View only. (비회원: 조회만 가능)
  - Regular members: Create studies, participate, comment/chat. (정회원: 스터디 생성, 참여, 댓글/채팅)
  - Admins: Full management. (관리자: 전체 관리)

### 3. Validation Rules (검증 규칙)
- **Email**: Format validation, duplicate check. (이메일: 형식 검사, 중복 확인)
- **Nickname**: 2-20 chars, no special chars, duplicate check. (닉네임: 2-20자, 특수문자 불가, 중복 확인)
- **Password**: Min 8 chars, alphanumeric + special char combination. (비밀번호: 최소 8자, 영문/숫자/특수문자 조합)
- **Security**: Input filtering (XSS protection), Rate limiting. (보안: 입력 필터링, 속도 제한)

### 4. Default Settings (기본 설정)
- **Profile Image**: Avatar generated from first letter of nickname if not provided. (프로필 이미지: 미지정 시 닉네임 첫 글자로 생성)

## Action Items (실행 항목)
- [ ] Verify Next.js + Tailwind CSS setup. (Next.js 및 Tailwind CSS 설정 확인)
- [ ] Implement Database Schema for Users (Prisma/Supabase etc. as per stack). (사용자 DB 스키마 구현)
- [ ] Create API endpoints for Auth (Login, Signup, Logout, Session). (인증 API 엔드포인트 생성)
- [ ] Build UI for Login/Signup (Modal/Page). (로그인/회원가입 UI 제작)
- [ ] Implement User Profile Page (View/Edit). (사용자 프로필 페이지 구현)
- [ ] Implement "First-time Visitor" flow (Scenario 1). (첫 방문자 시나리오 등 구현)
