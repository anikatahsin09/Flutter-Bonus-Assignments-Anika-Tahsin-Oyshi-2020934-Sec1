# Flutter Task Management App - Firebase Integration

A Flutter application that demonstrates Firebase Firestore integration for task management with real-time updates using StreamBuilder.

## 🎯 Features Implemented

✅ **Firebase Setup & Configuration** - Complete Firebase integration
✅ **Firestore CRUD Operations** - Create, Read, Update, Delete tasks
✅ **Real-time Updates** - StreamBuilder for live data synchronization
✅ **Task Model** - Serialization/deserialization with Firestore
✅ **Repository Pattern** - Clean architecture with separation of concerns
✅ **Provider State Management** - Efficient state management
✅ **Error Handling** - Comprehensive error messages and validation
✅ **Loading States** - Visual feedback during operations

## 👤 Author Information

**Anika Tahsin Oyshi**
- Student ID: 2020934
- Section: 1
- GitHub: [anikatahsin09](https://github.com/anikatahsin09)
- Repository: [Flutter-Bonus-Assignments-Anika-Tahsin-Oyshi-2020934-Sec1](https://github.com/anikatahsin09/Flutter-Bonus-Assignments-Anika-Tahsin-Oyshi-2020934-Sec1)

## 📁 Project Structure

\\\
lib/
├── main.dart                          # App entry point with Firebase initialization
├── firebase_options.dart              # Firebase configuration (update with your details)
├── models/
│   ├── card_data_model.dart          # Legacy model
│   └── task_model.dart               # New Task model with JSON serialization
├── providers/
│   └── task_management_provider.dart  # State management with Firebase integration
├── repositories/
│   └── firebase_task_repository.dart  # Firebase Firestore CRUD operations
├── screens/
│   ├── landing_page.dart             # Main task list with StreamBuilder
│   ├── add_task_page.dart            # Add new task form
│   ├── ui_page.dart                  # Demo page
│   └── UI_page.dart                  # (legacy)
├── widgets/
│   ├── task_card_widget.dart         # Task card UI component
│   ├── core_input_field.dart         # Input field widget
│   └── password_input_filed.dart     # Password input widget
├── utils/
│   └── validators.dart               # Form validation
└── data/
    └── dummy_data.dart               # Sample data
\\\

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.7.2 or higher)
- Firebase CLI
- Android SDK / iOS SDK
- A Firebase Project

### Installation

1. **Clone or download this repository**

2. **Install dependencies:**
   \\\ash
   flutter pub get
   \\\

3. **Follow the Firebase Setup Guide:**
   - See [FIREBASE_SETUP.md](FIREBASE_SETUP.md) for detailed instructions
   - Create a Firebase project
   - Configure Firestore database
   - Update \lib/firebase_options.dart\ with your Firebase credentials

4. **Run the app:**
   \\\ash
   flutter run
   \\\

## 📱 App Usage

### Main Screen (Landing Page)
- Displays all tasks in a scrollable list
- Each task shows: title, description, creation date, and delete button
- Click the **+** button to add a new task
- Click the **trash icon** to delete a task

### Add Task Screen
- Enter task title (required)
- Enter task description (required)
- Click **Add Task** button
- Returns to main screen automatically

### Real-time Updates
- Changes are synced in real-time with Firestore
- Multiple instances of the app will reflect changes immediately
- Tasks are ordered by creation date (newest first)

## 🔧 Code Architecture

### Task Model (\	ask_model.dart\)
Defines the task structure with methods for:
- JSON serialization (\	oMap()\)
- JSON deserialization (\romMap()\)
- Firestore document conversion (\romDocumentSnapshot()\)

### Firebase Repository (\irebase_task_repository.dart\)
Handles all Firestore operations:
- \ddTask()\ - Create new task
- \getTasks()\ - Stream of all tasks
- \getTaskById()\ - Fetch single task
- \updateTask()\ - Modify existing task
- \deleteTask()\ - Remove task

### Task Management Provider (\	ask_management_provider.dart\)
State management layer providing:
- \ddTask()\ - Add task with loading/error states
- \getTasks()\ - Get tasks stream
- \deleteTask()\ - Delete task with confirmation
- \updateTask()\ - Update task details
- Error handling and loading indicators

## 🔐 Firestore Security Rules

Current rules (Test Mode):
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

**For Production:** Add authentication checks to restrict access

## 📊 Data Structure

Firestore Collection: \	asks\

Document Structure:
\\\json
{
  "id": "uuid-string",
  "title": "Task Title",
  "description": "Task Description",
  "createdAt": "2026-04-23T12:30:00.000Z"
}
\\\

## 🛠️ Customization

### Change App Colors
Edit \Colors.deepPurple\ in:
- \main.dart\
- \landing_page.dart\
- \dd_task_page.dart\
- \	ask_card_widget.dart\

### Modify Task Fields
1. Update \Task\ model in \	ask_model.dart\
2. Update repository methods
3. Update UI forms and cards
4. Update Firestore security rules

### Add Authentication
1. Enable authentication in Firebase Console
2. Update Firestore rules to check authentication
3. Add login screen before accessing tasks

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Firebase not initialized | Check firebase_options.dart values |
| Permission denied errors | Verify Firestore rules and reload |
| Tasks not appearing | Check Firestore Database > Data tab |
| Compilation errors | Run \lutter clean\ then \lutter pub get\ |

## 📝 Assignment Submission

### Repository Requirements
Name format: **Flutter Bonus Assignment - {Name} - {ID} - {Section}**

Example: \Flutter Bonus Assignment - John Doe - 2110000 - Section 1\

### Git Setup
\\\ash
git init
git add .
git commit -m "Initial commit: Firebase Task Management"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
git push -u origin main
\\\

### Video Demonstration
Record a video showing:
1. App startup
2. Adding a task
3. List of tasks in real-time
4. Deleting a task
5. Firestore console showing data

## 📚 Dependencies

- **firebase_core**: ^3.10.1 - Firebase initialization
- **cloud_firestore**: ^5.5.1 - Firestore database
- **provider**: ^6.1.5+1 - State management
- **uuid**: ^4.0.0 - Generate unique IDs
- **flutter**: SDK - Flutter framework

## 🔗 Resources

- [Firebase Firestore Docs](https://firebase.google.com/docs/firestore)
- [Flutter Firebase Integration](https://firebase.flutter.dev/)
- [Firebase Console](https://console.firebase.google.com/)
- [Flutter Documentation](https://flutter.dev/)

## 📄 License

This project is part of a course assignment. Created for educational purposes.

## ✨ Key Learnings

This project demonstrates:
- Firebase Firestore integration with Flutter
- Real-time data synchronization using streams
- CRUD operations with cloud backend
- Repository pattern for clean architecture
- Provider pattern for state management
- Form validation and error handling
- Date/time formatting and display

---

**Created:** April 2026  
**Flutter Version:** 3.7.2+  
**Dart Version:** 3.0+
