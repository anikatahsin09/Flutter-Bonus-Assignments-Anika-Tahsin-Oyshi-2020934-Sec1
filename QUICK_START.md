# 🚀 QUICK START GUIDE - Firebase Task Management App

## 5-Minute Setup

### Prerequisites Check ✅
- [ ] Flutter SDK installed (\lutter --version\)
- [ ] Firebase account created (https://firebase.google.com)
- [ ] GitHub account ready for code submission

## Step 1: Firebase Project (5 minutes)

1. Open https://console.firebase.google.com
2. Click **"Create a project"** → name it anything (e.g., "flutter-tasks")
3. Click **Create project** → wait for completion
4. Go to **Build** → **Firestore Database**
5. Click **Create database** → **Start in test mode** → **Create**

## Step 2: Firestore Rules (2 minutes)

1. In Firestore, go to **Rules** tab
2. Replace everything with:
`
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tasks/{document=**} {
      allow read, write: if true;
    }
  }
}
`
3. Click **Publish**

## Step 3: Register Apps (3 minutes)

### For Android:
1. Go to **Project Settings** (gear icon)
2. Click **Android** tab → **Add app**
3. Package name: \com.example.flutter_ui_class\
4. Click **Register** → **Download google-services.json**
5. Copy file to \ndroid/app/\

### For iOS (optional):
1. Click **iOS** tab → **Add app**
2. Bundle ID: \com.example.flutter_ui_class\
3. Click **Register** → **Download GoogleService-Info.plist**
4. In Xcode: Right-click **Runner** → **Add Files** → select plist

### For Web (optional):
1. Click **Web** tab → **Add app**
2. Save the Firebase config (you'll need it)

## Step 4: Update Firebase Config (1 minute)

1. Open \lib/firebase_options.dart\
2. Go back to Firebase Console → **Project Settings**
3. Copy values from your Android app settings
4. Replace placeholder values in the file:
   - apiKey
   - appId
   - messagingSenderId
   - projectId
   - storageBucket

## Step 5: Run App (2 minutes)

`ash
# Get dependencies
flutter pub get

# Run the app
flutter run
`

✅ App should start with no Firebase errors!

## Step 6: Test Features (2 minutes)

1. Click the **+** button
2. Enter task title and description
3. Click **Add Task**
4. Task appears in list → CHECK ✅
5. Click trash icon to delete
6. Confirm deletion → Task removed → CHECK ✅

🎉 **SUCCESS! Your app works!**

## GitHub Setup (3 minutes)

1. Create new repository on GitHub with name:
   **Flutter Bonus Assignment - [Your Name] - [Your ID] - [Section]**

2. In your project:
`ash
git init
git add .
git commit -m "Initial commit: Firebase Task Management"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
git push -u origin main
`

## Video Demo (5 minutes)

Record yourself doing:
1. Opening app
2. Adding a task
3. Seeing task in list
4. Going to Firebase console and showing the data
5. Deleting a task from the app

Upload to Google Classroom.

---

## ✅ Complete Checklist

**Firebase Setup:**
- [ ] Firebase project created
- [ ] Firestore database created
- [ ] Firestore rules updated
- [ ] App registered for Android
- [ ] google-services.json in android/app/
- [ ] firebase_options.dart updated with credentials

**App Testing:**
- [ ] App starts without errors
- [ ] Can add tasks
- [ ] Tasks appear in real-time
- [ ] Can delete tasks
- [ ] Can see tasks in Firestore console

**GitHub:**
- [ ] Repository created with correct name
- [ ] Code pushed to main branch
- [ ] README.md visible
- [ ] All files committed

**Submission:**
- [ ] Video recorded showing features
- [ ] Video uploaded to Google Classroom
- [ ] Repository link shared if required
- [ ] Assignment marked complete

---

## 🆘 Quick Troubleshooting

**App won't start?**
→ Check firebase_options.dart values match Firebase Console

**Tasks not saving?**
→ Check Firestore rules are published

**Can't see firebase_options.dart?**
→ Check lib/ folder

**Compilation errors?**
→ Run: \lutter clean\ then \lutter pub get\

---

## 📱 App Screenshots (What to Expect)

**Landing Page:**
- Title: "Task Management"
- List of tasks with + button at bottom right
- Each task shows title, description, date, delete button

**Add Task Page:**
- Title: "Add New Task"
- Input field for title
- Input field for description
- "Add Task" button

---

## 📚 Full Documentation

See these files for more details:
- **README.md** - Complete project documentation
- **FIREBASE_SETUP.md** - Detailed Firebase setup guide
- **IMPLEMENTATION_SUMMARY.md** - Technical implementation details

---

**Time to Complete:** ~20 minutes ⏱️
**Difficulty:** Beginner-Friendly 👶
**Support:** Check docs first, then ask instructor

Good luck! 🍀
