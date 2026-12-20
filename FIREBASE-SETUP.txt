SATEEJA SWEETS POS — FIREBASE LIVE SYNC BUILD

Includes all existing billing, product management, sales reports, barcode label printing (A4 / 58mm / 80mm), and settings.

FIREBASE FEATURES
- Firebase Authentication email/password shared shop login.
- Same login can be used on multiple devices; no device approval or device registration.
- Firestore live sync for products, shop settings, and sales/bills.
- Existing local browser data is used to initialize the cloud database if the cloud shop document is empty.
- Barcode labels continue to use the product SKU and can be reprinted any number of times.

SETUP REQUIRED BEFORE FIRST USE
1. In Firebase Console, open Authentication > Sign-in method and enable Email/Password.
2. Authentication > Users > Add user: create ONE shared shop login email and password. Use that same login on each POS device. Do not enable public sign-up in this app.
3. Create a Cloud Firestore database (production mode is fine). Choose a region near India if available.
4. Open Firestore Rules and paste the separate Sateeja-Sweets-Firebase-Rules.txt. Replace PASTE_AUTH_USER_UID_HERE with the UID shown for the shared login in Authentication > Users. Publish the rules.
5. Host the site on HTTPS (GitHub Pages is fine). The Firebase Auth authorized domain must include the website hostname.
6. Open the POS URL, sign in on the first device. Sign in using the same email/password on other devices.

IMPORTANT
- Do not paste open/public Firestore rules. The supplied rules restrict access to the one shared Firebase Auth UID.
- Keep the shared login password private. Anyone with it can access the shop data.
- This app uses a shared shop login, not individual employee accounts or per-device approval.
- On first cloud initialization, the local data from the first device is uploaded if the cloud main document does not exist. If the cloud is already initialized, cloud data takes precedence.
- The Firebase web config is public client configuration; Firestore Rules and Auth protect the data. Never share service-account private keys.
