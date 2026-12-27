OFM BUSINESS SUITE 2.1 — FIREBASE EDITION

This is a mobile-friendly development build configured for the Firebase project ofm-business-e027b.

Included:
- Firebase Authentication email/password sign-in
- Firestore profile check at users/{Firebase Authentication UID}
- Cloud state sync in appData/main
- Existing product, supplier, invoice, receiving, inventory and price-history prototype screens

IMPORTANT LIMITATIONS:
- This is a development prototype, not a production-ready accounting/POS system.
- It stores the prototype's application state as one Firestore document (appData/main). This is suitable only for early testing and small test data, not a scalable final database design.
- Invoice PDF/image OCR runs in the browser. Files are NOT uploaded to Firebase Storage in this build.
- Employee/admin UI permissions are not fully enforced in the frontend. Firestore Security Rules must enforce access.
- Do not use real business records until security rules have been reviewed and tested.
- Do not share Firebase passwords or private credentials.

SETUP ON IPHONE:
1. Host this index.html on a trusted HTTPS static host. It cannot be made into a shared cloud website merely by opening it from the Files app.
2. Open the hosted URL in Safari.
3. Open Cloud setup and sign in with the Firebase Authentication email/password.
4. The app checks Firestore document users/{UID} for active=true and reads/writes appData/main.
5. Your current Firestore rules must allow signed-in active users to access appData/main. Verify rules before entering live data.

Firebase project: ofm-business-e027b


SAVE FIX (2.1.1)
Fixed missing persist() function that prevented Add Product and other save buttons from completing. Changes save locally and sync to Firestore when signed in with an active profile.
