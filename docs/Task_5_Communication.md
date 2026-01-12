# Task 5: Communication Features (커뮤니케이션 기능)

## Goal (목표)
Enable active interaction between study members through comments and real-time chat.
댓글 및 실시간 채팅을 통해 스터디 멤버 간의 활발한 상호작용을 활성화합니다.

## Context from PRD (PRD 주요 내용)

### 1. Comment System (Public/Private) (댓글 시스템)
- **Scope**: Study Detail Page. (범위: 스터디 상세 페이지)
- **Access**: Login required. (접근: 로그인 필요)
- **Features**:
  - Write/Edit/Delete (Own comments). (작성/수정/삭제 - 본인만)
  - Reply function (Nested comments). (대댓글 기능)
  - Leader Badge (Visual distinction). (리더 배지 표시)
  - Leader Permissions: Can delete inappropriate comments. (리더 권한: 부적절한 댓글 삭제 가능)
- **Pagination**: 50 per page. (페이지네이션: 50개씩)
- **Constraints**: Max 500 characters. (제한: 최대 500자)

### 2. Study Chat Room (Real-time) (실시간 채팅방)
- **Access**: Confirmed participants ONLY. (접근: 확정된 참여자만)
- **Features**:
  - Text + Image sharing. (텍스트 + 이미지 공유)
  - Pin Announcement (Leader Only). (공지 고정 - 리더만)
  - Unread message count badge. (안 읽은 메시지 배지)
- **Performance**: 
  - Send time < 1 second. (전송 시간: 1초 미만)
  - Infinite scroll (Load last 100 on entry). (무한 스크롤: 입장 시 최근 100개 로드)
- **Constraints**: 
  - Max 500 characters. (메시지 길이 제한: 500자)
  - Edit window: 5 minutes. (수정 가능 시간: 5분 이내)
  - Max 50 concurrent users per room. (방당 최대 동시 접속: 50명)

### 3. Leader Management (리더 관리 기능)
- Can Forcibly Remove participants (Chat access revoked). (참여자 강제 퇴장 기능 - 채팅 접근 권한 회수)

## Action Items (실행 항목)
- [ ] Implement Comment API (CRUD + Nested structure). (댓글 API 구현: CRUD + 계층 구조)
- [ ] Set up WebSocket / Real-time Service (Socket.io or Supabase Realtime). (웹소켓/실시간 서비스 설정)
- [ ] Build Chat UI (Message bubble, Image upload preview, Scroll to bottom). (채팅 UI 제작: 말풍선, 이미지 미리보기, 하단 스크롤)
- [ ] Implement "Unread Count" logic per user per study. (유저/스터디별 안 읽은 메시지 카운트 로직 구현)
- [ ] Build "Pinned Message" UI. (고정 메시지 UI 제작)
- [ ] Implement "Kick Member" functionality logic. (멤버 강제 퇴장 로직 구현)
