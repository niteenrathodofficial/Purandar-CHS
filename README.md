# Purandar CHS — Cooperative Housing Society Portal

Responsive single-file web portal for **Purandar CHS** supporting **Admin Users**, **Owner Users**, and **Tenant Users** on desktop and mobile.

## Login (100% Free — Firebase Google Sign-In)
Users click **Continue with Google** to verify their Google email account. The portal matches that email directly against the society directory (`state.members` and `state.committeeMembers`).

## Setup Live Google Sign-In on GitHub Pages
1. Create a free project at [Firebase Console](https://console.firebase.google.com/) (**Spark plan** — no credit card required).
2. Go to **Build → Authentication → Sign-in method → Enable Google**.
3. Go to **Authentication → Settings → Authorized domains** and add `<your-username>.github.io`.
4. Copy your Web App keys into `AUTH_CONFIG.firebaseConfig` inside `index.html`.
5. Push `index.html` to GitHub and enable **Settings → Pages → `main` / `(root)`**.

## Preview Testing Emails
- **Admin User:** `rajesh.sharma@example.com` (Rajesh Sharma — Secretary)
- **Owner User:** `priya.deshmukh@example.com` (Priya Deshmukh — A-202)
