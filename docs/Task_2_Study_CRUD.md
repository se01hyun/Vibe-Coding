# Task 2: Study Management (CRUD) (스터디 관리)

## Goal (목표)
Implement the core functionality for creating, viewing, updating, and deleting study groups.
스터디 그룹의 생성, 조회, 수정, 삭제를 위한 핵심 기능을 구현합니다.

## Context from PRD (PRD 주요 내용)

### 1. Study Information Structure (스터디 정보 구조)
- **Fields**: ID, Title (5-50 chars), Description (50-2000 chars), Category, Thumbnail, Leader ID, Capacity (2-50), Difficulty, Helper info (format, location, duration, fees). (ID, 제목, 설명, 카테고리, 썸네일, 리더 ID, 인원, 난이도 등)
- **Dates**: Start Date (> 3 days from creation), Expected End Date. (시작일: 생성 후 3일 이후, 예상 종료일)
- **Status**: Recruiting, Full, In Progress, Completed. (상태: 모집중, 모집완료, 진행중, 완료함)

### 2. Functional Requirements (기능 요구사항)
- **Create (생성)**: 
  - Login required. (로그인 필요)
  - Image upload: Drag & drop, Max 5MB, JPG/PNG. 16:9 recommended. (이미지 업로드: 드래그&드롭, 최대 5MB)
  - Default image if none uploaded. (미업로드 시 기본 이미지)
- **Read (List) (목록 조회)**:
  - Grid view with cards. (카드형 그리드 뷰)
  - Pagination (20 per page). (페이지네이션: 20개씩)
  - Status badges ("Recruiting", "Closing Soon", etc.). (상태 배지: 모집중, 마감임박 등)
- **Read (Detail) (상세 조회)**:
  - Full info + Leader info + Participants + Comments/Chat Preview. (전체 정보, 리더 정보, 참여자, 댓글/채팅 미리보기)
- **Update (수정)**:
  - Leader only. (리더만 가능)
  - Restricted editing after recruitment closes (only Title/Desc/Image). (모집 마감 후 수정 제한)
- **Delete (삭제)**:
  - Leader only. (리더만 가능)
  - Allowed ONLY if no participants. Otherwise, must change status to "Completed". (참여자 없을 때만 가능, 있으면 상태 변경만 가능)

### 3. Business Logic (비즈니스 로직)
- **Status Automation (상태 자동화)**:
  - "Full" when capacity reached. (인원 차면 "모집완료")
  - "Closing Soon" when >= 80% filled. (80% 이상 차면 "마감임박")
  - "In Progress" when start date passes. (시작일 지나면 "진행중")

## Action Items (실행 항목)
- [ ] Create Database Schema for Studies. (스터디 DB 스키마 생성)
- [ ] Implement Image Upload Service (Storage integration & Validation). (이미지 업로드 서비스 구현)
- [ ] Build "Create Study" Form (with client-side validation). (스터디 생성 폼 제작)
- [ ] Build "Study List" Page (Card Component, Pagination). (스터디 목록 페이지 제작)
- [ ] Build "Study Detail" Page. (스터디 상세 페이지 제작)
- [ ] Implement Edit/Delete logic with permission checks. (수정/삭제 로직 및 권한 확인 구현)
