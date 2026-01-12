# Task 6: Notification System (알림 시스템)

## Goal (목표)
Keep users engaged and informed through timely real-time and scheduled notifications.
적시의 실시간 및 예약 알림을 통해 사용자의 참여를 유도하고 정보를 제공합니다.

## Context from PRD (PRD 주요 내용)

### 1. Real-time Notifications (실시간 알림)
- **Triggers**:
  - New Announcement (Study Leader pin). (새 공지 등록)
  - New Message (Chat). (새 채팅 메시지)
  - Reply to my comment. (내 댓글에 대댓글)
  - New Participant joined (For Leader). (새 참여자 가입 - 리더용)
  - Waitlist spot opened (For Waitlisted Users). (대기열 공석 발생 - 대기자용)
  
### 2. Scheduled Notifications (예약 알림)
- **Triggers**:
  - 1 Day before Study Start. (스터디 시작 1일 전)
  - 3 Days before Study End. (스터디 종료 3일 전)
  - 80% Capacity Reached (For Leader). (모집 정원 80% 도달 - 리더용)

### 3. Management & Settings (관리 및 설정)
- **UI**: Notification Center (List view). (알림 센터 - 목록형)
- **Features**:
  - Read/Unread status. (읽음/안읽음 상태)
  - Direct navigation to relevant content (Chat room, Study Detail). (관련 콘텐츠로 바로 이동)
  - Settings: ON/OFF toggle per type. (설정: 유형별 ON/OFF 토글)

## Action Items (실행 항목)
- [ ] Design Notification Database Schema (Type, Recipient, IsRead, RelatedLink). (알림 DB 스키마 설계: 유형, 수신자, 읽음여부, 관련링크)
- [ ] Implement Notification API (Fetch, Mark as Read). (알림 API 구현: 조회, 읽음 처리)
- [ ] Build "Notification Center" UI Component. (알림 센터 UI 컴포넌트 제작)
- [ ] Implement Real-time triggers (Socket events integration). (실시간 트리거 구현: 소켓 이벤트 연동)
- [ ] Set up Cron Jobs for Scheduled Notifications (Daily checks). (예약 알림을 위한 Cron Job 설정 - 일일 확인)
- [ ] Build Settings Page for Notification Preferences. (알림 기본 설정 페이지 제작)
