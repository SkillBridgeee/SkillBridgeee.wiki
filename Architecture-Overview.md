# Architecture Overview 🏗️

## System Architecture

SkillBridge follows a modern mobile architecture pattern with a cloud-based backend. 

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/2de3e870-4a74-44f2-873e-d8d680878983" 
    alt="Architecture Diagram" 
    width="800"
  />
</p>

---

## 📱 Frontend Layer (Android App)

### Technology Stack
- **Language:** Kotlin (99.8%)
- **UI Framework:** Jetpack Compose
- **Architecture Pattern:** MVVM (Model-View-ViewModel)
- **Navigation:** Jetpack Navigation Compose

### Key Components

#### Presentation Layer
- **Screens:** Composable UI screens for each feature
- **ViewModels:** Business logic and state management
- **UI State:** Unidirectional data flow

#### Domain Layer
- **Use Cases:** Business logic encapsulation
- **Repositories:** Data source abstraction
- **Models:** Domain entities

#### Data Layer
- **Remote Data Source:** Firebase Firestore
- **Local Data Source:** Room Database (for offline support)
- **Data Models:** Data transfer objects (DTOs)

---

## ☁️ Backend Layer (Firebase)

### Firebase Services

#### 1. **Firebase Authentication**
- Google Sign-In integration
- Email/password authentication
- Session management
- Multi-account support

#### 2. **Cloud Firestore**
- Real-time database
- Offline persistence
- Security rules enforcement
- Indexed queries

#### 3. **Cloud Functions**
- Server-side logic
- Data validation
- Automated tasks
- Background processing

#### 4. **Firebase Storage**
- Profile images
- Listing media
- User-generated content

---

## 🔄 Data Flow

### 1. User Interaction
```
User Action → Composable UI → ViewModel
```

### 2. Business Logic
```
ViewModel → Use Case → Repository
```

### 3. Data Access
```
Repository → Data Source → Firebase/Local DB
```

### 4. State Update
```
Firebase/Local DB → Repository → ViewModel → UI State → Composable UI
```

---

## 🗂️ Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/skillbridge/
│   │   │   ├── ui/              # Presentation layer
│   │   │   │   ├── screens/     # Composable screens
│   │   │   │   ├── components/  # Reusable UI components
│   │   │   │   └── theme/       # Material Design theme
│   │   │   ├── viewmodel/       # ViewModels
│   │   │   ├── model/           # Data models
│   │   │   ├── repository/      # Data repositories
│   │   │   ├── network/         # Firebase integration
│   │   │   └── utils/           # Utility functions
│   │   └── res/                 # Resources
│   └── test/                    # Unit tests
│   └── androidTest/             # Instrumentation tests
├── functions/                   # Cloud Functions
└── firestore. rules             # Security rules
```

---

## 🔐 Security Architecture

### Authentication Flow
1. User initiates login
2. Firebase Authentication validates credentials
3. Auth token generated
4. Token stored securely in app
5. Token used for all API requests

### Authorization
- **Firestore Rules:** Role-based access control
- **User Roles:** Learner, Tutor, or Both
- **Data Validation:** Server-side validation in Cloud Functions

---

## 📡 Offline Support

### Strategy
1. **Local First:** Read from local cache
2. **Background Sync:** Sync when online
3. **Conflict Resolution:** Last-write-wins

### Cached Data
- User profile
- Saved tutors
- Booked lessons
- Recent messages

---

## 🧪 Testing Architecture

### Unit Tests
- ViewModel logic
- Repository operations
- Utility functions

### Integration Tests
- Firebase integration
- Repository + Data source

### UI Tests
- Composable rendering
- User interactions
- Navigation flows

### End-to-End Tests
- Complete user journeys
- Multi-screen flows

---

## 📊 Performance Optimization

### Frontend
- Lazy loading for lists
- Image caching
- State hoisting
- Remember and derivedStateOf

### Backend
- Firestore indexes
- Pagination
- Query optimization
- Cloud Function optimization

---

## 🔄 CI/CD Pipeline

1. **Code Push** → GitHub
2. **Automated Checks** → GitHub Actions
   - Lint checks
   - Unit tests
   - Build verification
3. **Code Review** → Pull Request
4. **Merge** → Main branch
5. **Deploy** → Firebase (automatic)

---

## 📈 Scalability Considerations

- Firestore scaling for large user base
- Cloud Functions auto-scaling
- CDN for static assets
- Database sharding strategy (future)

---

[← Back to Home](Home) | [View Database Structure →](Database-Structure)