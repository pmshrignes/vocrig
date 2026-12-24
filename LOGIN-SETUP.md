# VOCRIG Student / Admin Login setup

## Current status
The homepage now links to `login.html`. The login screen supports:
- Student: Roll Number + teacher-issued PIN
- Admin/Teacher: Firebase email + password

**Authentication is not live until the Firebase project is configured.** The login page deliberately does not use a client-side PIN list or browser storage.

## Firebase setup
1. Create/open a Firebase project at https://console.firebase.google.com/.
2. Add a Web App and copy its Firebase config into `login.html`, replacing the four `PASTE_...` values.
3. Enable Authentication → Sign-in method → Email/Password.
4. Create a Cloud Firestore database.
5. Publish the rules in `firestore.rules`.
6. Create student accounts in Firebase Authentication. Use the synthetic email format:
   `<rollnumber>@students.vocrig.in`
   The password is the PIN issued privately by the school. Example roll number 23 → `23@students.vocrig.in`.
7. Create a matching `users/{uid}` Firestore document for each account, with fields such as:
   `{ "name": "Student Name", "role": "student", "class": "9", "rollNumber": "23", "trade": "Healthcare" }`
   The document ID must be the Firebase Authentication UID.
8. Admin accounts must be created separately with strong passwords. Set the Firebase custom claim `admin: true` using a trusted server/Admin SDK (never from browser JavaScript). Add `users/{adminUid}` with `{ "name": "Teacher Name", "role": "admin" }`.
9. To issue/reset a student's PIN, an authorized operator must update that student's Firebase Authentication password through a trusted Admin SDK or Firebase Console. Do not store PINs in Firestore or publish them in website files.

## Important security notes
- Never put Firebase Admin SDK credentials/service-account JSON in this GitHub repository.
- Firestore rules require the server-issued custom claim `admin: true` for administrative access.
- Students can read only their own user/student records. All writes are denied to students.
- The current portal shows the authenticated profile and role. Student marks, attendance, reports and admin management screens are a later feature and should be built against the approved Firestore data structure.
