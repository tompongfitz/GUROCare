# GUROCare Firebase Setup Guide

GUROCare now keeps all app code inside a single [`index.html`](./index.html) file and connects directly to **Firebase Authentication** and **Cloud Firestore** (loaded dynamically via Firebase JS SDK `13.5.1` CDN ES modules — no build step required).

Follow these steps once to connect your own Firebase project:

---

## 1. Create a Firebase Project
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Add project** (or **Create a project**) and name it (e.g., `gurocare-app`).
3. Click **Continue** (Google Analytics is optional) and finish creating the project.

---

## 2. Register Your Web App & Copy `FIREBASE_CONFIG`
1. On your Firebase project overview page, click the **Web (`</>`)** icon to register a web app.
2. Give it a nickname (e.g., `GUROCare Web`) and click **Register app**.
3. Copy the `firebaseConfig` object shown on screen:
   ```js
   const FIREBASE_CONFIG = {
       apiKey: "...",
       authDomain: "your-project-id.firebaseapp.com",
       projectId: "your-project-id",
       storageBucket: "your-project-id.firebasestorage.app",
       messagingSenderId: "...",
       appId: "..."
   };
   ```
4. Open [`index.html`](./index.html), find `const FIREBASE_CONFIG = { ... }`, and replace the `YOUR_...` placeholders with your real values.

> **Note:** Firebase web `apiKey` / config values are safe to place in client-side web apps — they only identify your Firebase project. Data protection is enforced by **Firestore Security Rules** (Step 5 below).

---

## 3. Enable Sign-In Methods (Email/Password & Google)
1. In the Firebase Console sidebar, go to **Build → Authentication** and click **Get started**.
2. Open the **Sign-in method** tab:
   - Click **Email/Password** → toggle **Enable** → **Save**.
   - Click **Google** → toggle **Enable** → choose a project support email → **Save**.
3. Open **Authentication → Settings → Authorized domains** and verify your hosting domain is listed:
   - `localhost` is enabled by default for local testing.
   - Add your live domain if hosting elsewhere (e.g., `your-username.github.io` for GitHub Pages).

---

## 4. Create the Cloud Firestore Database
1. In the Firebase Console sidebar, go to **Build → Firestore Database** and click **Create database**.
2. Choose **Standard edition** and pick a location close to the Philippines (e.g., `asia-southeast1` Singapore).
3. Start in **Production mode** and click **Create**.

---

## 5. Apply Security Rules (Important!)
1. Inside **Firestore Database**, open the **Rules** tab.
2. If this is a **brand-new** Firebase project, copy the full contents of [`firestore.rules`](./firestore.rules) into the editor and click **Publish**.
3. If you are **sharing an existing project (such as HalaLink)**, **do not replace** your existing rules — paste only this block inside your existing `match /databases/{database}/documents { ... }`:
   ```
   match /gurocare_users/{userId} {
     allow read, write: if request.auth != null && request.auth.uid == userId;

     match /assessments/{assessmentId} {
       allow read, write: if request.auth != null && request.auth.uid == userId;
     }
   }
   ```
   Then click **Publish**.

These rules ensure that each signed-in teacher can **only** read and write their own `gurocare_users/{uid}` document and `gurocare_users/{uid}/assessments/*` subcollection.

---

## 6. Run & Test the App
Because Firebase Auth (especially Google Sign-In) requires `http://` or `https://`, serve `index.html` through a web server rather than double-clicking `file://index.html`:

- **Local testing:**
  ```bash
  python3 -m http.server 8000
  ```
  Then open `http://localhost:8000`.
- **Free production hosting options:**
  - **GitHub Pages:** Enable Pages on this repo's `main` branch (and add `tompongfitz.github.io` to Firebase Authorized Domains).
  - **Firebase Hosting:** Run `firebase init hosting` (set public directory to `.` or place `index.html` in `public/`) and `firebase deploy`.

---

## What Gets Saved Where?

| Data | Location | Notes |
| --- | --- | --- |
| Health profile (name, school, diagnoses, meds, allergies, labs, family) | Firestore `gurocare_users/{uid}` | Synced in real time across devices |
| Language (`en` / `fil` / `ceb`) & selected Gemini model | Firestore `gurocare_users/{uid}` | Synced in real time |
| Active chat conversation & risk level | Firestore `gurocare_users/{uid}` | Resumes when signing in on another device (latest 60 messages) |
| Saved Assessment History | Firestore `gurocare_users/{uid}/assessments/{id}` | One document per saved summary; supports individual delete & Clear All |
| **Gemini API Key** | Browser `localStorage` only (`gurocare_ai_api_key`) | **Never uploaded to Firebase** for security |

> If you previously saved a profile or assessment history locally on a device, GUROCare automatically detects it after you sign in and offers a one-tap **Import to Cloud** banner on the Home tab.
