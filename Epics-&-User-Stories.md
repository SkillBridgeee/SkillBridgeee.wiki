# Epics & User Stories 📖

## Overview

This page documents all epics and user stories for the SkillBridgeee project, organized by feature area.

---

## 🧩 Epic 1: User Authentication and Profiles

> **Epic Description:**  
> This epic focuses on enabling users (both learners and tutors) to create, manage, and personalize their accounts. It ensures an intuitive onboarding experience, secure authentication, and profile management features for all user types.

### 🎯 Goals
- Provide a smooth onboarding process for new users  
- Enable tutors to showcase their offerings with listings and rates  
- Allow all users to manage and update their profile information easily  
- Support secure login and logout functionality

### ✅ User Stories

- [x] **US-1. 1:** As a new learner, I want to sign up easily using my Google account and be guided through completing my profile, so that I can start using the platform right away with a complete and personalized account. 

  **Acceptance Criteria:**
  - Google OAuth integration works correctly
  - Profile completion flow is intuitive
  - User can skip optional fields
  - Profile is saved to Firestore

- [x] **US-1.2:** As a tutor, I want to add listings with hourly rates and a description to my profile so learners can get to know me and book my lessons. 

  **Acceptance Criteria:**
  - Tutors can create multiple listings
  - Each listing has title, description, price, and subject
  - Listings appear on tutor profile
  - Listings are searchable by learners

- [x] **US-1.3:** As a user, I want to be able to log out to use a different account on the same device. 

  **Acceptance Criteria:**
  - Logout button is accessible from profile
  - User is redirected to login screen
  - Session data is cleared
  - User can login with different account

- [x] **US-1.4:** As a user, I want to be able to edit my details after I create my account so I can change details if anything changes in my personal life.

  **Acceptance Criteria:**
  - Edit button available on profile screen
  - All profile fields are editable
  - Changes are validated before saving
  - Profile updates reflect immediately

- [x] **US-1.5:** As a tutor, I want a clear, easy, and intuitive way to see my profile and listings so that I can get a quick overview of how my profile looks. 

  **Acceptance Criteria:**
  - Profile screen shows all user information
  - Listings are displayed in organized cards
  - Profile matches Figma design
  - Navigation is intuitive

- [x] **US-1.6:** As a user, I want to be able to delete my account permanently when I no longer want to use the platform.

  **Acceptance Criteria:**
  - Delete account option in settings
  - Confirmation dialog appears
  - All user data is deleted
  - User is logged out after deletion

---

## 🧩 Epic 2: Search and Discovery

> **Epic Description:**  
> Enable learners to easily find and discover tutors based on location, subject, price, and availability. Implement intuitive search and filtering mechanisms. 

### 🎯 Goals
- Provide location-based tutor search
- Enable filtering by subject and price
- Show tutor profiles with ratings
- Support saving favorite tutors

### ✅ User Stories

- [x] **US-2.1:** As a learner, I want to search for tutors by subject so I can find help in specific areas.

  **Acceptance Criteria:**
  - Search bar accepts text input
  - Results filter by subject keyword
  - Results update in real-time
  - No results message displays when appropriate

- [x] **US-2.2:** As a learner, I want to see tutors near me on a map so I can find convenient in-person options.

  **Acceptance Criteria:**
  - Map view shows tutor locations
  - User's location is requested and displayed
  - Tutors are marked with pins
  - Clicking pin shows tutor preview

- [x] **US-2.3:** As a learner, I want to filter tutors by price range so I can find affordable options. 

  **Acceptance Criteria:**
  - Price filter slider is available
  - Results update based on price range
  - Both hourly and session prices supported
  - Filter persists during session

- [x] **US-2.4:** As a learner, I want to save my favorite tutors so I can easily book them again.

  **Acceptance Criteria:**
  - Heart icon on tutor profiles
  - Saved tutors appear in favorites list
  - Can unsave tutors
  - Saved state persists across sessions

- [x] **US-2.5:** As a learner, I want to view tutor profiles with their ratings and reviews before booking.

  **Acceptance Criteria:**
  - Profile shows average rating
  - Reviews are displayed with comments
  - Can see rating breakdown
  - Reviews are sorted by date

---

## 🧩 Epic 3: Booking Management

> **Epic Description:**  
> Implement comprehensive booking system allowing learners to book tutors, manage appointments, and track booking status through the entire lifecycle.

### 🎯 Goals
- Enable easy booking creation
- Support booking confirmation workflow
- Handle booking cancellations
- Track booking status and history

### ✅ User Stories

- [x] **US-3.1:** As a learner, I want to book a tutor for specific date and time so I can schedule my learning session.

  **Acceptance Criteria:**
  - Date and time picker available
  - Only available slots shown
  - Booking details can be reviewed
  - Confirmation message appears

- [x] **US-3.2:** As a tutor, I want to receive booking requests and be able to accept or decline them. 

  **Acceptance Criteria:**
  - Notification for new bookings
  - Accept/decline buttons visible
  - Confirmation required for actions
  - Status updates in real-time

- [x] **US-3.3:** As a user, I want to view all my bookings (past and upcoming) in one place. 

  **Acceptance Criteria:**
  - Bookings screen shows all bookings
  - Bookings are sorted by date
  - Can filter by status
  - Can navigate to booking details

- [x] **US-3.4:** As a user, I want to cancel a booking if my plans change. 

  **Acceptance Criteria:**
  - Cancel button on booking details
  - Confirmation dialog appears
  - Cancellation reason optional
  - Both parties notified

- [x] **US-3.5:** As a user, I want to mark a booking as completed after the session finishes.

  **Acceptance Criteria:**
  - Complete button available
  - Only clickable after scheduled time
  - Both parties must confirm
  - Rating prompt appears

- [x] **US-3.6:** As a user, I want to be warned if I try to book the same tutor twice to avoid accidental duplicate bookings.

  **Acceptance Criteria:**
  - Warning dialog shows for duplicates
  - Shows existing booking details
  - Option to proceed or cancel
  - Cancelled bookings don't trigger warning

---

## 🧩 Epic 4: Payment System

> **Epic Description:**  
> Implement payment tracking and verification system for bookings, supporting both proposals (tutor-created) and requests (learner-created) with proper role handling. 

### 🎯 Goals
- Track payment status for bookings
- Handle reversed roles for proposals vs requests
- Prevent completion without payment
- Support payment confirmation workflow

### ✅ User Stories

- [x] **US-4.1:** As a student (payer), I want to mark payment as complete when I've paid the tutor.

  **Acceptance Criteria:**
  - "Payment Complete" button visible for payer
  - Button only clickable for confirmed bookings
  - Payment status updates to "paid"
  - Tutor receives notification

- [x] **US-4.2:** As a tutor (receiver), I want to confirm when I've received payment from the student.

  **Acceptance Criteria:**
  - "Payment Received" button visible for receiver
  - Can confirm after student marks paid
  - Payment status updates to "confirmed"
  - Student receives notification

- [x] **US-4.3:** As a tutor, I want to see a warning if I try to complete a booking before payment is confirmed.

  **Acceptance Criteria:**
  - Warning dialog appears
  - Shows current payment status
  - Option to proceed or cancel
  - No warning if payment confirmed

- [x] **US-4.4:** As a student, I want to be prevented from completing a booking until payment is confirmed.

  **Acceptance Criteria:**
  - Complete button disabled
  - Error message explains why
  - Button enables after confirmation
  - Visual indication of disabled state

- [x] **US-4.5:** As a user, I want the correct payment flow regardless of whether I booked a proposal or created a request.

  **Acceptance Criteria:**
  - Proposal:  Booker pays, Creator receives
  - Request: Creator pays, Booker receives
  - Correct buttons show for each role
  - Payment status tracks correctly

---

## 🧩 Epic 5: Communication System

> **Epic Description:**  
> Enable real-time messaging between learners and tutors with conversation management, timestamps, and unread message tracking.

### 🎯 Goals
- Provide real-time chat functionality
- Track conversation history
- Show message timestamps
- Handle unread message counts

### ✅ User Stories

- [x] **US-5.1:** As a user, I want to message tutors or learners to ask questions before booking.

  **Acceptance Criteria:**
  - Message button on profiles
  - Opens conversation screen
  - Can send text messages
  - Messages sync in real-time

- [x] **US-5.2:** As a user, I want to see all my conversations in one place.

  **Acceptance Criteria:**
  - Conversations list screen
  - Shows last message preview
  - Displays participant names
  - Sorted by most recent

- [x] **US-5.3:** As a user, I want to see timestamps on messages so I know when they were sent.

  **Acceptance Criteria:**
  - Relative timestamps ("2 hours ago")
  - Absolute time for old messages
  - Timestamps update automatically
  - Different formats for different ages

- [x] **US-5.4:** As a user, I want to see unread message counts so I know when I have new messages.

  **Acceptance Criteria:**
  - Badge shows unread count
  - Count updates in real-time
  - Clears when conversation opened
  - Shows on conversations list

- [x] **US-5.5:** As a user, I want conversations to be automatically created when I book a tutor.

  **Acceptance Criteria:**
  - Conversation created with booking
  - System message about booking
  - Both users can access conversation
  - Linked to booking details

- [x] **US-5.6:** As a user, I want to navigate to someone's profile from a conversation.

  **Acceptance Criteria:**
  - Clickable participant name
  - Opens profile screen
  - Can navigate back to chat
  - Works for both participants

---

## 🧩 Epic 6: Rating and Reviews

> **Epic Description:**  
> Implement comprehensive rating system allowing users to rate completed bookings and leave detailed reviews with comments. 

### 🎯 Goals
- Enable post-booking ratings
- Support written reviews
- Calculate average ratings
- Display ratings on profiles

### ✅ User Stories

- [x] **US-6.1:** As a learner, I want to rate my tutor after a completed session. 

  **Acceptance Criteria:**
  - Rating prompt after completion
  - 5-star rating system
  - Can't rate before completion
  - Rating saves to database

- [x] **US-6.2:** As a tutor, I want to rate my students after a completed session.

  **Acceptance Criteria:**
  - Can rate bookers
  - Same rating interface
  - Both parties can rate
  - Ratings are independent

- [x] **US-6.3:** As a user, I want to leave written comments with my rating to provide detailed feedback.

  **Acceptance Criteria:**
  - Text field for comments
  - Optional but encouraged
  - Character limit enforced
  - Comments saved with rating

- [x] **US-6.4:** As a learner, I want to see a tutor's average rating and read reviews before booking.

  **Acceptance Criteria:**
  - Average rating displayed prominently
  - Total review count shown
  - Can view all reviews
  - Reviews sorted by date

- [x] **US-6.5:** As a tutor, I want my average rating to update automatically when I receive new ratings.

  **Acceptance Criteria:**
  - Rating recalculated on new review
  - Updates in real-time
  - Shown on profile
  - Affects search ranking

---

## 🧩 Epic 7: Offline Support

> **Epic Description:**  
> Leverage Firebase Firestore's built-in offline persistence to enable users to access cached data without internet connection. The app implements connectivity detection and graceful handling of offline states across all repositories.

### 🎯 Goals
- Utilize Firestore's automatic offline caching
- Implement connectivity detection across all repositories
- Provide graceful degradation when offline
- Support read operations from cache when disconnected
- Prevent destructive operations while offline

### ✅ Current Implementation Status

#### Implemented Features

- [x] **Connectivity Detection**:  All repositories (Booking, Listing, Rating, Profile) include `isOnline()` method to check network status
  - Checks for WiFi, Cellular, and Ethernet connections
  - Uses Android's ConnectivityManager for real-time network status

- [x] **Firestore Cache-First Strategy**: Conversations repository uses cache-first approach
  ```kotlin
  // Prefer CACHE first, fallback to SERVER
  convRef.get(Source.CACHE).await()
  ```

- [x] **Offline Operation Protection**: Write operations are blocked when offline
  - Bookings cannot be created/updated offline
  - Prevents data inconsistencies
  - Clear error messages inform users of offline state

- [x] **Automatic Data Persistence**:  Firestore automatically caches: 
  - User profiles
  - Listings (proposals and requests)
  - Bookings
  - Conversations and messages
  - Ratings and reviews


[← Back to Scrum Documents](Scrum-Documents) | [Back to Home →](Home)