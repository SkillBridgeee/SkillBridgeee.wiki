# Database Structure 🗄️

## Firestore Collections

Our database is built on Google Cloud Firestore, a NoSQL document database. 

<p align="center">
  <img width="1088" height="522" alt="Database Structure Diagram" src="https://github.com/user-attachments/assets/cf32ae4b-9e72-442d-ae3a-479061a68aaa" />
</p>

CHECK THE ARCHITECTURE DIAGRAM IN THE PREVIOUS PAGE. THIS IS JUST FOR THE TEAM TO UNDERSTAND

---

## 📦 Collections Overview

### 1. **users**
Stores user profiles for both learners and tutors.

```javascript
users/{userId}
{
  uid: string,
  email: string,
  name: string,
  role: "learner" | "tutor" | "both",
  profilePicture: string (URL),
  bio: string,
  location: {
    latitude: number,
    longitude: number,
    address: string
  },
  subjects: [string],  // For tutors
  ratings: {
    average: number,
    count: number
  },
  savedTutors: [string],  // Array of tutor user IDs
  createdAt: timestamp,
  updatedAt: timestamp
}
```

---

### 2. **listings**
Contains tutor proposals and student requests.

```javascript
listings/{listingId}
{
  id: string,
  creatorId: string,  // Reference to users collection
  type: "proposal" | "request",
  title: string,
  description: string,
  subject: string,
  price: number,
  priceType: "hourly" | "session",
  location: {
    latitude: number,
    longitude: number,
    address: string
  },
  availability: {
    days: [string],  // ["Monday", "Wednesday"]
    timeSlots: [string]
  },
  status: "active" | "inactive" | "deleted",
  createdAt: timestamp,
  updatedAt: timestamp
}
```

---

### 3. **bookings**
Manages lesson bookings between learners and tutors.

```javascript
bookings/{bookingId}
{
  id: string,
  listingId: string,  // Reference to listings
  bookerId: string,   // Reference to users (learner)
  creatorId: string,  // Reference to users (tutor)
  status: "pending" | "confirmed" | "completed" | "cancelled",
  scheduledDate: timestamp,
  duration: number,  // in minutes
  location: {
    type: "online" | "in-person",
    details: string
  },
  paymentStatus: "pending_payment" | "paid" | "confirmed" | "refunded",
  price: number,
  notes: string,
  createdAt: timestamp,
  updatedAt: timestamp,
  completedAt: timestamp
}
```

---

### 4. **conversations**
Stores chat conversations between users.

```javascript
conversations/{conversationId}
{
  id: string,
  participantIds: [string, string],  // Array of 2 user IDs
  participantNames: {
    userId1: string,
    userId2: string
  },
  lastMessage: {
    text: string,
    senderId: string,
    timestamp:  timestamp
  },
  unreadCount: {
    userId1: number,
    userId2: number
  },
  bookingId: string,  // Optional:  related booking
  createdAt: timestamp,
  updatedAt: timestamp
}
```

---

### 5. **messages**
Contains individual messages within conversations.

```javascript
messages/{messageId}
{
  id: string,
  conversationId: string,  // Reference to conversations
  senderId: string,        // Reference to users
  text:  string,
  timestamp: timestamp,
  readBy: [string],  // Array of user IDs who read the message
  type: "text" | "system",  // System messages for booking updates
  metadata: {
    bookingUpdate: string  // Optional: for system messages
  }
}
```

---

### 6. **ratings**
Stores ratings and reviews for completed bookings.

```javascript
ratings/{ratingId}
{
  id: string,
  bookingId: string,      // Reference to bookings
  listingId: string,      // Reference to listings
  raterId: string,        // User who gave the rating
  rateeId: string,        // User who received the rating
  role: "booker" | "creator",  // Role of the ratee
  stars: number,          // 1-5
  comment: string,
  createdAt: timestamp
}
```

---

## 🔍 Indexes

### Composite Indexes

```javascript
// Listings by location and subject
listings
  - location (ascending)
  - subject (ascending)
  - status (ascending)

// Bookings by user and status
bookings
  - bookerId (ascending)
  - status (ascending)
  - scheduledDate (descending)

bookings
  - creatorId (ascending)
  - status (ascending)
  - scheduledDate (descending)

// Messages by conversation and timestamp
messages
  - conversationId (ascending)
  - timestamp (descending)
```

---

## 🔐 Security Rules

### Key Principles

1. **Authentication Required:** All reads/writes require authentication
2. **Owner Access:** Users can only modify their own data
3. **Role-Based Access:** Different permissions for learners and tutors
4. **Validation:** Server-side validation for all writes

### Example Rules

```javascript
// Users collection
match /users/{userId} {
  allow read: if request.auth != null;
  allow write: if request. auth. uid == userId;
}

// Listings collection
match /listings/{listingId} {
  allow read: if request.auth != null;
  allow create: if request.auth.uid == request.resource.data.creatorId;
  allow update, delete: if request.auth.uid == resource.data.creatorId;
}

// Bookings collection
match /bookings/{bookingId} {
  allow read: if request.auth. uid in [resource.data.bookerId, resource.data.creatorId];
  allow create: if request.auth.uid == request.resource.data.bookerId;
  allow update:  if request.auth.uid in [resource.data.bookerId, resource.data.creatorId];
}

// Messages collection
match /messages/{messageId} {
  allow read: if request.auth != null && 
    request.auth.uid in get(/databases/$(database)/documents/conversations/$(resource.data.conversationId)).data.participantIds;
  allow create: if request.auth. uid == request.resource.data.senderId;
}
```

---

## 📊 Data Relationships

```
users
  ↓ (1:many)
listings
  ↓ (1:many)
bookings
  ↓ (1:1)
conversations
  ↓ (1:many)
messages

bookings
  ↓ (1:many)
ratings
```

---

## 🔄 Data Flow Examples

### Creating a Booking
1. User selects a listing
2. Create `booking` document with `pending` status
3. Create or update `conversation` between users
4. Add system `message` to conversation
5. Send notification to tutor

### Completing a Booking
1. Both users mark booking as complete
2. Update `booking` status to `completed`
3. Trigger rating prompt
4. Users create `rating` documents
5. Update user's average rating in `users` collection

### Sending a Message
1. User types message in conversation
2. Create `message` document
3. Update `lastMessage` in `conversation`
4. Increment `unreadCount` for recipient
5. Send push notification

---

## 💡 Best Practices

### Denormalization
- Store frequently accessed data together
- Example: `participantNames` in `conversations`
- Reduces number of reads

### Pagination
- Use `limit()` and `startAfter()` for large collections
- Load 20 items at a time

### Real-time Listeners
- Use `.addSnapshotListener()` for live updates
- Unsubscribe when not needed to save resources

### Batch Operations
- Use batch writes for related updates
- Example: Creating booking + conversation + message

---

## 🧹 Data Cleanup

### Account Deletion
When a user deletes their account:
1. Delete user document
2. Mark listings as `deleted`
3. Cancel active bookings
4. Archive conversations
5. Keep ratings (anonymous)

---

[← Back to Architecture](Architecture-Overview) | [View Scrum Documents →](Scrum-Documents)