# Bible Reading and Quiz App Scope

## Phase 1: Foundation and Project Setup

- [ ] **Initialize Expo Project:**
    - [x] Create a new React Native project using `npx create-expo-app bible-reading-app`.
    - [ ] Set up the basic project structure (`screens`, `components`, `navigation`, `services`, `theme`).
- [ ] **Install Core Dependencies:**
    - [ ] Install `react-native-paper`.
    - [ ] Install `@react-navigation/native`, `@react-navigation/stack`.
    - [ ] Install `firebase` SDK.
- [ ] **Firebase Project Creation:**
    - [ ] Create a new project in the Firebase console.
    - [ ] Enable Authentication (Email/Password).
    - [ ] Enable Firestore Database.
    - [ ] Enable Cloud Functions.
    - [ ] Securely add Firebase configuration keys to the Expo project.
- [ ] **Theme and Navigation Shell:**
    - [ ] Configure `PaperProvider` with the custom theme colors (`d6a21e`, `895301`).
    - [ ] Implement the main navigation container (Auth vs. Main App).

## Phase 2: Backend Development and Data Modeling

- [ ] **Firestore Schema Implementation:**
    - [ ] Create `users` collection.
    - [ ] Create `daily_assignments` collection.
    - [ ] Create `quizzes` collection.
    - [ ] Create `user_progress` collection.
- [ ] **Firestore Security Rules:**
    - [ ] Write and deploy security rules for all collections based on user roles.
- [ ] **Cloud Functions for Automation:**
    - [ ] Set up the environment for Firebase Cloud Functions.
    - [ ] Write and deploy a monthly scheduled function for sending congratulatory notifications.

## Phase 3: Reader-Facing Features

- [ ] **Authentication Flow:**
    - [ ] Build Login screen.
    - [ ] Build Registration screen.
    - [ ] Integrate with Firebase Authentication.
    - [ ] Implement role-based redirection.
- [ ] **Daily Reading Screen:**
    - [ ] Fetch and display the current day's reading assignment.
    - [ ] Ensure a clean, distraction-free UI.
- [ ] **Quiz and Results Flow:**
    - [ ] Build the Quiz screen to display questions and answers.
    - [ ] Build the Results screen with a score summary and correct answer review.
    - [ ] Save quiz results to the `user_progress` collection.

## Phase 4: Admin-Facing Features

- [ ] **Admin Dashboard:**
    - [ ] Build a secure dashboard screen for Admins.
    - [ ] Display key engagement metrics (e.g., active user count).
- [ ] **Content and Quiz Management:**
    - [ ] Build a form to create and schedule new daily readings.
    - [ ] Build an interface to create quizzes with questions and correct answers.
    - [ ] Build a view to see and manage all scheduled content.

## Phase 5: Polishing and Deployment

- [ ] **Push Notification Integration:**
    - [ ] Configure the app to receive notifications via Firebase Cloud Messaging.
    - [ ] Implement logic to handle incoming notifications.
- [ ] **Comprehensive Testing:**
    - [ ] Perform end-to-end testing of Reader and Admin flows.
    - [ ] Verify the monthly notification function.
    - [ ] Test on both iOS and Android devices.
- [ ] **Build and Deployment:**
    - [ ] Prepare app icons and splash screens.
    - [ ] Use Expo Application Services (EAS) to build the app binaries.
    - [ ] Submit the app to the Apple App Store and Google Play Store.
