# StudyMate PRD

---

## Role Setting - "I am a UX/UI Designer who designs user experiences"

You are a UX/UI designer who designs the entire user experience of a learning community platform. You need to create an intuitive interface that allows users to easily explore, join, and communicate in study groups. Your goal is to organize complex information clearly, build a consistent design system, and ensure that all interactions feel natural.

---

## Goal/Output - "Building an Active Learning Community"

Build a platform where users can quickly find and join study groups that match their interests. Manage the entire lifecycle from study creation to recruitment, progress, and completion, while supporting smooth communication between study members to maximize learning effectiveness. The ultimate goal is to create a sustainable learning community.

---

## Core Features - "Complete flow of study creation, search, participation, and communication"

### 1. Study CRUD
- **Create**: Logged-in users can create new study groups
  - Required information: Study title, detailed description, category, recruitment capacity, start date
  - Optional information: Thumbnail image, difficulty level (beginner/elementary/intermediate/advanced), expected duration (in weeks), format (online/offline/hybrid), location (for offline), participation fee
  - Default unified image applied if thumbnail not uploaded
  - Image upload UI: Drag & drop or file selection, preview provided
  - Recommended image ratio guide: 16:9 or 4:3
  
- **Read**: All users including non-members can view study lists and details
  - Study list: Displayed as cards (thumbnail, title, category, recruitment status, difficulty, start date)
  - Study details: All information + study leader info + current participants + comments/chat
  - Recruitment status badges: "Recruiting", "Closing Soon (80%+ filled)", "Full", "In Progress", "Completed"
  
- **Update**: Only study leaders can edit study information
  - After recruitment closes: Only title, description, and image can be edited
  - During progress: Only status changes (In Progress → Completed) allowed
  
- **Delete**: Only study leaders can delete studies
  - Deletion only allowed when no participants
  - If participants exist, only status change to "Completed" allowed

### 2. Filtering and Search
- **Filter Options**:
  - Category: Development (Frontend/Backend/App/AI etc.), Design, Language, Certification, Career/Job Change, Other
  - Recruitment status: Recruiting, Full, In Progress, Completed
  - Difficulty: Beginner, Elementary, Intermediate, Advanced
  - Format: Online, Offline, Hybrid
  - Location: Seoul, Gyeonggi, Busan, Daegu, Other (offline studies only)
  
- **Search Function**:
  - Keyword search based on title and description
  - Real-time search autocomplete
  
- **Sort Options**:
  - Latest, Closing soon, Popular (most participants)

### 3. Recruitment Status Management
- **Automatic Status Changes**:
  - Auto-change to "Full" when participants reach capacity
  - Display "Closing Soon" when 80%+ of capacity filled
  - Auto-change to "In Progress" when start date passes
  - "Completion Expected" notification when expected end date (start date + duration) approaches
  
- **Manual Status Changes**:
  - Study leader can close early or complete
  
- **Real-time Status Display**:
  - Current participants / Capacity (e.g., 5/10 members)
  - Progress bar
  - Remaining spots highlighted

### 4. Study Participation
- **Instant Join**:
  - Logged-in users can join instantly with "Join" button
  - Non-members shown login prompt modal
  - When full, button changes to "Join Waitlist" (sequential notifications when cancellations occur)
  
- **Cancel Participation**:
  - Participants can cancel anytime
  - Auto-notification sent to waitlist when cancellation occurs
  
- **Participation Limits**:
  - Cannot join same study multiple times
  - Limit on concurrent study participation per user (e.g., max 5)

### 5. Communication Features
- **Comment System**:
  - Anyone can write comments on study detail page (login required)
  - Study leader comments distinguished with badge
  - Edit/delete comments (own only)
  - Reply function
  
- **Study Chat Room**:
  - Real-time chat accessible only to confirmed participants
  - Text messages + image sharing
  - Pin announcement feature (study leader only)
  - Unread message notification badge
  
- **Study Leader Permissions**:
  - Can delete inappropriate comments
  - Can forcibly remove participants

### 6. Notification Features
- **Real-time Notifications**:
  - When new announcement posted in joined study
  - When new message in joined study chat
  - When reply added to my comment
  - When new participant joins my created study
  - When spot opens in waitlisted study
  
- **Scheduled Notifications**:
  - 1 day before joined study starts
  - 3 days before joined study completion date
  - When my created study nearing capacity (80% reached)
  
- **Notification Settings**:
  - ON/OFF toggle for each notification type
  - Read/unread status display
  - Direct navigation to relevant page from notification list

---

## Design/Style - "Clean and intuitive learning-focused UI"

### Color Palette
- **Primary**: Calm blue representing learning and growth (#4A90E2)
- **Secondary**: Warm soft orange (#F5A623)
- **Background**: Light gray tone reducing eye strain (#F8F9FA)
- **Text**: High-readability dark gray (#2C3E50)
- **Accent**: Red indicating urgency (#E74C3C) - for closing soon, notifications, etc.

### Typography
- **Headings**: Gothic typeface with bold for clear hierarchy
- **Body**: Sans-serif for readability
- **Size**: Mobile-first, minimum 14px for body text

### Layout
- **Responsive**: Optimized for mobile/tablet/desktop
- **Card-based**: Study list displayed as grid cards
- **Spacing**: Ample padding for comfortable feel
- **Navigation**: Fixed header, bottom tab bar on mobile

### UI Component Styles
- **Buttons**: 
  - Primary buttons: Rounded corners, shadow effect, slightly darker on hover
  - Secondary buttons: Outline style
  - CTA buttons: Prominent size and color
  
- **Cards**:
  - Clean white background
  - Subtle shadows for layer distinction
  - Slight lift effect on hover
  - Recruitment status badge displayed in top-right corner
  
- **Input Fields**:
  - Clear labels
  - Primary color border on focus
  - Error states shown in red
  
- **Modals/Dialogs**:
  - Center-aligned
  - Semi-transparent overlay
  - Clear close button

### Icons and Images
- **Icons**: Clear and consistent icon set style
- **Study Thumbnails**: 
  - 16:9 ratio recommended (1200x675px or higher)
  - **Unified default image** automatically applied if user doesn't upload
  - Default image: Simple and neutral design (e.g., books and pencil, gradient background)
  - Crop/resize feature provided when uploaded
  - Automatic image optimization
- **Profile Images**: Circular, default avatar provided

---

## Constraints/Conditions - "Stable and scalable platform"

### Functional Constraints
1. **Permission Management**
   - Non-members: View only
   - Regular members: View, create studies, participate, comments/chat
   - Study leaders: Edit/delete/member management permissions for own studies
   - Admins: All study and member management permissions

2. **Participation Limits**
   - Concurrent study participation per user: Max 5
   - Minimum recruitment per study: 2 people
   - Maximum recruitment per study: 50 people
   - Waitlist limit: Up to 50% of recruitment capacity

3. **Content Constraints**
   - Study title: Min 5 chars, max 50 chars
   - Study description: Min 50 chars, max 2000 chars
   - Comments: Max 500 chars
   - Chat messages: Max 500 chars
   - Image upload: Max 5MB, JPG/PNG format

4. **Time Constraints**
   - Study start date: Minimum 3 days after creation
   - Study expected duration: Min 1 week, max 52 weeks
   - Chat message editing: Within 5 minutes after posting only

### Performance Requirements
1. **Response Time**
   - Page load: Within 3 seconds
   - Filter/search results: Within 1 second
   - Chat message sending: Real-time (within 1 second)

2. **Concurrent Access**
   - Support minimum 1000 concurrent users
   - Max 50 concurrent users per chat room

3. **Data Management**
   - Study list: Pagination (20 per page)
   - Comments: Pagination (50 per page)
   - Chat messages: Infinite scroll (load recent 100 first)

### Security Requirements
1. **Authentication/Authorization**
   - Password encryption storage
   - Session timeout: 2 weeks
   - API request rate limiting

2. **Content Validation**
   - Input filtering to prevent XSS
   - Profanity/obscenity filtering
   - Image file validation (malware check)

3. **Personal Information Protection**
   - Collect minimal personal information
   - Immediate deletion of personal info upon withdrawal (posted content anonymized as "Withdrawn Member")

### Scalability Considerations
1. **Features to Add Later**
   - Study review and rating system
   - Study achievement certification (certificates)
   - Study recommendation algorithm
   - Payment system (paid studies)
   - Video conferencing integration
   - Learning materials sharing repository

2. **Data Structure**
   - Extensible DB schema considering future features
   - Flexible category and tag system design

---

## Examples/Reference - "User Journey Scenarios"

### Scenario 1: First-time Visitor's Study Exploration
1. Access main page → Popular studies auto-displayed
2. Search "React study" → Select "Beginner" + "Online" filters
3. Click preferred study card → Check information on detail page
4. Want to join but non-member → Login prompt when clicking "Join"
5. Quick signup and immediate join completion
6. Enter chat room and greet study leader

### Scenario 2: Study Leader's Study Creation and Operation
1. Click "Create Study" button
2. Enter information: "Python Basics for Beginners" / 10 members / 8 weeks
3. Skip thumbnail upload (default image auto-applied)
4. Write detailed description: Weekly learning plan, format, preparation
5. Select "Development-Backend" category, "Beginner" difficulty
6. Study creation complete → Auto "Recruiting" status
7. First participant notification arrives after 3 days → Welcome message in chat
8. "Closing Soon" notification at 8 participants
9. Auto "Full" at 10 participants
10. Notification 1 day before start date → Study starts
11. Pin announcements and share materials during progress
12. Manually set to "Completed" after 8 weeks

### Scenario 3: Active Communication in Study
1. Participant A shares learning material link in chat
2. Participant B asks question in comments
3. Study leader answers comment + shares additional materials in chat
4. Participant C shares personal experience in reply
5. All participants confirm active communication through chat notifications
6. Weekend offline meetup schedule pinned as announcement

### Scenario 4: Waitlist Management After Capacity Reached
1. Popular study reaches early capacity (15 members)
2. Additional interested users click "Join Waitlist" (3 on waitlist)
3. Existing participant cancels for personal reasons
4. Auto-notification sent to 1st waitlist user
5. If no response within 24 hours, next waitlist user notified
6. Waitlist user confirms participation → Chat room access granted

---

## Additional Specifications for AI Coding Agent

### User Information Structure
```
User Profile
- Required: Email, password, nickname
- Optional: Profile image, self-introduction (max 200 chars), interests (tag format, max 5)
```

### Study Information Structure
```
Study
- ID, title, description, category, thumbnail image (optional, default image if not uploaded)
- Study leader ID, created at, updated at
- Recruitment capacity, current participants
- Difficulty, format, location (optional), expected duration (weeks)
- Start date, expected end date
- Participation fee status
- Status (Recruiting/Full/In Progress/Completed)
- Views, favorites (for future expansion)
```

### State Transition Rules
```
1. Creation → "Recruiting"
2. Participants >= Capacity → "Full"
3. Participants >= Capacity * 0.8 → Display "Closing Soon"
4. Start date reached → "In Progress"
5. Study leader manual change → "Completed"
```

### Permission Matrix
```
Feature           | Non-member | Member | Leader | Admin
----------------------------------------------------------
View Study        | O          | O      | O      | O
Create Study      | X          | O      | O      | O
Edit Study        | X          | X      | O(own) | O
Delete Study      | X          | X      | O(own) | O
Join Study        | X          | O      | O      | O
Write Comment     | X          | O      | O      | O
Delete Comment    | X          | X      | O(own/own study) | O
Access Chat       | X          | O(participant) | O(participant) | O
Pin Announcement  | X          | X      | O(own) | O
Remove Member     | X          | X      | O(own) | O
```

### Exception Handling Cases
1. Error message if study start date within 3 days during creation
2. Waitlist guidance when attempting to join full study
3. "Already participating" notice for duplicate join attempts
4. Limit notice when attempting to join while participating in 5 studies
5. Retry button on network error
6. Display specific failure reason for file upload failures

### Default Settings
- Study thumbnail: Unified default image (simple and neutral design)
- Profile image: Avatar generated from first letter of nickname
- Sort: Latest first
- Studies per page: 20
- Notifications: All ON (user can change settings)

### Validation Rules
- Email: Email format validation, duplicate check
- Nickname: 2-20 chars, special character restrictions, duplicate check
- Password: Min 8 chars, alphanumeric + special character combination
- Title/description: Min/max character count check, profanity filtering
- Images: File format, file size, image validity check
- Dates: Valid date, no past dates