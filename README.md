# Task71P - Login & Registration (Android)

This is a minimal Android Studio project implementing:
- Email/password **Login** (Firebase Authentication)
- **Registration** (creates Firebase Auth user and saves profile to Firestore)
- Simple **Home** screen that reads user first/last name from Firestore

**Important steps before running**
1. Create a Firebase project at https://console.firebase.google.com
2. Add an Android app to the Firebase project with package name `com.example.task71p`
3. Download `google-services.json` and place it into `app/` folder.
4. Enable **Email/Password** sign-in in Firebase Authentication.
5. (Optional) Configure Firestore rules for testing.
6. Open this project in Android Studio (preferably Arctic Fox / Bumblebee or later).
7. Sync Gradle, build and run.

**Notes**
- This project does NOT include `google-services.json` for security reasons — you must provide it.
- After testing locally, create a private GitHub repo and push this project to it.
- To submit for your SIT313 task, follow the assignment PDF instructions (demo video + PDF screenshot).
