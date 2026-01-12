# Task 4: Participation & Waitlist Management (참여 및 대기열 관리)

## Goal (목표)
Manage the complex flow of user participation, including joining, leaving, waitlisting, and status updates.
스터디 참여, 탈퇴, 대기열 등록 및 상태 업데이트 등 복잡한 참여 흐름을 관리합니다.

## Context from PRD (PRD 주요 내용)

### 1. Participation Flow (참여 흐름)
- **Join (참여)**:
  - Instant join if capacity not reached. (인원 미달 시 즉시 참여)
  - Login prompt for non-members. (비회원 로그인 유도)
  - "Join Waitlist" if Full (Button change). (인원 초과 시 "대기하기" 버튼으로 변경)
- **Cancel (취소)**:
  - Participants can cancel anytime. (참여자 언제든 취소 가능)
  - Auto-notification to waitlist. (대기자에게 자동 알림)

### 2. Waitlist System (대기열 시스템)
- **Capacity**: Waitlist limit = 50% of study capacity. (대기열 제한: 모집 정원의 50%)
- **Notification Logic** (알림 로직):
  - 1st person on waitlist gets notified -> 24h window -> Next person. (대기 1순위에게 알림 -> 24시간 대기 -> 다음 순위)
  - "Sequential" notification. (순차적 알림)

### 3. Constraints (제약 사항)
- **Limits (제한)**:
  - No duplicate joining. (중복 참여 불가)
  - Max 5 concurrent studies per user. (한 유저당 최대 5개 스터디 동시 참여 가능)
- **Min/Max (최소/최대)**:
  - Min recruitment: 2. (최소 인원: 2명)
  - Max recruitment: 50. (최대 인원: 50명)

### 4. Status Automation (상태 자동화)
- Creation -> **Recruiting** (생성 -> 모집중)
- Participants >= Capacity -> **Full** (정원 도달 -> 모집완료)
- Participants >= Capacity * 0.8 -> **Closing Soon** (Display only) (80% 이상 -> 마감임박)
- Start Date Reached -> **In Progress** (시작일 도달 -> 진행중)
- Leader Manual -> **Completed** (리더 수동 변경 -> 완료함)

## Action Items (실행 항목)
- [ ] Implement `Enrollment` table in DB (User-Study relationship with status: Active, Waitlisted, Cancelled). (DB에 Enrollment 테이블 구현: 참여/대기/취소 상태 관리)
- [ ] Build "Join Study" API with Transaction Support (Concurrency handling). (트랜잭션을 지원하는 "스터디 참여" API 구현 - 동시성 처리)
- [ ] Implement Waitlist Logic (Queue system/Notifications). (대기열 로직 구현: 큐 시스템/알림)
- [ ] Create Background Job/Scheduler for 24h waitlist expiration. (24시간 대기 만료를 위한 백그라운드 잡 구현)
- [ ] Build "My Studies" page (Active vs Completed). (나의 스터디 페이지 제작: 진행중/완료 내역)
- [ ] Handling "Max 5 Studies" restriction. (최대 5개 참여 제한 처리)
