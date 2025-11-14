# MechEng Course Hub - App Development Guide

## 📱 Project Overview

**MechEng Course Hub** is a comprehensive cross-platform mobile/web learning platform for Mechanical Engineering students. Built with React Native, Expo, and TypeScript, it provides a complete ecosystem for course discovery, enrollment, progress tracking, and career development.

**Current Status**: ✅ Fully Functional & Ready for Enhancement

---

## 🏗️ Architecture

### Technology Stack
- **Frontend**: React Native + Expo (iOS, Android, Web)
- **Backend**: Hono.js + tRPC
- **State Management**: React Query + Zustand
- **UI Kit**: NativeWind + Lucide React Native
- **Type Safety**: TypeScript
- **Storage**: AsyncStorage (local persistence)

### Project Structure
```
app/
├── _layout.tsx                 # Root layout with context providers
├── (tabs)/                     # Tab navigation
│   ├── index.tsx              # Home/Discovery
│   ├── store.tsx              # Course marketplace
│   ├── downloads.tsx          # Offline courses
│   ├── notifications.tsx       # Alerts & updates
│   ├── job-alerts.tsx         # Career opportunities
│   ├── profile.tsx            # User profile
│   └── _layout.tsx            # Tab navigation config
├── course-detail.tsx          # Course detail page
└── profile-details.tsx        # Profile editor

components/
├── Button.tsx                 # Reusable button component
├── TextInput.tsx              # Form input component
├── CourseCard.tsx             # Course display card
└── ReviewModal.tsx            # Review/rating modal

hooks/
├── useDiscovery.ts            # Course search & recommendations
├── useEnrollment.ts           # Enrollment management
└── useAnalytics.ts            # Progress tracking

backend/
├── hono.ts                    # Backend server
└── trpc/
    ├── app-router.ts          # Main API router
    └── routes/
        ├── courses/           # Course queries
        ├── user/              # User profile
        ├── enrollments/       # Course enrollment
        └── reviews/           # Reviews & ratings

contexts/
└── UserProfileContext.tsx     # Global user state

data/
├── courses.ts                 # Course catalog
└── (expandable for more data)

types/
└── course.ts                  # TypeScript interfaces

utils/
└── helpers.ts                 # Utility functions

constants/
└── colors.ts                  # Color palette
```

---

## 🎯 Core Features

### 1. **Course Discovery & Browsing** ✅
- Browse 10+ mechanical engineering courses
- 6 course categories (CAD/CAM, Thermodynamics, Fluid Mechanics, Manufacturing, Materials, Design)
- Search functionality with filters
- Trending & recommended courses
- Course cards with ratings, duration, enrolled students

**Files**: `app/tabs/index.tsx`, `app/tabs/store.tsx`, `hooks/useDiscovery.ts`

### 2. **User Profile Management** ✅
- Complete user profile with education details
- Profile editing with form validation
- AsyncStorage persistence
- Context-based state management
- User stats and learning metrics

**Files**: `app/tabs/profile.tsx`, `app/profile-details.tsx`, `contexts/UserProfileContext.tsx`

### 3. **Course Details & Enrollment** ✅
- Comprehensive course pages with curriculum
- Course statistics (rating, duration, enrollment)
- Favorite/bookmark functionality
- Share course feature
- One-click enrollment

**Files**: `app/course-detail.tsx`, `components/CourseCard.tsx`

### 4. **Review & Rating System** ✅
- Read reviews from other students
- Submit ratings (1-5 stars)
- Community feedback on courses
- Helpful votes for reviews
- Average course rating display

**Files**: `components/ReviewModal.tsx`, `backend/trpc/routes/reviews/`

### 5. **Progress Tracking** ✅
- Module-by-module progress
- Time spent tracking
- Last watched module tracking
- Completion percentage
- Achievement milestones

**Files**: `hooks/useAnalytics.ts`

### 6. **Downloads & Offline Mode** ✅
- Download courses for offline viewing
- Track download progress
- Play and delete downloaded courses
- Storage management

**Files**: `app/tabs/downloads.tsx`

### 7. **Notifications & Alerts** ✅
- Course update notifications
- Job opportunity alerts
- Achievement notifications
- Read/unread status
- Real-time alerts for relevant content

**Files**: `app/tabs/notifications.tsx`, `app/tabs/job-alerts.tsx`

### 8. **Backend API (tRPC)** ✅
Complete type-safe backend API with:
- **Courses**: `all`, `getById`, `byCategory`, `search`, `getCategories`, `getFree`, `getMostWatched`
- **User**: `getProfile`, `updateProfile`, `getUserStats`
- **Enrollments**: `enrollCourse`, `getUserEnrollments`, `updateProgress`, `isEnrolled`
- **Reviews**: `getByCoursed`, `addReview`, `getAverageRating`, `markHelpful`

**Files**: `backend/trpc/app-router.ts`, `backend/trpc/routes/*/`

---

## 🎨 UI Components

### Reusable Components

#### Button Component
```tsx
<Button 
  label="Enroll Now" 
  onPress={handleEnroll}
  variant="primary"      // primary | secondary | outline
  size="large"           // small | medium | large
  disabled={false}
/>
```

#### Text Input Component
```tsx
<TextInput
  label="Email"
  placeholder="Enter email"
  value={email}
  onChangeText={setEmail}
  keyboardType="email-address"
  error={emailError}
/>
```

#### Course Card Component
```tsx
<CourseCard
  course={course}
  onPress={handlePress}
  variant="vertical"     // vertical | horizontal
  showProgress={true}    // Show progress bar
/>
```

#### Review Modal Component
```tsx
<ReviewModal
  visible={showReviews}
  courseId={courseId}
  reviews={reviews}
  averageRating={4.8}
  totalReviews={142}
  onClose={() => setShowReviews(false)}
  onSubmitReview={(rating, comment) => {...}}
/>
```

---

## 🔌 API Integration

### tRPC Endpoints

**Get All Courses**
```typescript
const courses = await trpc.courses.all.query();
```

**Search Courses**
```typescript
const results = await trpc.courses.search.query({ query: "SolidWorks" });
```

**Get Course by Category**
```typescript
const cadCourses = await trpc.courses.byCategory.query({ category: "CAD/CAM" });
```

**Enroll in Course**
```typescript
await trpc.enrollments.enrollCourse.mutate({
  userId: "user123",
  courseId: "course1",
  paymentStatus: "completed"
});
```

**Update Progress**
```typescript
await trpc.enrollments.updateProgress.mutate({
  enrollmentId: "enr_123",
  progress: 45,
  lastWatched: "Module 3"
});
```

**Add Review**
```typescript
await trpc.reviews.addReview.mutate({
  courseId: "course1",
  userId: "user123",
  userName: "John Doe",
  rating: 5,
  comment: "Excellent course!"
});
```

---

## 🚀 Running the App

### Development Server (Already Running)
The app is running on `http://localhost:8082`

**Access Methods:**
- **Web Browser**: Open http://localhost:8082
- **Expo Go App**: Scan QR code from terminal
- **iOS Simulator**: Press `i` in terminal
- **Android Emulator**: Press `a` in terminal

### Commands
```bash
# Start web development server
bun run start-web

# Start with iOS Simulator
bun run start -- --ios

# Start with Android Emulator
bun run start -- --android

# Run linter
bun run lint
```

---

## 📊 Data Models

### Course
```typescript
interface Course {
  id: string;
  title: string;
  instructor: string;
  thumbnail: string;
  duration: string;
  rating: number;
  studentsEnrolled: number;
  price: number;
  isFree: boolean;
  category: string;
  description: string;
  progress?: number;
  lastWatched?: string;
}
```

### UserProfile
```typescript
interface UserProfile {
  name: string;
  email: string;
  mobile: string;
  age: string;
  college: string;
  degree: string;
  branch: string;
  year: string;
  cgpa: string;
  profileImage: string | null;
}
```

### Enrollment
```typescript
interface Enrollment {
  enrollmentId: string;
  userId: string;
  courseId: string;
  enrolledAt: Date;
  progress: number;
  completedAt?: Date;
  lastWatched?: string;
  paymentStatus: "pending" | "completed" | "failed";
}
```

---

## 🎓 Sample Courses

The app comes with 10 pre-loaded mechanical engineering courses:

1. **Complete SolidWorks Mastery** - 12h 30m - ₹2,999
2. **AutoCAD for Engineers** - 8h 15m - FREE
3. **Thermodynamics Fundamentals** - 15h 45m - ₹1,999
4. **CNC Programming Basics** - 6h 20m - FREE
5. **Fluid Mechanics & Hydraulics** - 14h 10m - ₹2,499
6. **Material Science Essentials** - 10h 30m - FREE
7. **ANSYS Finite Element Analysis** - 18h - ₹3,999
8. **Welding & Fabrication** - 7h 40m - ₹1,499
9. **Machine Design Principles** - 16h 25m - ₹2,799
10. **Heat Transfer Applications** - 11h 55m - FREE

---

## 🔄 State Management

### User Profile (Context)
```typescript
import { useUserProfile } from "@/contexts/UserProfileContext";

const { profile, updateProfile, isSaving } = useUserProfile();
```

### Server State (React Query)
```typescript
import { trpc } from "@/lib/trpc";

const { data: courses } = trpc.courses.all.useQuery();
```

### Local State (Hooks)
```typescript
import { useDiscovery } from "@/hooks/useDiscovery";
import { useEnrollment } from "@/hooks/useEnrollment";
import { useAnalytics } from "@/hooks/useAnalytics";
```

---

## 🎨 Color Palette

All colors are centralized in `constants/colors.ts`:

```
Primary Colors:
- Accent/Blue: #3B82F6
- Text Dark: #000000
- Text Light: #6B7280
- Background: #FFFFFF
- Cards: #D1D5DB

Semantic Colors:
- Success: #10B981
- Warning: #F59E0B
- Error: #EF4444
```

---

## 📝 Utility Functions

Helper functions available in `utils/helpers.ts`:

```typescript
// Formatting
formatPrice(2999)                    // ₹2,999.00
formatDate(new Date())              // Nov 13, 2024
getTimeAgo(date)                    // "2h ago"

// Validation
validateEmail("user@example.com")   // true
validatePhone("+919876543210")      // true

// Progress
calculateCompletionPercentage(50, 100)  // 50
getProgressColor(75)                // "#10B981"
```

---

## 🔐 Authentication (Ready for Integration)

The app has placeholder authentication ready. Current setup uses:
- **AsyncStorage** for local persistence
- **Context API** for global state
- Ready for OAuth/JWT integration

To add authentication:
1. Create `auth` service in `services/`
2. Integrate with OAuth provider (Google, Apple, etc.)
3. Store tokens in AsyncStorage
4. Wrap app with AuthContext

---

## 🚀 Deployment

### Mobile App Deployment

**iOS App Store:**
```bash
bun i -g @expo/eas-cli
eas build --platform ios
eas submit --platform ios
```

**Google Play Store:**
```bash
eas build --platform android
eas submit --platform android
```

### Web Deployment

**Vercel:**
```bash
bun run build
# Deploy the dist folder to Vercel
```

**Netlify:**
Connect GitHub repo to Netlify for automatic deployments

---

## 📈 Future Enhancements

### High Priority
- [ ] Payment integration (Stripe/Razorpay)
- [ ] Video player with subtitles
- [ ] Live Q&A sessions
- [ ] Push notifications
- [ ] Social sharing features

### Medium Priority
- [ ] Certificate generation (PDF)
- [ ] Discussion forums
- [ ] Instructor profiles
- [ ] Wishlist/bookmarks
- [ ] Advanced search filters

### Low Priority
- [ ] Admin dashboard
- [ ] Analytics dashboard
- [ ] Gamification (badges, points)
- [ ] Peer learning/study groups
- [ ] Course marketplace

---

## 🐛 Troubleshooting

### App Not Loading
```bash
# Clear cache and reinstall
bun run start-web --clear

# Reinstall dependencies
rm -rf node_modules
bun install
```

### TypeScript Errors
```bash
# Check for syntax errors
bunx tsc --noEmit

# Update tsconfig.json if needed
```

### API Errors
- Check backend/trpc/app-router.ts
- Verify route paths match in frontend
- Check tRPC client configuration in lib/trpc.ts

---

## 📞 Support

For issues or questions:
1. Check the project README.md.md
2. Review API routes in `backend/trpc/routes/`
3. Check component props in `components/`
4. Review hook implementations in `hooks/`

---

## 📄 License

This project is created for educational purposes.

---

**Happy Learning! 🎓📚**
