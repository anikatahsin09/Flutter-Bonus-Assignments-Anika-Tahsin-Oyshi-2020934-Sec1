# Firebase Setup Guide for Flutter Task Management App

## Prerequisites
- Flutter SDK installed (v3.7.2 or higher)
- Firebase CLI installed
- A Google account
- A GitHub account

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"**
3. Enter a project name: lutter-task-management (or your preferred name)
4. Click **Continue**
5. Enable Google Analytics (optional) - you can skip this
6. Click **Create project**
7. Wait for the project to be created

## Step 2: Set Up Firestore Database

1. In the Firebase Console, go to **Build** > **Firestore Database**
2. Click **Create database**
3. Choose **Start in production mode** (or test mode if you want to test without authentication)
4. Select a region (e.g., us-central1)
5. Click **Create**

### Important: Firestore Rules

After creating the database, update the security rules:

1. Go to **Firestore Database** > **Rules** tab
2. Replace the entire rules with:

\\\
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tasks/{document=**} {
      allow read, write: if true;
    }
  }
}
\\\

3. Click **Publish**

**⚠️ Warning:** The above rules allow anyone to read/write. For production, implement proper authentication.

## Step 3: Register Your Flutter Apps

### For Android:

1. Go to **Project Settings** (gear icon)
2. Click the **Android** tab
3. Click **Add app**
4. Package name: \com.example.flutter_ui_class\
5. SHA-1 certificate hash (optional for testing)
6. Click **Register app**
7. Download \google-services.json\
8. Place the file in: \ndroid/app/\
9. Click **Next** through the remaining steps

### For iOS:

1. Go to **Project Settings** (gear icon)
2. Click the **iOS** tab
3. Click **Add app**
4. Bundle ID: \com.example.flutter_ui_class\
5. Click **Register app**
6. Download \GoogleService-Info.plist\
7. In Xcode: Right-click **Runner** > **Add Files to Runner**
8. Select the downloaded plist file
9. Make sure it's added to the **Runner** target

### For Web:

1. Go to **Project Settings** (gear icon)
2. Click the **Web** tab
3. Click **Add app**
4. App nickname: \lutter-task-management-web\
5. Copy the Firebase config JSON

## Step 4: Update firebase_options.dart

1. Open [firebase_options.dart](lib/firebase_options.dart)
2. Go to **Project Settings** > **Your apps** section
3. For each platform (Web, Android, iOS):
   - Click the app
   - Copy the configuration values
   - Replace the placeholder values in firebase_options.dart

### Example for Android:
- apiKey: Copy from google-services.json's "current_key"
- appId: Copy from google-services.json's "mobilesdk_app_id"
- messagingSenderId: Copy from google-services.json's "project_number"
- projectId: Your Firebase project ID
- storageBucket: Your Firebase storage bucket (if using storage)

## Step 5: Install Flutter Packages

Run the following command in your project directory:

\\\ash
flutter pub get
\\\

## Step 6: Run Your App

### Development Mode:

\\\ash
flutter run
\\\

### iOS (if needed):

\\\ash
cd ios
pod install
cd ..
flutter run
\\\

## Step 7: Test the App

1. Open the app in your emulator/device
2. Click the **+** button to add a task
3. Enter a task title and description
4. Click **Add Task**
5. You should see the task appear in the list
6. To delete a task, click the trash icon
7. Refresh the page to verify real-time updates

## Verify Firestore Data

1. Go to **Firebase Console** > **Firestore Database** > **Data** tab
2. You should see a **tasks** collection
3. Click on it to see your added tasks

## Troubleshooting

### Issue: "Firebase not initialized" error
- Make sure firebase_options.dart has the correct values
- Check that google-services.json is in android/app/
- Check that GoogleService-Info.plist is added to the Runner target

### Issue: Firestore permission denied errors
- Check your Firestore rules (Step 2)
- Make sure the rules have been published
- Wait a few seconds for rules to take effect

### Issue: App crashes on startup
- Run \lutter clean\
- Run \lutter pub get\
- Rebuild the app

## Next Steps: Authentication (Optional)

To add authentication to your app:

1. Go to **Authentication** in Firebase Console
2. Click **Get Started**
3. Enable an authentication provider (e.g., Email/Password, Google Sign-In)
4. Update your app to use authentication before allowing Firestore access

## Repository Naming Format

Follow the assignment requirements:

**Flutter Bonus Assignment - \{Student Name\} - \{Student ID\} - \{Section\}**

Example: \Flutter Bonus Assignment - John Doe - 2110000 - Section 1\

## Git Setup

\\\ash
git init
git add .
git commit -m "Initial commit: Firebase Task Management App"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
\\\

## Features Implemented

✅ Firebase Setup and Configuration
✅ Firestore Database Integration
✅ Create (Add) Tasks
✅ Read (Fetch) Tasks with Real-time Updates using StreamBuilder
✅ Update Tasks (partial implementation - can be extended)
✅ Delete Tasks
✅ Task Model with Serialization
✅ Repository Pattern for CRUD Operations
✅ Provider Pattern for State Management
✅ Proper Error Handling
✅ Loading States

## Additional Notes

- The app uses UUID for task IDs
- Task timestamps are automatically set to current date/time
- Tasks are displayed in reverse chronological order (newest first)
- All changes are reflected in real-time across all instances

## Support

For more information:
- [Firebase Documentation](https://firebase.google.com/docs/firestore)
- [Flutter Firebase Plugin](https://firebase.flutter.dev/)
- [Firebase Console](https://console.firebase.google.com/)
